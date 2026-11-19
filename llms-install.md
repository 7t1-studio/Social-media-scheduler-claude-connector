# Installing the Social media studio MCP server

Instructions for an AI agent (Cline and similar) setting up this server for a user.

Social media studio's MCP server is **hosted**. There is nothing to clone, build or run locally:
add the remote endpoint to the client's MCP settings.

## 1. Ask the user for an API key

The user needs a Social media studio account on a paid plan (Lite, Creator, Standard, Advanced or
Lifetime; paid plans start with a 7-day trial at https://so-me.studio/pricing).

Ask them to create an API key in **Settings → API** at
https://app.so-me.studio/settings?tab=api. Keys start with `sk_live_`. Never invent a key, and do
not print the key back in full once you have stored it.

## 2. Add the server

Add this entry to the MCP settings file (in Cline: **MCP Servers → Remote Servers → Edit
Configuration**), replacing the placeholder with the user's key:

```json
{
  "mcpServers": {
    "social-media-studio": {
      "type": "streamableHttp",
      "url": "https://api.so-me.studio/mcp",
      "headers": {
        "X-API-Key": "sk_live_your_key"
      }
    }
  }
}
```

- Transport: Streamable HTTP, `POST` only and stateless. A `GET` returns `405`; do not configure
  SSE.
- Clients that support MCP authorization can use OAuth 2.1 instead of the header: give only the
  URL and let the client open the sign-in page.

## 3. Check it works

Call `list_accounts`. It returns the social accounts connected to the user's workspace. If it
returns `401`, the key is missing, mistyped or revoked; if the list is empty, the user has not
connected any social accounts yet (they connect them at https://app.so-me.studio).

## Notes for using the tools

- Ask the user before any tool that publishes, schedules, edits or deletes. Saving a draft
  (`create_draft`) is the safe default when they have not said to publish.
- Check media with `validate_post_media` before posting it.
- Tool calls use MCP credits from the user's plan.

Docs: https://docs.so-me.studio/mcp/overview · Support: support@so-me.studio
