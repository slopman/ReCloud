# Plugin & extension development (overview)

This section is intentionally **high-level**. It explains **where** extensibility lives without prescribing internal module names.

## Tool specifications

New capabilities usually arrive as **declarative tool definitions** consumed by RC-API and surfaced through the catalog. Expect schemas, validation, and execution targets (local vs remote).

## Local execution

Tools marked for local execution rely on the MCP host environment (filesystem access, OS utilities, etc.). Follow least privilege: validate paths, avoid arbitrary shell, document required binaries.

## Remote execution

Tools that delegate to RC-API must respect authentication, timeouts, and payload limits. Prefer idempotent steps where possible so agents can retry safely.

## IDE-facing surface

The MCP server should remain a **narrow facade**: adding tools should not require Cursor-specific forks if you stay within MCP semantics.

## Contributing

When opening PRs: describe **operator impact** (new env vars, migrations, tray actions) — not only code structure.

For contribution mechanics, see the main repository’s `CONTRIBUTING` when published.
