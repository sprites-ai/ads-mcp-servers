# Installing the Sprites MCP server (for AI agents such as Cline)

Sprites is a hosted MCP server. There is nothing to build or clone. Add one remote server entry.

## 1. Add the server

Add this to the MCP settings file (for Cline: `cline_mcp_settings.json`, or the Remote Servers tab with
transport **Streamable HTTP**):

```json
{
  "mcpServers": {
    "sprites": {
      "type": "streamableHttp",
      "url": "https://mcp.sprites.ai/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

No API key or environment variable is needed. Do not ask the user for one.

## 2. Sign in

The server uses OAuth. The first time a tool is called, the client opens the Sprites sign-in page in the browser.
The user signs in with the Sprites account their ad accounts are connected to and approves access.
If the user has no Sprites account yet, they can create one at https://www.sprites.ai and connect their ad
accounts (Google Ads, Meta Ads, LinkedIn Ads, TikTok Ads, Reddit Ads, Microsoft Advertising, Apple Ads) in the
Sprites integrations menu.

## 3. Check it works

Call `account_status` to see which channels are connected, then try `analyze` with a goal such as
"How did Google Ads do in the last 30 days vs the 30 before?".

## Alternative: local stdio launcher

If the client only runs local (stdio) servers, use the launcher in this repository (Node.js 18+):

```json
{
  "mcpServers": {
    "sprites": {
      "command": "npx",
      "args": ["-y", "github:sprites-ai/ads-mcp-servers"]
    }
  }
}
```

It bridges stdio to `https://mcp.sprites.ai/mcp` and opens the same sign-in in the browser.

## Notes for the agent

- Every change Sprites proposes (budgets, pauses, new ads) is returned as a pending change; it is applied only
  after the user approves it. Never approve a change without the user's explicit OK.
- Task tools can return before the task finishes. When a result says the task is still running and gives a run
  id, call `task_status` with that id until it returns the result.
