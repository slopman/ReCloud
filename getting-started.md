# Getting started

This guide assumes you run **RC-API**, **ReCloud tray**, and **Cursor** on the same machine. Exact commands live in each component’s repository; here we only fix the **order** and **contracts**.

## Prerequisites

- **Node.js** (LTS) — for running RC-API and the MCP server entrypoint referenced from Cursor.  
- **Cursor** (or another MCP-capable client) with access to your user config directory (typically `~/.cursor`).  
- A valid **ReCloud API key** issued for your RC-API deployment (`RC_API_KEY`).

## Recommended startup order

1. **Start RC-API**  
   Local HTTP service (default expectations in docs assume something like `http://localhost:3001`; align ports with your deployment).

2. **Start the ReCloud tray application**  
   Enter or verify the API key, choose the Cursor user folder when prompted, and let the app refresh MCP configuration.

3. **Restart Cursor** (or reload MCP servers)  
   So Cursor picks up the updated `mcp.json` entry.

4. **Use tools from the agent**  
   Tools exposed through MCP should delegate to RC-API according to each tool’s execution mode (local vs remote).

## First-time checklist

- [ ] RC-API responds on its **health** endpoint.  
- [ ] Tray shows **healthy API** status (green vs red vs connecting — depends on your tray build).  
- [ ] `mcp.json` contains a **`RC`** server entry pointing at the bundled workflow server script and passes **`RC_API_KEY`** (and **`MCP_CLIENT`** where applicable).  
- [ ] Cursor lists the ReCloud MCP server without spawn errors.

## Where to read next

- [configuration.md](./configuration.md) — keys and paths  
- [faq.md](./faq.md) — when something fails silently  
