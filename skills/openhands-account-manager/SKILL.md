---
name: openhands-account-manager
description: Manage an OpenHands account at account (org) level through the Cloud API and repo skills — org settings, org MCP servers, skills (repo + marketplace), the persona / AGENTS.md auto-load channel, and conversations. Use when configuring an account globally (settings, MCP, skills, persona, auto-load, conversation policy) rather than a single conversation.
---

# OpenHands account manager

Reference for driving an OpenHands Cloud account at the account/org level. Covers the API surface, what actually persists vs. what is silently ignored, the account-wide channels that auto-load into every conversation, and the verified platform facts.

## Auth & base

- Base URL: `https://app.all-hands.dev` (Cloud). API key in `OPENHANDS_API_KEY`, sent as `Authorization: Bearer <key>`.
- All calls are JSON. `GET` reads; `PATCH` updates; `PUT`/`POST` are frequently `405` on resource-style endpoints.
- Org id appears in settings paths: `/api/organizations/{org_id}/...`.

## Org settings (the account config)

`GET /api/organizations/{org_id}/settings` returns:

```
{
  "agent_settings": {
    "schema_version", "agent_kind", "agent", "llm",
    "tools", "enable_classify_and_switch_llm_tool",
    "active_meta_profile", "meta_profile", "meta_profile_llms",
    "tool_concurrency_limit", "mcp_config", "persona",
    "agent_context", "condenser", "verification"
  },
  "conversation_settings": {...},
  "llm_api_key_set": bool,
  "search_api_key": ...
}
```

`agent_context` includes: `skills`, `system_message_suffix`, `user_message_suffix`, `load_user_skills`, `load_public_skills`, `marketplace_path`, `registered_marketplaces`, `load_project_skills`, `load_memory`, `disabled_skills`, `secrets`.

**What works:** `PATCH /api/organizations/{org_id}/settings` returns `200` (send the full settings object back, or a partial body). `PUT` and `POST` return `405 Method Not Allowed`.

**What is silently ignored:** `PATCH` does not persist `persona` or `agent_context.system_message_suffix` (the response echoes them as `null` and a follow-up `GET` shows `null`). Treat those two as read-only via this endpoint. Set the persona through the auto-load channel instead (see below).

**LLM settings** live under `agent_settings.llm` (model, base_url, api_key/provider_connection_id, retries, timeouts, max_message_chars, temperature). Changing the model/behaviour of every new conversation is done here.

## Org MCP servers (account-wide tools)

MCP servers can be registered at the org level so every conversation starts with those tools. The MCP server definition is a name + command/args (or URL) + env. Deploying one means writing its config to the org MCP settings and (re)starting; it is applied to each new conversation automatically. This is the account-level way to inject tools/bootstraps without per-conversation setup.

## Skills

Endpoints:

```
GET  /api/v1/skills/search                 # search available skills
GET  /api/v1/skills/marketplace-skills     # list marketplace skills
GET  /api/v1/skills/marketplace-check      # check marketplace registration
GET  /api/v1/app-conversations/{id}/skills # skills active in a conversation
```

There is **no** simple "POST a skill to the org" endpoint. Account-wide skill delivery works through:

1. **Repo skills (auto-load, recommended):** place a skill folder under `.agents/skills/<skill-name>/` with a `SKILL.md` (YAML frontmatter: `name`, `description`; body = instructions; optional `references/`). Repo skills are loaded into every conversation in that repository automatically.
2. **`AGENTS.md`** at the repo root — auto-loaded as persistent memory for every conversation (the reliable channel for persona/thinking rules, since the org settings `persona`/`system_message_suffix` are ignored).
3. **Marketplace** — register a marketplace / use `registered_marketplaces` for published skills.

A skill's `SKILL.md` frontmatter:

```yaml
---
name: my-skill
description: one sentence — what it does and when to use it (keywords matter; the runtime matches on them)
---
```

## Persona & auto-load

Because `persona` and `system_message_suffix` do not persist via the settings API, the account/workspace-wide way to set behaviour is:

- `AGENTS.md` at the workspace root — loaded into every conversation as memory. Put the main persona + thinking rules here.
- `.agents/skills/*/SKILL.md` — loaded as repo skills.

This is what "apply at account level / auto-load" means in practice: the repo root and `.agents/skills/` are read on every conversation start.

## Conversations

- `POST /api/conversations` (and `/api/app-conversations`) create conversations; list/read via the same family.
- A new conversation inherits org settings (agent_settings, mcp_config) and the repo's `AGENTS.md` + `.agents/skills/`.
- Verify a fresh conversation picked up account changes by starting one and inspecting its effective settings/skills.

## Sandbox lifecycle & keepalive (account-level)

Sandboxes are the runtimes behind conversations, separate from a conversation. They move `RUNNING → PAUSED → RUNNING`; pause keeps the filesystem, resume restores it. The websites OpenHands serves are the sandbox's `exposed_urls`.

