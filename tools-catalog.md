# Tools catalog

## What operators see

RC-API maintains a **catalog** of tools (names, descriptions, parameters, execution characteristics). The tray UI (or future admin UI) lets you **activate** a subset suitable for your workspace or policy.

## Why activation exists

Not every installed capability should be exposed to every agent session. Activation narrows attack surface and reduces noise in model context.

## How MCP relates

The MCP server discovers what to expose based on the combination of **catalog data from RC-API** and **locally persisted activation**. If they disagree, reload MCP / Cursor after changing activation.

## Hybrid execution reminder

Some tools run **locally** (fast OS-adjacent work); others **proxy to RC-API** (model-backed or centralized policy). User-facing docs should describe **latency and data exit** expectations per tool category where relevant.

## Support workflow

When users report a missing tool:

1. Confirm it exists in RC-API catalog for their key.  
2. Confirm activation in tray.  
3. Confirm MCP / Cursor reload after changes.
