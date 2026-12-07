# Installing InstaBox MCP in Cline

This guide lets Cline (or any MCP-capable coding agent) configure the official InstaBox MCP server autonomously.

## Overview

- **Hosted endpoint (Streamable HTTP):** `https://api.instabox.sh/mcp`
- **Public docs endpoint (no auth):** `https://instabox.sh/docs/mcp`
- **Authentication:** `X-API-Key: ibk_...` header (create a key at https://dashboard.instabox.sh/api-keys or with `instabox keys create --name mcp`)
- **Tools (12):** `list_machines`, `get_machine`, `create_machine`, `exec`, `read_file`, `write_file`, `suspend_machine`, `resume_machine`, `save_snapshot`, `list_snapshots`, `delete_machine`, `get_usage`

## Step 1: Obtain an API key

Ask the user for their InstaBox API key (`ibk_...`) or instruct them to set `INSTABOX_API_KEY` in the environment that starts Cline. Keys are created at https://dashboard.instabox.sh/api-keys or via:

```bash
npx instabox@latest
instabox keys create --name mcp
```

Do not hardcode a real API key into any git-tracked file.

## Step 2: Update `cline_mcp_settings.json`

Locate Cline's MCP settings file in this precedence order:

1. `$CLINE_MCP_SETTINGS_PATH` (if set)
2. `$CLINE_DATA_DIR/settings/cline_mcp_settings.json` (if set)
3. `$CLINE_DIR/data/settings/cline_mcp_settings.json` (if set)
4. `~/.cline/data/settings/cline_mcp_settings.json` (default for both Cline CLI and IDE extensions)

### Option A: Hosted Streamable HTTP (recommended)

Merge this entry into `mcpServers` without removing existing servers. **Set `"type": "streamableHttp"` explicitly** (omitting `type` causes Cline to default to legacy SSE, which returns HTTP 405):

```json
{
  "mcpServers": {
    "instabox": {
      "type": "streamableHttp",
      "url": "https://api.instabox.sh/mcp",
      "headers": {
        "X-API-Key": "${env:INSTABOX_API_KEY}"
      }
    }
  }
}
```

> Note: Cline's IDE extensions expand `${env:INSTABOX_API_KEY}` at connection time. If configuring the standalone Cline CLI directly, pass the literal key (file mode `0600`) or use `instabox mcp init cline --hosted --inline-key`, or use Option B below.

### Option B: Local stdio relay (uses `instabox login` or `INSTABOX_API_KEY`)

If the `instabox` CLI is installed (`npx instabox@latest`), run:

```bash
instabox mcp init cline
```

Or add this entry under `mcpServers`:

```json
{
  "mcpServers": {
    "instabox": {
      "type": "stdio",
      "command": "instabox",
      "args": ["mcp", "start"]
    }
  }
}
```

### Optional: Public Docs MCP (no API key)

```json
{
  "mcpServers": {
    "instabox-docs": {
      "type": "streamableHttp",
      "url": "https://instabox.sh/docs/mcp"
    }
  }
}
```

## Step 3: Verify

Ask Cline to call `list_machines` (for example: "list my instabox machines"). A successful call returns JSON listing the workspace's machines (or an empty list if none exist yet).
