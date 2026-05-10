# Testing & verification

Lightweight checks after install or upgrade.

## RC-API

- [ ] `GET /health` (or your deployment’s equivalent) returns success.  
- [ ] Authenticated call to tools catalog succeeds with your key.

## Tray

- [ ] Saving API key succeeds (invalid keys rejected).  
- [ ] Selecting Cursor folder updates or creates `mcp.json` **`RC`** entry.  
- [ ] Status indicator matches API availability after a deliberate API stop/start.

## Cursor

- [ ] MCP server **RC** appears enabled without spawn errors.  
- [ ] A trivial tool call completes (pick the smallest tool in your catalog).

## Regression habit

After bumping any one component, rerun the four sections above — most failures are version skew, not “AI randomness.”
