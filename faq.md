# FAQ

## Cursor says MCP failed to spawn

- Confirm **`node`** is on `PATH` for GUI apps (macOS / Linux launchers sometimes differ from your terminal).  
- Confirm `args` in `mcp.json` point to an **existing** bundled script (absolute path).  
- Open Cursor logs / MCP output — stderr usually states missing module or bad path.

## Tray shows unhealthy while MCP “works”

Many builds intentionally reflect **RC-API reachability** in the tray first. MCP stdio does not imply API health — fix API URL, firewall, or key rejection.

## Tools missing after restart

Reload MCP servers in Cursor and verify tool activation in the tray. Ensure you edited the **`RC`** entry Cursor actually loads.

## Can I run without the tray?

Yes, **if** you manually maintain `mcp.json`, keys, and optional policy env vars. The tray exists to reduce mistakes.

## Where are secrets stored?

Desktop tray apps store settings locally (implementation-specific). Treat the machine as trusted boundary; use disk encryption and OS account controls.

## Is Grant documentation here?

No. Public docs intentionally omit funding proposals.
