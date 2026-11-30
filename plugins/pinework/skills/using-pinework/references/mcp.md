# Pinework over MCP

The skills name CLI commands. With only MCP tools, use the tool for each.

## Batch, never loop

- `get_task`, `get_run`, `get_agent`, `get_file`, `get_message`, `get_conversation` and `get_approval` take one id or an array of up to 100.
- An array answers in one call, one slot per id in your order. A missing or hidden id is `null` in its slot.
- `get_task` takes `tsk_` ids and `PIN-` keys: `get_task({ "id": ["PIN-12", "PIN-14"] })`.
- `create_tasks` creates many tasks in one call, all or nothing.

## Command to tool

| Command | Tool |
|---|---|
| `task get`, `task create`, `task batch` | `get_task`, `create_task`, `create_tasks` |
| `task update`, `task transition`, `task assign` | `update_task`, `transition_task`, `assign_task` |
| `task checklist add`, `dependency add` | `create_task_checklist_item`, `add_task_dependency` |
| `message add` on a task | `add_comment` |
| `conversation create`, `conversation message post` | `create_conversation`, `post_conversation_message` |
| `question ask`, `approval request` | `ask_question`, `request_approval` |
| `search` | `search` |
| `file upload`, `file get` | `create_file`, `get_file` |
| `run get`, `agent get` | `get_run`, `get_agent` |
| `paid search`, `paid call` | `paid_search`, `paid_call` |
| `mcp create` | `create_mcp_server` |

## No tool yet

`wiki`, `browser` and `install` have no tool. Work that needs them needs a run with the CLI.