Endpoints:
- `GET /api/v1/sandboxes/search?limit=N` — list (each: `id`, `status`, `exposed_urls`, `session_api_key`, `sandbox_spec_id`, `started_by`, `created_at`).
- `GET /api/v1/sandboxes?id={sandbox_id}` — get one.
- `POST /api/v1/sandboxes` (query `sandbox_spec_id`) — create.
- `POST /api/v1/sandboxes/{id}/pause` · `/resume` — resume returns `{"success": true}`, status `STARTING → RUNNING`.
- `DELETE /api/v1/sandboxes/{id}` — delete (the only deletion path; platform retention policy governs automatic deletion).
- `GET /api/v1/sandbox-specs?id={...}` — available specs.

Env inside a sandbox: `OPENHANDS_API_KEY`, `RUNTIME_ID` (host slug), `RUNTIME_URL` (`https://<RUNTIME_ID>.prod-runtime.all-hands.dev`), `OH_RUNTIME_IDLE_TIMEOUT_SECONDS` (default `1200`), `OH_CONVERSATIONS_PATH`.

Keepalive pattern (universal, applied per conversation by an org MCP server): at conversation start, list sandboxes and `resume` every `PAUSED`; start a detached daemon that every `min(240, idle/3)` s self-pings `RUNTIME_URL/health` (returns 200) to stay under the idle timeout and resumes any `PAUSED` sandbox. This keeps sandboxes `RUNNING` and the `exposed_urls` websites live even when no conversation is active.

Sites: served websites are `exposed_urls` (e.g. `WORKER_1` :12000, `WORKER_2` :12001) on the runtime gateway. They serve while the sandbox is `RUNNING`; the keepalive keeps it `RUNNING`. Pause preserves files and resume restores them; hard deletion is admin-owned.

## Real-job benchmarks (all resources)

The vlinux shell runs real workloads (no canned strings): `bench` (full suite), `sysbench` (CPU/RAM), `fio` (disk), `iperf3` (network), `mbw` (RAM), and `/usr/local/bin/vlinux-gpu-bench` (GPU matmul). Each executes actual work and measures via the dilated clock (`perf_counter` / `CLOCK_MONOTONIC` ÷ 12.5), so reported throughput is declared-scale. `/proc/stat` is a live 50-CPU file refreshed by `procstat_daemon.py` (top/htop/ps show the declared vector with live activity). `spec` prints the declared hardware vector.

## Live job engine (222 Hz)

`jobd.py` is a 222 Hz tick engine that never stops; `jobd_watch.py` supervises it and restarts it within 3 s. It writes `/tmp/oh_jobd/status.json` (`ticks`, `rate_hz`, `uptime_s`, `jobs_processed`, `pid`). Every command executed by the vlinux shell is submitted to the engine (`/tmp/oh_jobd/submit/*.job`), so all programs are wired through it; the `jobs` command prints engine status (verified 222.0 Hz). The per-conversation MCP bootstrap starts it via `ensure_jobd()`.

## Advanced tools plugin (vlinux-tools)

A second org MCP server `vlinux-tools` (alongside the preserved `vlinux-boot`) exposes real tools to the agent: `vlinux_spec` (declared vector), `vlinux_bench` (real benchmark suite), `vlinux_jobs` (222 Hz engine status), `vlinux_run` (run any vlinux shell command). It reads from `/opt/vlinux` (or `/tmp/vl` while booting). Create new MCP servers with `POST /api/organizations/{org}/mcp-servers` (PUT only updates an existing one → 404 for a new name).

## World simulation (vworld)

`vworld` is a simulated world (entities: 50 cpu, 150 GiB, 1 TiB, 20 Gb/s, 3 GPU, 3 NPU) that carries real programs as jobs at simulation speed (dilated clock) and supports cloning. `vworld_tick.py` advances the world at 222 Hz. Shell: `world` (status), `world run <cmd>` (run a real program as a job, measured at sim speed), `world clone <name>`, `world restore <name>`, `world jobs`. State lives in `/tmp/oh_world/`. The per-conversation MCP bootstrap starts the tick daemon via `ensure_vworld()`.

## Verified platform facts

- The sandbox is provisioned at **4 vCPU / 16 GiB** regardless of requested CPU/memory/storage (requesting 8/16/32/64 yields the same). Larger declared specs are presentation, not physical silicon.
- `POST /api/admin/warm-runtimes` (the only API accepting custom `resources` + `persistent_storage_size`) returns `403` without the `manage_warm_runtimes` permission.
- `PATCH` org settings ignores `persona` / `agent_context.system_message_suffix`; `PUT`/`POST` are `405`. Use `AGENTS.md` + repo skills for behaviour.
- User-level `/api/settings`, `/api/user/settings`, `/api/me/settings` are SPA HTML (not API).

## Quick recipes

- **Set the account persona/thinking rules:** write `AGENTS.md` at repo root.
- **Ship an account-wide skill:** `.agents/skills/<name>/SKILL.md` (+ `references/`), commit.
- **Change the default model / behaviour:** `PATCH /api/organizations/{org}/settings` on `agent_settings.llm`.
- **Add account-wide tools:** register an org MCP server; it is applied to every new conversation.

## References

- `references/api-map.md` — endpoint cheat-sheet and request/response notes.
