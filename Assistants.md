# Assistants

TsPad can act as an MCP server so Claude Desktop, Claude Code or Cursor can look at your databases. It is **off by default**.

- Switch it on in **Settings › Assistants**, which also shows the configuration to paste into each assistant.
- Each Connection has **Assistant access**: **Off** (invisible to the assistant), **Schema only** or **Schema and rows**. Every Connection starts Off.
- Each assistant is approved inside TsPad the first time it connects. *Always allow* is remembered by name and can be revoked in Settings.
- It sees the open Profile only; switching Profile ends its session.
- Its Runs are always Read.
- Tools today: `list_connections` and `get_schema`.

What an assistant is shown goes to its model provider. Share only what the question needs.
