# Listings

Where each adapter gets listed once it is published, and what to submit.

## LangChain docs (sandboxes)

Open an issue with the
[integration submission form](https://github.com/langchain-ai/docs/issues/new?template=06-integration-submission.yml)
after `langchain-instabox` is on PyPI. A bot opens the docs PR.

| Field | Value |
|---|---|
| Display or class name | `InstaboxSandbox` |
| Language | Python |
| Component type | sandboxes |
| PyPI package name | `langchain-instabox` |
| Docs URL | https://github.com/InsForge/instabox-integrations/tree/main/langchain#readme |
| Source repository | InsForge/instabox-integrations |
| Short provider description | Run Deep Agents in instabox sandboxes: cloud Linux machines for agents that pause when idle and resume on the next command. |
| Capability notes | `sandbox_id: true`, `snapshot_name: true`, `dcode_provider: true` |

## Hermes Agent plugin catalog

Add [`hermes/plugin-catalog-entry.yaml`](hermes/plugin-catalog-entry.yaml) as
`plugin-catalog/instabox.yaml` in NousResearch/hermes-agent, with `sha` set to the commit that
holds the released plugin.

## Dify marketplace

Package `dify/` with `dify plugin package`, then open a PR to langgenius/dify-plugins that adds
the `.difypkg` under the author's directory. Fill in the PR template there.

## MCP Registry (and PulseMCP)

See [`mcp-registry/README.md`](mcp-registry/README.md). Publishing `io.github.InsForge/instabox`
to `registry.modelcontextprotocol.io` via `mcp-publisher publish` is also ingested automatically by
**PulseMCP** (`pulsemcp.com`, which has no manual submission form) and the GitHub MCP Registry.

## Cline MCP Marketplace

Open a `Server Submission` issue at
[cline/mcp-marketplace](https://github.com/cline/mcp-marketplace/issues/new?template=mcp-server-submission.yml):

| Field | Value |
|---|---|
| GitHub Repository URL | `https://github.com/InsForge/instabox-integrations/tree/main/mcp-registry` |
| Logo Image | 400×400 PNG InstaBox mark |
| Autonomous Install Guide | [`mcp-registry/llms-install.md`](mcp-registry/llms-install.md) |
| Reason for Addition | Official hosted MCP server (`https://api.instabox.sh/mcp`, Streamable HTTP) giving Cline isolated cloud Linux sandboxes for building, testing, snapshots, and file ops. |

## Claude Code Plugin Directory

Third-party PRs to `anthropics/claude-plugins-official` are no longer accepted. Submit
[`claude-plugin/`](claude-plugin/) at [claude.ai/directory/manage](https://claude.ai/directory/manage).

## Glama & Awesome MCP Lists

1. **Glama connector (prerequisite):** Claim/list `https://api.instabox.sh/mcp` as an official
   connector at `https://glama.ai/mcp/connectors` (currently only third-party wrappers appear on
   Glama) and add a backlink from `https://instabox.sh/docs/mcp`.
2. **`punkpeye/awesome-remote-mcp-servers`:** Once the Glama connector slug is live, open a PR
   adding the 3-line entry under **Cloud Platforms** with the `🔑` API-key marker (CI probes
   `POST https://api.instabox.sh/mcp` and expects HTTP 401 -> `🔑`) and the Glama connector badge.
3. **`punkpeye/awesome-mcp-servers`:** For the local stdio relay (`instabox mcp start` in
   `InsForge/instabox`), open a PR under **Cloud Platforms** with a Glama server backlink.

## Smithery

Smithery shut down its MCP proxy, CLI, and `/new` submission flow on October 31, 2026 after its
acquisition by Arcade.dev; `smithery.ai` now operates as a read-only curated directory pointing to
direct vendor URLs. No submission action is available there.
