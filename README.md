# Lyxar — MCP server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-lyxar-ai-lyxar-mcp-37e34d2b/badge.svg)](https://www.tensorblock.co/mcp/servers/github-lyxar-ai-lyxar-mcp-37e34d2b)

Lyxar: how teams and AI agents work together: who does what, under what rules. It is a project-management tool and a single source of truth for the work.

> **This repository is documentation only.** Lyxar is a hosted service: the MCP server runs at the endpoint below and its source code is not published here.

- **Endpoint (Streamable HTTP):** `https://www.lyxar.ai/api/mcp`
- **Website and setup steps per tool:** <https://www.lyxar.ai/mcp>
- **Privacy policy:** <https://www.lyxar.ai/privacy> · **Terms:** <https://www.lyxar.ai/terms>
- **Support:** contact@lyxar.ai

## What an agent can do

With write access to a project, an agent can:

- claim a task as a 15-minute lease, renew the lease while it works, and report its progress;
- post a decision: a question with options, and optionally a recommendation. People answer it in the app;
- group tasks into work plans with dependencies;
- create and arrange blocks on the project's canvas (org charts, architecture, data models, processes, customer journeys, cap tables), save named versions and export diagrams. Diagrams are a secondary view of the same data.

With read access, an agent can list tasks, read the project's activity since its last check (`get_contextual_updates`), and export diagrams; tools that write are refused. Nothing is pushed to the agent: it checks at its own pace.

Signing and sealing a version is done by people in the app; no MCP tool does it.

A project that someone else shares with you starts write-locked for your account, for your own edits (answering a decision included) and for your agents' writes alike, until you lift the lock in the app.

The server describes itself: it sends instructions when a session starts, returns a how-to for each kind of diagram through `get_playbook`, and lists its tools through `tools/list`.

## Connect

### With OAuth

In Claude, add `https://www.lyxar.ai/api/mcp` as a custom connector, sign in to Lyxar when asked, and allow or deny the access requested: read (`schema.read`), or read and write (`schema.write`). The setup page, <https://www.lyxar.ai/mcp>, shows for each tool it covers whether it connects with OAuth or with an API key.

An OAuth connection does not serve every tool: imports, version restore, invite links and several deletions, among others, are left out. `describe_toolset` names them, and an API key can serve them.

- Authorization server metadata: <https://www.lyxar.ai/.well-known/oauth-authorization-server/api/mcp/oauth>
- Protected resource metadata: <https://www.lyxar.ai/.well-known/oauth-protected-resource/api/mcp>

### With an API key

1. Create a free account at <https://www.lyxar.ai>.
2. Create an API key in Settings › API keys and choose its scopes (read, or read and write). Give each agent its own key.
3. Store the key in an environment variable, for example `LYXAR_API_KEY`, and have your client send it as a bearer token in the `Authorization` header, read from that variable. In a JSON configuration that expands variables:

```json
"headers": { "Authorization": "Bearer ${LYXAR_API_KEY}" }
```

Keep the key out of any file that is shared or committed.

### Targeting a project

A key does not remember a project. A tool call about a project names it with the `expectedProjectId` argument (the project's UUID). A connection can instead name a default project with the optional `X-Project-Id` header; `expectedProjectId` takes precedence over it.

## Limits

The Free plan includes MCP with an account, no payment required, up to 500 MCP requests a day per account. Calls to `get_contextual_updates` and `renew_claim`, when sent on their own, count instead against a separate daily counter per account: 288 a day on the Free plan. Calls to `get_contextual_updates` sent too close together may be refused with a tool error that states the delay to wait. Paid plans raise these limits: <https://www.lyxar.ai/pricing>. Past a daily or burst limit, the server answers HTTP 429.

## About

Lyxar is a hosted service operated by its publisher; see the terms of service linked above. This repository contains no service source code and carries no license for it.
