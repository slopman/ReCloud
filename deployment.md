# Deployment

## Development layout

Typical pattern:

1. Run **RC-API** from its repo with local env files.  
2. Run **ReCloud_app** MCP bundle via Cursor pointing at your dev path **or** via tray dev mode — pick **one** source of truth for the script path.  
3. Run **tray** in dev to iterate UI; confirm it writes `mcp.json` entries you expect.

Avoid pointing Cursor at a stale build artifact while RC-API runs from source — mismatched versions are the most common “everything 500s” issue.

## Packaged tray (AppImage / deb / rpm)

Production tray builds **bundle** resources such as:

- Tray status icons and animations  
- The MCP server distribution folder referenced by `mcp.json`

After packaging:

- Confirm **`resource_dir()`-relative paths** resolve on disk (inspect the package contents once per target format).  
- Confirm Cursor launches **`node` + bundled script** without referencing developer machine paths.

## RC-API in production

Follow standard Node service practice:

- Process supervisor (systemd, Docker, etc.)  
- Secrets via env or secret manager — never in shell history on shared hosts  
- HTTPS termination if exposed beyond localhost  

## Compatibility matrix habit

Record **one row per release**: tray version ↔ MCP bundle version ↔ minimum RC-API version. Operators thank you.
