# Administrator overview

Tasks operators repeat after install.

## Health

- Hit RC-API **health** from the same host as the tray when debugging “agents can’t run tools.”  
- Watch tray **API status** — when implementations tie tray color to API-only checks, treat MCP separately (stdio ≠ TCP listener).

## Keys & rotation

- Rotate **`RC_API_KEY`** at RC-API first, then update tray storage, then rewrite MCP env (tray “save key” flow or manual `mcp.json` edit), then restart Cursor.  
- Never paste keys into public chats or tickets.

## Cursor config directories

Users may run stable, beta, or nightly Cursor builds — each may use a different folder for `mcp.json`. If tools disappear after an IDE upgrade, re-point the tray at the active folder.

## Tool activation drift

If agents report “tool missing,” verify:

1. Tool enabled in tray/catalog UI.  
2. MCP restarted / Cursor reloaded.  
3. RC-API catalog lists the tool for your key.

## Updates

Update tray + MCP bundle + RC-API together when release notes say **breaking** catalog or schema changes.
