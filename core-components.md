# Core components

Short, **non-internal** descriptions of each major piece. Names match how they appear in repositories and discussions.

## RC-API

**What it is:** HTTP service — workflows, tool catalog, execution, and integration with configured model providers.

**What it is not:** It is not the IDE plugin; agents reach it through MCP or other clients you provide.

**Operator cares about:** uptime, authentication, correct base URL, and backup of any persistent stores you enabled.

## ReCloud MCP server (workflow bundle)

**What it is:** The **stdio** MCP program Cursor launches. It exposes ReCloud tools and decides whether work runs **locally** on the workstation or is forwarded **to RC-API**.

**Operator cares about:** correct path in `mcp.json`, valid `RC_API_KEY`, and that Node (or your runtime) matches what you installed.

## ReCloud tray application

**What it is:** Desktop helper that reduces friction: key entry, Cursor config folder selection, optional MCP management, and **clear feedback** when RC-API is down.

**Variants:** Reference implementations have shipped on **Electron** and **Tauri**; behavior targets parity even if the tech stack differs.

## Cursor (or other MCP client)

**What it is:** The IDE side that loads `mcp.json` and speaks MCP over stdio.

**Operator cares about:** picking the correct config directory and restarting after tray updates rewrite MCP entries.

## Tool catalog & activation

**What it is:** RC-API advertises tools; the tray (or equivalent UI) lets operators enable a subset. Enabled tools should match what you expect agents to see after MCP refresh.

See [tools-catalog.md](./tools-catalog.md).
