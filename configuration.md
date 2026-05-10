# Configuration

User-visible configuration falls into **four buckets**: RC-API deployment, tray storage, MCP env vars in `mcp.json`, and optional **behavior policies** passed into the MCP process.

## RC-API deployment

Configure RC-API using that project’s own `.env` / config (database URLs, model provider keys, listen host/port). Public docs do not duplicate every RC-API flag — treat RC-API as the **authority** for server-side secrets.

## Tray application

Typical persisted settings (exact UI labels vary by build):

- **RC API key** — validated against RC-API before save.  
- **Cursor user directory** — folder that contains `mcp.json` (e.g. stable Cursor vs nightly paths).  
- **Tool activation choices** — which catalog tools are enabled for your session.  
- **Constitution / policy presets** — profiles that influence injected rules (wording depends on product version).

## MCP (`mcp.json`) — what Cursor needs

Cursor expects an MCP server definition. For parity with the reference tray behavior, the server entry is commonly named **`RC`** and includes:

| Field | Purpose |
|-------|---------|
| `command` | `node` (or your chosen runtime) |
| `args` | Absolute path to the **bundled** workflow server script shipped with the tray/installer |
| `env.RC_API_KEY` | Same key RC-API accepts for your user |
| `env.MCP_CLIENT` | Client hint (e.g. `cursor`) where the stack expects it |

Paths must be **absolute** so Cursor can start the server regardless of workspace cwd.

**Important:** Do not log or commit `mcp.json` with live secrets.

## Optional MCP environment (policies)

Depending on version, the MCP server may honor environment variables that select **tool usage**, **agent behavior**, and **prompt optimization** profiles. Defaults are conservative; adjust only when you understand the effect on automation aggressiveness.

## Ports and URLs

- RC-API is normally reached at a **local HTTP** base URL configured in your environment.  
- MCP uses **stdio** — it does not “listen on a port” for IDE traffic. Do not use arbitrary TCP checks against MCP as a health signal for the API.

See [security.md](./security.md) for key handling practices.
