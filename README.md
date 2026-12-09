# DataTurner Claude Plugin (Staging Preview)

> **Environment notice:** This staging preview points `plugins/dataturner/.mcp.json` to the DataTurner staging MCP server (`https://dataturner-app-staging.up.railway.app/mcp`, OAuth issuer `https://labs.dataturner.io`). Switch `.mcp.json` to your production custom domain (e.g. `https://mcp.dataturner.io/mcp`) and set a dedicated `privacyPolicyUrl` before submitting to Anthropic's public directory.

Claude Code plugin marketplace and plugin bundle for **DataTurner Hosted MCP** (stateless Streamable HTTP + OAuth 2.1 PKCE).

## 1. Approve Claude in DataTurner (workspace admin, one-time)

In **Admin → External AI (MCP)**:
1. Set **Access** to **Read-only** or **Author (drafts & opt-in live)**.
2. Add the OAuth client to **Approved clients**:
   - **Claude Code (CIMD):** `https://claude.ai/oauth/claude-code-client-metadata`
   - **Claude.ai / Claude Desktop:** your approved Claude remote connector `client_id` / CIMD URL

## 2. Install in Claude Code (no URL typing)

```text
/plugin marketplace add fredngg/dataturner-claude-plugin
/plugin install dataturner@dataturner
```

Then run `/mcp`, select `dataturner`, and sign in on DataTurner in your browser.

## 3. Connect in Claude.ai & Claude Desktop

- **Before directory publication:** Open **Settings → Connectors → Add custom connector**, enter your DataTurner MCP URL (including `/mcp`), choose **OAuth**, and click **Connect**.
- **For one-click public install on `claude.ai` + Claude Desktop + Claude Code:** Submit the production MCP URL (e.g. `https://mcp.dataturner.io/mcp`) and this plugin bundle via [claude.ai/directory/manage](https://claude.ai/directory/manage).

## Switching from Staging to a Custom Domain / Production

Update the single `url` field in [`plugins/dataturner/.mcp.json`](plugins/dataturner/.mcp.json) once your custom domain CNAME (for example `https://mcp.labs.dataturner.io/mcp` or `https://mcp.dataturner.io/mcp`) is live and `MCP_RESOURCE_URL` is updated on both DataTurner API and Web services.

## Documentation

https://docs.dataturner.io/mcp/connect-claude
