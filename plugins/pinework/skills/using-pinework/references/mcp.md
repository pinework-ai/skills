# Pinework over MCP

The skills name CLI commands. With only MCP tools, use the tool for each.

## Batch, never loop

- `get_task`, `get_run` and `get_file` take one id or an array of up to 100: `get_task({ "id": ["PIN-12", "PIN-14"] })`.
- An array answers in one call, one slot per id in your order. A missing or hidden id is `null` in its slot.
- `get_task` takes `tsk_` ids and `PIN-` keys.
- `list_tasks` and `search` return many records in one call.

## Command to tool

| Command | Tool |
|---|---|
| `task get`, `task create`, `task update` | `get_task`, `create_task`, `update_task` |
| `task transition`, `task assign` | `transition_task`, `assign_task` |
| `task dependency add` | `add_task_dependency` |
| `message add`, `message list` on a task | `add_message`, `list_messages` |
| `question ask`, `approval request` | `ask_question`, `request_approval` |
| `search` | `search` |
| `file upload`, `file get` | `create_file`, `get_file` |
| `run get` | `get_run` |
| `paid search`, `paid show`, `paid call` | `paid_search`, `paid_show`, `paid_call` |

## No tool for an agent yet

`task batch`, `task checklist`, `conversation`, `wiki`, `decision`, `watch`, `browser`, `install` and `mcp create` have no agent tool. Work that needs them needs a run with the CLI.
