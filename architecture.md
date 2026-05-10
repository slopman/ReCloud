# Architecture (overview)

ReCloud is deliberately split into **three cooperating layers**. This page describes **roles and data flow**, not repository layouts or source files.

```mermaid
flowchart LR
  subgraph IDE
    CURSOR[Cursor / MCP client]
  end
  subgraph Desktop
    TRAY[ReCloud tray app]
  end
  subgraph Runtime
    MCP["MCP server (stdio)"]
    API["RC-API (HTTP)"]
  end
  subgraph External
    LLM[Model providers]
    FS[User filesystem]
  end

  CURSOR <-->|MCP stdio| MCP
  TRAY -->|health / settings| API
  TRAY -->|writes MCP config| CURSOR
  MCP -->|tool calls| API
  MCP --> FS
  API --> LLM
  API --> FS
```

## Layer responsibilities

| Layer | Role |
|-------|------|
| **Tray app** | Desktop control plane: API key storage (desktop-safe), Cursor folder selection, optional MCP lifecycle helpers, **API health** signaling to the user. |
| **MCP server** | Single stable IDE-facing surface: tools, discovery, and routing between **local** work on the machine and **remote** execution via RC-API. |
| **RC-API** | Workflow engine, catalog, authentication against your deployment, and coordination with cloud models where configured. |

## Design principles (public wording)

- **One MCP entry for the IDE** — avoids duplicating dozens of ad-hoc integrations in Cursor.  
- **Hybrid execution** — some steps run locally (OS, media, quick utilities); heavier or policy-bound steps go through the API.  
- **Declarative tools** — behavior is driven by specifications (e.g. workflow/tool configs) rather than hard-coded one-off endpoints everywhere.  
- **Observable health** — operators should see whether the API is reachable before blaming the model or MCP.

For component-level detail without internals, see [core-components.md](./core-components.md).
