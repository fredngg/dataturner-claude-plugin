# DataTurner Labs plugin for Claude Code

Use this staging preview with a DataTurner Labs workspace at `https://labs.dataturner.io`. It includes the `dataturner-mcp` skill and connects to `https://mcp.labs.dataturner.io/mcp` using browser OAuth.

## Set up your staging workspace

In **Admin → External AI (MCP)** on Labs, a workspace admin sets **Access** to **Read-only** or **Author (drafts & opt-in live)** and adds `https://claude.ai/oauth/claude-code-client-metadata` to **Approved clients**.

## Install in Claude Code

Add the marketplace if needed, then install:

```text
/plugin marketplace add fredngg/dataturner-claude-plugin
/plugin install dataturner-labs@dataturner
```

Run `/mcp`, select **dataturner-labs**, and sign in to Labs in your browser. You can invoke the skill with `/dataturner-labs:dataturner-mcp` whether you install Labs on its own or alongside the production plugin.

## Connect in Claude.ai or Claude Desktop

Open **Settings → Connectors → Add custom connector**, enter `https://mcp.labs.dataturner.io/mcp`, and sign in to Labs with OAuth. A staging workspace admin must approve the remote connector's OAuth client ID or client metadata URL.

[DataTurner MCP documentation](https://docs.dataturner.io/mcp/connect-claude)
