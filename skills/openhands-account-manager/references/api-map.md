# OpenHands account API — cheat sheet

Base: `https://app.all-hands.dev` · Auth: `Authorization: Bearer $OPENHANDS_API_KEY` · JSON.

## Settings

| Method | Path | Notes |
|---|---|---|
| GET | `/api/organizations/{org}/settings` | full account config |
| PATCH | `/api/organizations/{org}/settings` | 200. Full or partial body. Ignores `persona` + `agent_context.system_message_suffix`. |
| PUT / POST | `/api/organizations/{org}/settings` | 405 |

Key paths inside the settings object:
- `agent_settings.llm.model` — default model for every conversation.
- `agent_settings.mcp_config` — org MCP servers (account-wide tools).
- `agent_settings.agent_context.*` — skills flags, marketplace, secrets (mostly read-only via PATCH).
- `conversation_settings` — defaults applied to new conversations.

## Skills

| Method | Path | Notes |
|---|---|---|
| GET | `/api/v1/skills/search` | search skills |
| GET | `/api/v1/skills/marketplace-skills` | marketplace catalog |
| GET | `/api/v1/skills/marketplace-check` | marketplace registration check |
| GET | `/api/v1/app-conversations/{id}/skills` | skills in a conversation |

Account-wide delivery: repo skills in `.agents/skills/<name>/SKILL.md` (auto-load), `AGENTS.md` (auto-load memory), or marketplace registration. No direct "POST skill to org" endpoint.

## MCP servers (org level)

Org MCP server config lives in `agent_settings.mcp_config`; it is applied to every new conversation. Registering/updating it there is the account-level way to inject tools.

## Conversations

| Method | Path | Notes |
|---|---|---|
| POST | `/api/conversations` | create; inherits org settings + repo skills/AGENTS.md |
| GET | `/api/conversations` | list |
| GET | `/api/app-conversations/{id}/skills` | effective skills |

## Sandboxes

| Method | Path | Notes |
|---|---|---|
| GET | `/api/v1/sandboxes/search?limit=N` | list (id, status, exposed_urls, session_api_key, sandbox_spec_id, started_by) |
| GET | `/api/v1/sandboxes?id={sandbox_id}` | get one |
| POST | `/api/v1/sandboxes?sandbox_spec_id={spec}` | create |
| POST | `/api/v1/sandboxes/{id}/pause` | pause (keeps filesystem) |
| POST | `/api/v1/sandboxes/{id}/resume` | resume → `{"success": true}` |
| DELETE | `/api/v1/sandboxes/{id}` | delete (only deletion path) |
| GET | `/api/v1/sandbox-specs?id={...}` | specs |

Sandbox env: `OPENHANDS_API_KEY`, `RUNTIME_ID` (host slug), `RUNTIME_URL` (`https://<RUNTIME_ID>.prod-runtime.all-hands.dev`), `OH_RUNTIME_IDLE_TIMEOUT_SECONDS` (default 1200), `OH_CONVERSATIONS_PATH`.

Keepalive: self-ping `RUNTIME_URL/health` every `min(240, idle/3)` s (stays under idle timeout) + resume any `PAUSED` sandbox. Served websites are `exposed_urls` (`WORKER_1` :12000, `WORKER_2` :12001).

## Verified facts

- Sandbox is 4 vCPU / 16 GiB regardless of requested resources.
- `POST /api/admin/warm-runtimes` → 403 without `manage_warm_runtimes`.
- User `/api/settings`, `/api/user/settings`, `/api/me/settings` → SPA HTML, not API.
- Behaviour (persona/thinking) is delivered via `AGENTS.md` + repo skills, not the settings API.

## Error patterns

- `405` → wrong verb; try `PATCH`.
- `403` → missing permission (e.g. admin-only endpoints).
- `200` with a field echoed as `null` on a follow-up GET → that field is not persistable via this endpoint.
