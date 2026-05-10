# Security

## Threat model (plain language)

ReCloud connects **your IDE** ↔ **local services** ↔ optional **cloud models**. Assume:

- Anyone with access to your user account can read desktop-stored keys and `mcp.json`.  
- RC-API must be protected if it listens beyond localhost.  
- Supply-chain trust applies to **Node**, **Cursor**, and ReCloud packages you install.

## API keys

- **`RC_API_KEY`** authorizes calls to **your** RC-API deployment — rotate on leak or staff change.  
- Model provider keys belong in **RC-API** server configuration, not in public repos.  
- Never commit `.env`, `mcp.json` with live keys, or tray databases.

## MCP & filesystem

Local tools may read or transform user files. Run agents only in workspaces you accept could be modified. Prefer backups for destructive workflows.

## Transport

- MCP with Cursor is typically **stdio** on one machine — not encrypted network transit; physical access matters.  
- If RC-API is remote, use **TLS** and auth as you would for any internal HTTP service.

## Reporting issues

Use the security policy published on **[github.com/slopman/ReCloud](https://github.com/slopman/ReCloud)** when available.
