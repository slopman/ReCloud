# ReCloud — Documentation (Public)

**ReCloud** turns a coding assistant into an orchestrated workflow layer: a **desktop tray app**, a **local API**, and a **Model Context Protocol (MCP)** bridge so tools, policies, and hybrid execution stay consistent across your IDE and your machine.

This folder is the **source copy** for documentation published at **[github.com/slopman/ReCloud](https://github.com/slopman/ReCloud)**. It is written for **operators and integrators** — not internal implementation detail. A separate **deep technical** edition may be added later.

## Start here

| Document | Purpose |
|----------|---------|
| [SUMMARY.md](./SUMMARY.md) | Map of all topics |
| [getting-started.md](./getting-started.md) | Install order and first run |
| [architecture.md](./architecture.md) | High-level system shape |
| [configuration.md](./configuration.md) | Environment and settings |
| [core-components.md](./core-components.md) | What each major piece does |
| [api-reference.md](./api-reference.md) | RC-API surface (conceptual) |
| [tools-catalog.md](./tools-catalog.md) | Tools and activation |
| [deployment.md](./deployment.md) | Running in dev vs packaged |
| [admin-overview.md](./admin-overview.md) | Day-2 operations |
| [security.md](./security.md) | Keys, trust boundaries |
| [testing.md](./testing.md) | Smoke checks |
| [faq.md](./faq.md) | Common questions |
| [links.md](./links.md) | Repositories and references |
| [plugin-development.md](./plugin-development.md) | Extensibility overview |
| [PUBLISHING.md](./PUBLISHING.md) | How to sync these files to GitHub |

**Not included here:** grant or funding materials.

## What ReCloud is (one paragraph)

Cursor (or another MCP client) talks to a **stdio MCP server** that exposes ReCloud tools. That server coordinates with a **local RC-API** for workflows, models, and catalog data. The **tray application** holds credentials safe enough for desktop use, reflects API health, and keeps your IDE’s MCP config pointed at the bundled server — so you do not hand-edit fragile paths.

## License & contributions

Follow the license and contribution guidelines in the main **ReCloud** repository when you publish these files there.
