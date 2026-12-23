# Connect Claude to Social media studio

Social media studio (powered by So-me Studio) comes with its own connector. The connector carries the 79 tools listed in [tools.md](tools.md). You need a So-me Studio account with API/MCP access and social accounts connected in So-me Studio.

## Install from the Claude directory

1. On claude.ai or in the desktop app, open **Customize > Plugins**, find **Social media studio**, and add it. In Claude Code, run `/plugin` and add it from the directory.
2. Connect the plugin's connector: on claude.ai and in Cowork from the plugin's **Connectors** tab, in Claude Code with `/mcp`.
3. Sign in to So-me Studio in the browser window and approve the connection.
4. Ask Claude to list your connected accounts or to draft a post.

On Team and Enterprise plans, an Owner may need to add the connector for the organization first; members then connect with their own So-me Studio account.

## Troubleshooting

### The connector shows Connect or Reconnect

Sign-in did not finish. Select **Connect** again and complete the So-me Studio sign-in and approval in the browser. Allow pop-ups for claude.ai if the window does not open.

### A tool says the workspace has no API/MCP access or no credits

The So-me Studio workspace plan or credit balance blocks the call. Check the workspace in So-me Studio.

## More

- Product docs: https://docs.so-me.studio/mcp/overview
