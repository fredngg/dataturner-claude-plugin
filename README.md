# DataTurner Claude Code Marketplace

Connect Claude to DataTurner Hosted MCP to query Business Data, author drafts, and inspect workflows. Use the production plugin for customer workspaces and the Labs plugin for staging workspaces.

## Production setup

At `https://app.dataturner.io`, a workspace admin opens **Admin → External AI (MCP)**, sets **Access** to **Read-only** or **Author (drafts & opt-in live)**, and adds `https://claude.ai/oauth/claude-code-client-metadata` to **Approved clients**.

In Claude Code, run:

```text
/plugin marketplace add fredngg/dataturner-claude-plugin
/plugin install dataturner@dataturner
```

Run `/mcp`, select **dataturner**, and sign in to DataTurner in your browser. The plugin connects to `https://mcp.dataturner.io/mcp`.

For Claude.ai or Claude Desktop, open **Settings → Connectors → Add custom connector**, enter `https://mcp.dataturner.io/mcp`, and connect using OAuth. A workspace admin must approve the remote connector's OAuth client ID or client metadata URL. [Production setup and troubleshooting](plugins/dataturner/README.md)

## Labs setup for staging testers

At `https://labs.dataturner.io`, a staging workspace admin configures access and approves the Claude Code client under **Admin → External AI (MCP)**. After adding the marketplace, install the Labs plugin:

```text
/plugin install dataturner-labs@dataturner
```

Run `/mcp`, select **dataturner-labs**, and sign in to Labs in your browser. The plugin connects to `https://mcp.labs.dataturner.io/mcp`. [Labs setup guide](plugins/dataturner-labs/README.md)

You can install either plugin on its own or install both. Claude Code gives the bundled skills distinct names (`/dataturner:dataturner-mcp`, `/dataturner:live-artifacts`, `/dataturner-labs:dataturner-mcp`, `/dataturner-labs:live-artifacts`).

## Documentation

[Connect Claude to DataTurner](https://docs.dataturner.io/mcp/connect-claude)
