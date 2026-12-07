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

Locate Cline's shared MCP settings file (`cline_mcp_settings.json`):

1. `~/.cline/data/settings/cline_mcp_settings.json` (default for both Cline CLI and VS Code/IDE extensions)
2. Override directory with `$CLINE_DATA_DIR/settings/cline_mcp_settings.json` or `$CLINE_DIR/data/settings/cline_mcp_settings.json`
3. Standalone Cline CLI also honors `$CLINE_MCP_SETTINGS_PATH` (if sharing the file with Cline's VS Code extension, keep the filename `cline_mcp_settings.json` because VS Code always reads `cline_mcp_settings.json` in the settings directory).

### Option A: Hosted Streamable HTTP (recommended)

If the `instabox` CLI is installed (`npx instabox@latest`) and `INSTABOX_API_KEY` is exported, run:

```bash
instabox mcp init cline --hosted --inline-key
```

This writes the config with mode `0600` so it works identically in both Cline's IDE extensions and the standalone Cline CLI.

To edit `cline_mcp_settings.json` directly, merge this entry into `mcpServers` without removing existing servers. **Set `"type": "streamableHttp"` explicitly** (omitting `type` causes Cline to default to legacy SSE, which returns HTTP 405):

- **Cline VS Code / IDE extension** (expands `${env:INSTABOX_API_KEY}` from the IDE's environment):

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

- **Standalone Cline CLI** (sends header values literally — write the key with file mode `0600` and keep it out of git):

```json
{
  "mcpServers": {
    "instabox": {
      "type": "streamableHttp",
      "url": "https://api.instabox.sh/mcp",
      "headers": {
        "X-API-Key": "ibk_your_key_here"
      }
    }
  }
}
```

### Option B: Local stdio relay (uses your `instabox login` session)

If the `instabox` CLI is installed and signed in (`instabox login`), run:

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

> Note: Cline's VS Code extension strips non-default environment variables (including `INSTABOX_API_KEY`) when spawning stdio MCP servers. Run `instabox login` once to authenticate local stdio, or use Option A (`--hosted --inline-key`) for API-key authentication.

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
