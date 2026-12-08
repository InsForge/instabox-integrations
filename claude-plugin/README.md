# InstaBox Claude Code Plugin

Official Claude Code plugin configuration for the hosted [InstaBox](https://instabox.sh) MCP server (`https://api.instabox.sh/mcp`).

## Prerequisites

1. Create an InstaBox API key at https://dashboard.instabox.sh/api-keys (or run `instabox keys create --name mcp`).
2. Export `INSTABOX_API_KEY` in the shell environment where you start Claude Code:

```bash
export INSTABOX_API_KEY="ibk_..."
```

## Install

Until listed in the Claude Code plugin directory, connect directly with the Claude Code CLI:

```bash
claude mcp add --transport http instabox https://api.instabox.sh/mcp --header "X-API-Key: $INSTABOX_API_KEY"
```

Or install the InstaBox CLI (`npx instabox@latest`) and run:

```bash
instabox mcp init claude --hosted
```

Or without an API key (uses your `instabox login` session over stdio):

```bash
instabox mcp init claude
```

## Tools

`list_machines`, `get_machine`, `create_machine`, `exec`, `read_file`, `write_file`, `suspend_machine`, `resume_machine`, `save_snapshot`, `list_snapshots`, `delete_machine`, and `get_usage`. See https://instabox.sh/docs/mcp.

## Directory Submission

Anthropic no longer accepts third-party PRs to `anthropics/claude-plugins-official`. Submit and manage this plugin at https://claude.ai/directory/manage.
