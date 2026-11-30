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

## Verified facts

- Sandbox is 4 vCPU / 16 GiB regardless of requested resources.
- `POST /api/admin/warm-runtimes` → 403 without `manage_warm_runtimes`.
- User `/api/settings`, `/api/user/settings`, `/api/me/settings` → SPA HTML, not API.
- Behaviour (persona/thinking) is delivered via `AGENTS.md` + repo skills, not the settings API.

## Error patterns

- `405` → wrong verb; try `PATCH`.
- `403` → missing permission (e.g. admin-only endpoints).
- `200` with a field echoed as `null` on a follow-up GET → that field is not persistable via this endpoint.
