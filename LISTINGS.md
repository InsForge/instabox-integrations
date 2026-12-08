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

## MCP Registry

See [`mcp-registry/README.md`](mcp-registry/README.md).

## Convex components directory (Sandboxes)

After `@insforge/instabox-convex` is on npm, run the preflight at
https://www.convex.dev/components/submit/check, then submit at https://www.convex.dev/components/submit.
The other entries in the category (Daytona, E2B, Boat, Freestyle, boxd, Tenki, Orgo) were each submitted by
their vendor.

| Field | Value |
|---|---|
| npm package | `@insforge/instabox-convex` |
| Repository | https://github.com/InsForge/instabox-integrations/tree/main/convex |
| Category | Sandboxes |
| Short description | Give every user, job or agent in your Convex app its own instabox sandbox: a cloud Linux machine that pauses when idle, with reactive state, retry-safe create, exec, background jobs, files, public ports and a live desktop link. |
