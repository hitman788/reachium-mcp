# Reachium for AI agents

Run LinkedIn outreach and content from your AI agent.

[Reachium](https://www.reachium.io) is a LinkedIn outreach and content platform for sales teams: campaigns, lead lists, a shared LinkedIn inbox and a content planner. This repository connects Reachium to AI agents through its hosted MCP server:

```
https://app.reachium.io/api/mcp
```

It contains no server code. The server runs at Reachium; this repository holds the plugin manifest and the server address.

## Install

| Agent | How |
| --- | --- |
| Cursor | **Reachium** in the [Cursor Marketplace](https://cursor.com/marketplace), or add the server from [`mcp.json`](mcp.json) |
| Claude Code | `claude mcp add --transport http reachium https://app.reachium.io/api/mcp`, then `/mcp` to sign in |
| Claude (claude.ai) | Settings, Connectors, add a custom connector with the address above |
| Any client that speaks streamable HTTP | Point it at the address above |

## Sign in

Clients that support OAuth sign in with your Reachium account: you pick the workspace and the permissions on Reachium's own consent page, and no key is pasted anywhere. Other clients use a workspace API key as a bearer token, created in the Reachium app under Settings, Developer, API keys.

You need a paid Reachium account.

## Permissions

A connection has one of three permission levels, and each includes the ones before it:

| Level | What it allows |
| --- | --- |
| `read` | Look things up: campaigns and their results, leads and lists, inbox conversations, posts, accounts. |
| `write` | Everything in `read`, plus drafts and changes: draft campaigns and posts, lead lists, documents, lead updates. |
| `launch` | Everything in `write`, plus actions that reach other people: send a message or reply, schedule a post, launch a campaign, start a lead scrape. |

The tool list an agent receives is built from the level you granted. With `read`, the tools that send are not in the list at all.

## Safeguards

- An action that sends, schedules or launches does not run on the first call. The first call returns a preview and a token that expires after 5 minutes. Only a second call with that token runs it.
- Deletes and changes to a running campaign work the same way.
- Daily limits apply per workspace, and every tool call is logged.

These limit what a runaway agent can do. They are not a promise that nothing can go wrong: a `launch` connection can start a campaign, which is what it is for.

## What you can ask

- "How is my Founders campaign converting, and where is it losing people?"
- "Which LinkedIn conversations need a reply from me today? Draft a reply for each."
- "Build a lead list of Heads of Sales at SaaS companies in Germany from the Reachium database."
- "Draft a three-step LinkedIn campaign for that list and show me the sequence."
- "Write a LinkedIn post about our latest case study and save it as a draft."
- "Which of my posts did best this month?"

## More

- Server guide: https://www.reachium.io/linkedin-mcp-server
- REST API and webhooks: https://www.reachium.io/developers
- Support: support@reachium.io
