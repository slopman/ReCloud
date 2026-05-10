# Testing

Practical smoke checks aligned with the codebase—**not** a promise of shipped CI coverage.

## RC-API

1. **`GET /health`** returns success.
2. **`GET /tools/list-all`** with **`Authorization: Bearer <RC_API_KEY>`** returns **`success: true`** and a tool count.

## MCP

1. Cursor shows MCP server **`RC`** running without spawn errors.
2. Call **`recloud`** with a trivial **`subcommand`** (e.g. a read-only local tool if available, or a cheap remote tool).

## Tray

1. Save key → verify **`mcp.json`** contains **`RC`** with **`RC_API_KEY`**.
2. Save constitution → verify **`recloud-behavior.mdc`** appears under **`.cursor/rules/`** (path depends on chosen Cursor dir).

## Regression triggers

Run the suite above whenever you bump **RC-API**, **MCP bundle**, or **tray** independently.
