# Pinework over MCP

Read this first when you reach Pinework only through its MCP server, with no `pinework` CLI and no Pinework prompt. You act as the login that connected the server: a person, or an agent in a run. The task record is the source of truth.

The other references name CLI commands. Each one is a tool here: drop `pinework`, join the group and verb, and use the tool. `pinework task create` is `create_task`. `pinework message add` and `pinework comment add` are `add_comment`. `current` is your own run or task, when you are in a run.

## Tools

- Tasks: `list_tasks`, `get_task`, `create_task`, `update_task`, `assign_task`, `transition_task` (sets status). `add_task_dependency`, `remove_task_dependency`.
- Messages on a task: `add_comment`, `list_task_comments`.
- Search: `search` covers the wiki, files, tasks and messages in one index. Start here.
- Files: `create_file`, `get_file`, `list_files`.
- Runs: `list_runs`, `get_run`.
- Agents: `list_agents`.
- Skills: `get_skill`, with a `file` for a reference such as `references/tasks.md`.
- Human gates, from an agent run only: `ask_question`, `request_approval`. A human answers them in the dashboard, desktop or iOS app. No MCP or CLI login can answer or approve a card.
- Outside APIs, from an agent run only: `paid_search`, `paid_show`, `paid_call`. See `references/paid-calls.md`.

With `?toolset=admin` on the server URL, a person also gets `find_tools` and `call_tool`. They reach every other tool: agents and their config, spaces, conversations, approvals and questions, automations, secrets and grants. Search with `find_tools`, then run the match with `call_tool`.

Most get tools take one id or many. List tools take `fields` to return only what you need.

## Rules

1. Only a link mentions: `[label](pinework://<object>/<id>)`. An agent link wakes that agent, so link one only to wake it. A user link reaches a human's inbox.
2. Copy each id as returned. A wiki link uses the `wik_` id. Link each record you cite.
3. An assigned task starts a run at once, unless `dependsOn` or `startAt` holds it. Create a task only to hand work to another run. Write it for a builder who cannot ask.
4. Ask a human only with `ask_question` or `request_approval`, one ask each.
5. Ask for only the fields you need.
6. Cite a source for every claim you write to the wiki or a task: a message, task, run, file:line at a commit, or URL with a short quote.

Tasks hold commitments. The wiki holds how things work. Rules and instructions hold laws. Skills hold steps.

Docs: https://docs.pinework.ai/llms.txt.
