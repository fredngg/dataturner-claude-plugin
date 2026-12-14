# DataTurner plugin for Claude

Connect Claude to DataTurner so it can query your business data, author drafts, and inspect workflows. You sign in with your browser. There are no API keys to copy and no URLs to type in Claude Code.

This plugin connects to DataTurner production. Staging testers can install `dataturner-labs@dataturner` using the [Labs setup guide](../dataturner-labs/README.md).

## What you get

- **39 DataTurner tools** across Business Data, workflows (including opt-in publish/activate), workflow simulation, Record Apps, opt-in Live Artifacts, and Embedded Tib.
- A **`dataturner-mcp` skill** that teaches Claude the exact tool parameters, the read-before-write rules (no invented IDs or versions, confirmation before destructive deletes), and how to recover from refusals.
- A **`live-artifacts` skill** that enforces loading the live server authoring guide (`get_live_artifact_authoring_guide`), discovering Atlas fields/workflows before writing manifests, keeping customer records out of shared HTML, and returning a DataTurner Console link for human review and publication.

The tools you see depend on your workspace's access level and on the scopes you approve at sign-in.

## Before you start: one-time workspace admin setup

A workspace admin configures access under **Admin → External AI (MCP)** on `https://app.dataturner.io`.

1. **Set the access level.** Choose `Read-only` or `Author (drafts & opt-in live)`. Author is needed for any draft or theme edits.
2. **Approve the Claude client.** Add this URL to **Approved clients**:
   ```
   https://claude.ai/oauth/claude-code-client-metadata
   ```

Optional switches (all start **off**):
- **Manage Business Data relationships**: list, create, and delete live relationships.
- **Draft Live Artifacts** (`apps:author`): create, read, edit, and preview interactive Live Artifact drafts on Record Apps. Shared publication stays in DataTurner Console.
- **Publish and activate workflows** (`workflows:publish`): publish workflow drafts and activate or deactivate workflows live.
- Under **Live data**: **Run workflow simulations** and **Workflow simulation record details**. Reconnect Claude after you turn these on.
- **Embedded Tib** (`embed:read` / `embed:author`): theme checks and edits. These need tenant-wide `iam.manage`.

Some author tools also need roles on your user: `workflow.edit` for workflow drafts and `schema.edit` for Record App drafts.

## Install

### Option 1: Claude Code from the GitHub marketplace (recommended)

1. In Claude Code, run:
   ```
   /plugin marketplace add fredngg/dataturner-claude-plugin
   /plugin install dataturner@dataturner
   ```
2. Run `/mcp`, select **dataturner**, and choose to authenticate.
3. **Sign in on DataTurner** in the browser window that opens, then approve the requested access.

### Option 2: Claude Code from a shared `.zip` or local folder

1. Unzip the marketplace bundle into `./dataturner-claude-plugin`, then start Claude Code with the production plugin directory:
   ```
   claude --plugin-dir ./dataturner-claude-plugin/plugins/dataturner
   ```
   Or add the unzipped folder as a local marketplace from inside Claude Code:
   ```
   /plugin marketplace add ./dataturner-claude-plugin
   /plugin install dataturner@dataturner
   ```
2. Run `/mcp`, select **dataturner**, and choose to authenticate.
3. **Sign in on DataTurner** in the browser, then approve the requested access.

### Option 3: Claude.ai or Claude Desktop

1. Open **Settings → Connectors → Add custom connector**.
2. Enter the URL `https://mcp.dataturner.io/mcp`. It uses OAuth, so leave any key or header fields empty.
3. Click **Connect** and **sign in on DataTurner** in the browser.

The plugin's skill is for Claude Code only. In Claude.ai and Desktop you get the tools without the skill's guidance.

## Try it: 5 starter prompts

Paste any of these after you sign in:

1. **Explore your data**
   > Using DataTurner, list the Business Data objects I can read, then describe the one that looks most like products or items and tell me which fields I can filter on.

2. **Quick analytics**
   > In DataTurner, pick the main items object and count its records grouped by status. Show the top 10 groups as a table.

3. **Understand a workflow**
   > List my DataTurner workflows, pick the most recently updated one, and explain step by step what it does.

4. **Draft a custom object (safe: unpublished draft)**
   > In DataTurner, plan a new custom object called `site_visit` with fields for visit date, notes, and status (planned / done / cancelled). Show me the exact tool calls first and wait for my OK before you create anything.

5. **Review a Record App**
   > List my DataTurner Record Apps. For one of them, read its current draft, validate it, and summarise any problems, but don't save changes.

## Troubleshooting

| You see | Do this |
|---|---|
| `client_not_approved` | Ask your admin to add `https://claude.ai/oauth/claude-code-client-metadata` to **Approved clients**, then reconnect with `/mcp`. |
| `insufficient_scope` or missing tools | Reconnect with `/mcp` and approve the scopes. If they aren't offered, your admin must enable the capability or raise the access level. |
| `mcp_capability_disabled` | Your admin must turn on that capability (relationships, simulations, or embed). |
| `permission_denied` | Your user lacks the needed role (for example `workflow.edit`, `schema.edit`, or `iam.manage`). |
| `rate_limited` | Wait about a minute. The limit is a sliding one-minute window per workspace and client. |
| Signed out or sign-in keeps reappearing | Run `/mcp` and sign in again. After an access-level downgrade you must consent again. |

## Privacy and security

- This plugin contains **no secrets**. Access uses short-lived OAuth tokens issued to you after you sign in.
- DataTurner records a content-free audit event for each tool call. See [Egress and governance](https://docs.dataturner.io/security/egress-and-governance).
- Full setup docs: <https://docs.dataturner.io/mcp/connect-claude>

License: MIT
