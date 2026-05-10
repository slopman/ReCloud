# Plugin development

## Adding or changing tools

1. Add or edit **`*.public.mdc`** and **`*.private.mdc`** in **RC-API** under the settings tree used by **`tools_catalog`**.
2. Ensure **`execution_target`** is correct:
   - **`remote`** — workflow runs on RC-API via **`POST /tools/execute`** (typical).
   - **`local` / `hybrid` / `local_async`** — requires a **matching handler** in **ReCloud_app `ToolDispatcher`** or an approved pipeline (`local_pipeline`, graph agent, etc.).
3. Reload catalog (hot reload if enabled) and restart MCP so **`/tools/list-all`** sees changes.

## Naming

- **`name`** in public config becomes MCP **`subcommand`**—keep stable for agents.

## Testing

- Hit **`GET /tools/list-all`** with Bearer key.
- Invoke **`recloud`** from Cursor with the new subcommand and minimal parameters.

## Related

- [tools-catalog.md](tools-catalog.md)  
- [api-reference.md](api-reference.md)  
