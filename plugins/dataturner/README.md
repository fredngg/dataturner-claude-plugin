# DataTurner Claude Plugin (Staging Preview)

> **Environment notice:** This preview bundle currently points `.mcp.json` to the DataTurner **staging** MCP server (`https://dataturner-app-staging.up.railway.app/mcp`, OAuth issuer `https://labs.dataturner.io`). Before submitting to Anthropic's public directory (`claude.ai/directory/manage`), update `.mcp.json` to your production custom domain (e.g. `https://mcp.dataturner.io/mcp`) and set a dedicated `privacyPolicyUrl`.

Connect Claude Code to **DataTurner Hosted MCP** over stateless Streamable HTTP with browser-based OAuth 2.1 (PKCE + CIMD) — no API keys or secrets stored locally.

## Prerequisites (DataTurner workspace admin)

In **Admin → External AI (MCP)** on `https://labs.dataturner.io`:
1. Set **Access** to **Read-only** or **Author (drafts & opt-in live)** (and enable any optional capabilities such as Business Data relationships, workflow simulations, or Embedded Tib setup).
2. Add Claude Code's official CIMD client ID to **Approved clients**:
   ```text
   https://claude.ai/oauth/claude-code-client-metadata
   ```

## Install in Claude Code

Test locally right away:
```bash
claude --plugin-dir /path/to/dataturner-claude-plugin/plugins/dataturner
```

Or once published to GitHub:
```text
/plugin marketplace add fredngg/dataturner-claude-plugin
/plugin install dataturner@dataturner
```

Then run `/mcp` in Claude Code, select **dataturner**, and complete sign-in and workspace consent in your browser.

## What Is Included

- **Hosted MCP server (`.mcp.json`):** Stateless Streamable HTTP endpoint exposing DataTurner's 32 OAuth-scoped tools (Business Data discovery/queries, custom object drafts & relationships, Record App drafts, workflow authoring & simulation, and Embedded Tib theme setup).
- **Skill (`skills/dataturner-mcp`):** Guides Claude through DataTurner's read-before-write patterns, optimistic locking, idempotent simulation retries, and refusal handling.

## Documentation

Full tool reference and authentication contract: https://docs.dataturner.io
