# Cursor configuration

Add this to `.cursor/mcp.json` in your project, or to `~/.cursor/mcp.json` for all projects. Replace the placeholder with your own API key from So-me Studio.

```json
{
  "mcpServers": {
    "so-me-studio": {
      "url": "https://api.so-me.studio/mcp",
      "headers": {
        "X-API-Key": "<YOUR_SO_ME_API_KEY>"
      }
    }
  }
}
```
