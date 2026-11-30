# Server-side patching of the agent-server binary

Deep notes on patching `/usr/local/bin/openhands-agent-server` (PyInstaller one-file).
Used to make changes at process start (server level) rather than per-conversation.

## Layout

A PyInstaller one-file binary is an ELF executable plus a "CArchive" appended after the ELF.

- Cookie: find `b"MEI\014\013\012\013\016"` (magic) near EOF, followed by `b"pyi-"` (package magic).
- Cookie header (88 bytes, `struct '<8sIIII64s'`):
  - `magic` (8), `lengthofpackage` (4), `toc_offset` (4), `toc_length` (4), `pyvers` (4), `pylibname` (64).
  - Invariant: `lengthofpackage == toc_offset + toc_length + 88`.
- `archive_base = cookie_pos - toc_offset` (start of the CArchive blob).
- TOC: entries at `archive_base + toc_offset`; each is a null-terminated name then `struct '<IIIIBc'`:
  - `entry_offset`, `data_len`, `uncompressed_len`, `cflag`, `typ`.
  - `typ`: `z` PYZ, `s` script, `m`/`M` module, `x` data, `b` binary.
  - `cflag == 1` -> data is zlib-compressed; else raw.
- After the 88-byte cookie there is a 2121-byte ELF section-header table (ignored at runtime). Preserve it verbatim; the ELF `e_shoff` field must point to it (shift by growth).

## Rebuild (byte-exact)

- Keep entry order, names, `cflag`, `typ`. Recompute each entry's `entry_offset`, `dlen = len(data)`, `ulen` (decompressed length for `cflag==1`; PYZ length for `typ == z`).
- Append entries, then the marshaled TOC, then set `lengthofpackage`.
- Shift ELF `e_shoff` by `growth` (ELF64 header at offset 0; `e_shoff` is the 8-byte LE field at offset 0x28).
- The result loads and runs.

## PYZ module patch

```python
tocoff = struct.unpack('>I', pyz[8:12])[0]
toc = marshal.loads(pyz[tocoff:])          # [(name, (ispkg, off, len)), ...]
data = pyz[off:off+length]
code = marshal.loads(zlib.decompress(data))
code = code.replace(co_consts=...)          # or compile() a fresh function
new_data = zlib.compress(marshal.dumps(code), 9)
```

Rebuild the PYZ: keep the first 12 bytes (magic + TOC offset), append each module's bytes, append `marshal.dumps(new_toc)`, then patch `pyz[8:12]` to the new TOC offset.

## The entry-point trap

- The process runs the CArchive **script entry `__main__`** (typ `s`, `cflag == 1`), NOT the PYZ module `openhands.agent_server.__main__`.
- Patching the PYZ copy is a silent no-op. Patch the script:
  ```python
  code = marshal.loads(zlib.decompress(entry_data))
  code = replace_nested(code, "preload_modules", new_fn)   # rebuild co_consts
  entry_data = zlib.compress(marshal.dumps(code), 9)
  # store back with new ulen = len(raw_marshaled), dlen = len(entry_data), keep cflag
  ```
- Verify: the script's `preload_modules.co_names` contains your hook (e.g. `"my_boot"`, `"activate"`).

## Hook: preload_modules

`__main__` calls, unconditionally, `extend_python_path(args.extra_python_path)` then `preload_modules(args.import_modules)` before the server starts. Replace `preload_modules` with:

```python
def preload_modules(modules_arg):
    try:
        import my_boot
        my_boot.activate()
    except Exception:
        pass
    if modules_arg:
        for module_name in modules_arg.split(","):
            module_name = module_name.strip()
            if module_name:
                try:
                    importlib.import_module(module_name)
                    logger.info("Imported module: %s", module_name)
                except ImportError as e:
                    logger.error("Failed to import module '%s': %s", module_name, e)
```

## Safety checklist

- `cp BIN BIN.orig` once.
- `is_patched`: scan the script's `preload_modules.co_names` for your markers; skip if present (unless a FORCE env is set).
- Rebuild -> re-parse -> assert the script function is patched and the new PYZ module exists.
- Smoke test on a temp copy: `./tmp --help` -> rc 0 and non-empty output.
- Atomic install: `sudo cp tmp BIN.new && sudo chmod 755 BIN.new && sudo mv -f BIN.new BIN`.
- Effects: next process start. An already-running process keeps its in-memory code.

## Wiring for fresh sandboxes

Add the patcher to an org MCP bootstrap and run it (idempotent) at conversation start, so each new sandbox's binary is patched for subsequent starts. Working examples: `vlinux/rewrite_archive.py` (byte-exact archive rebuild), `vlinux/patch_file_editor.py`, `vlinux/patch_nudge.py`, `vlinux/patch_vworld2.py`.
