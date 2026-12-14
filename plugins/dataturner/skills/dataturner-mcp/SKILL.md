---
name: dataturner-mcp
description: Use when the user asks Claude to read, query, or author anything through DataTurner Hosted MCP, including Business Data objects and records, custom object drafts and fields, Business Data relationships, workflows (drafts, publish, activate, and simulations), Record Apps, Live Artifacts, or Embedded Tib themes. Covers exact tool names, parameters, scopes, read-before-write rules, and refusal recovery.
---

# DataTurner Hosted MCP

DataTurner Hosted MCP exposes 39 tools over stateless Streamable HTTP with OAuth 2.1. If multiple DataTurner servers are connected, use the one for the user's intended workspace. Available tools depend on the scopes granted to your token and the workspace settings in **Admin → External AI (MCP)**.

## Core discipline: read before write

1. **Never invent keys, IDs, or versions.** Every `object_key`, `field_key`, `workflow_key`, `definition_id`, `relationship_id`, `installation_id`, `claim_id`, `schema_version`, `draft_version`, and installation `version` must come from a tool result in this session.
2. **Read, then validate, then write.** Fetch the current state, check the payload with the matching preview or validate tool, and only then save.
3. **Write tools are non-idempotent** (except `start_workflow_simulation`, which is idempotent by `decision_key`). After a failed or uncertain write, re-read the state before you retry. Never blindly resend.
4. **`delete_business_object_relationship` is destructive and immediate.** Show the user the relationship (from `list_business_object_relationships`) and get explicit confirmation first. `create_business_object_relationship` is also live immediately, so confirm it too.
5. **Object key forms differ by tool.** Read the parameter description before you call:
   - `describe_object`, `query_objects`, relationship tools: prefixed (`core.item`, `custom.site_visit`).
   - Business Data draft tools and Record App tools: the bare custom key (`site_visit`, no `custom.` prefix).
   - `query_objects` takes **`object`**. Every other tool takes **`object_key`**.

## Capability families

### 1. Business Data
| Tool | Scope | Key params |
|---|---|---|
| `discover_objects` | `objects:read` | none |
| `describe_object` | `objects:read` | `object_key` |
| `query_objects` | `objects:read` | `object`, `operation`, `fields`, `filters`, `measures`, `group_by`, `order`, `limit`, `search`, `identity_ref`, `time_field`, `time_grain`, `model_checksum` |
| `list_business_object_drafts` | `objects:author` | `include_deprecated` |
| `get_business_object_draft` | `objects:author` | `object_key` |
| `create_business_object_draft` | `objects:author` | `object_key`, `label`, `source`, `workflow_managed` |
| `add_business_object_field` | `objects:author` | `object_key`, `field_key`, `expected_schema_version`, `label`, `field_type`, `constraints`, `default_value`, `required`, `indexable`, `model_visible` |
| `update_business_object_field` | `objects:author` | `object_key`, `field_key`, `expected_schema_version`, `patch` |
| `deprecate_business_object_field` | `objects:author` | `object_key`, `field_key`, `expected_schema_version` |
| `list_business_object_relationships` | `objects:author` | `object_key`, `include_core` |
| `create_business_object_relationship` | `objects:author` | `source_object_key`, `source_field`, `target_object_key`, `target_field`, `cardinality`, `label` |
| `delete_business_object_relationship` | `objects:author` | `relationship_id` |

Flow: `discover_objects` → `describe_object` → `query_objects`. For schema edits, call `get_business_object_draft` and pass its `schema_version` as `expected_schema_version`. The relationship tools also need **Manage Business Data relationships** turned on.

### 2. Workflows (read and author)
| Tool | Scope | Key params |
|---|---|---|
| `list_workflows` | `workflows:read` | `match`, `limit`, `cursor` |
| `get_workflow` | `workflows:read` | `workflow_key` or `definition_id` |
| `get_workflow_authoring_catalog` | `workflows:author` | `matching_after` |
| `preview_workflow_draft` | `workflows:author` | `workflow_key`, `definition` |
| `save_workflow_draft` | `workflows:author` | `workflow_key`, `definition`, `expected_latest_definition_id` |
| `simulate_workflow_draft` | `workflows:author` | `definition_id` |
| `publish_workflow_draft` | `workflows:publish` | `workflow_key`, `expected_definition_id` |
| `activate_workflow` | `workflows:publish` | `workflow_key`, `expected_definition_id`, `active` |

For `list_workflows`, request up to `limit: 50` and pass each `next_cursor` back as `cursor` until it is `null`. The server pages up to its offset limit and trims pages automatically to fit the 16 KiB response budget.

`expected_latest_definition_id` is required. Pass the current latest `definition_id`, or `null` for a brand-new `workflow_key`. Authoring requires an explicit tenant-wide `workflow.edit` role.

### 3. Runtime workflow simulation (read-only, uses AI credits)
| Tool | Scope | Key params |
|---|---|---|
| `preview_workflow_simulation` | `workflows:simulate` | `workflow_key`, `input`, `record`, `approval_assumption` |
| `start_workflow_simulation` | `workflows:simulate` | `workflow_key`, `expected_definition`, `decision_key`, `input`, `record`, `approval_assumption` |
| `list_workflow_simulations` | `workflows:simulate` | `workflow_key`, `limit` |
| `get_workflow_simulation` | `workflows:simulate` | `claim_id`, `sequence` |
| `get_workflow_simulation_step_detail` | `workflows:simulate` | `claim_id`, `sequence` |

Generate one UUID `decision_key` per intended start and reuse it on every retry.

### 4. Record Apps
| Tool | Scope | Key params |
|---|---|---|
| `list_record_apps` | `apps:read` | none |
| `get_record_app` | `apps:read` | `object_key` |
| `get_record_app_draft` | `apps:author` | `object_key` |
| `validate_record_app` | `apps:author` | `object_key`, `spec` |
| `save_record_app_draft` | `apps:author` | `object_key`, `spec`, `draft_version` |

`draft_version` comes from `get_record_app_draft`. Use `0` for the first draft. Record App draft tools need tenant-wide `schema.edit`. Never pass `"artifact"` inside `validate_record_app` or `save_record_app_draft`; layout saves preserve any existing Live Artifact automatically.

### 5. Live Artifacts (opt-in draft authoring; Console-only publication)
| Tool | Scope | Key params |
|---|---|---|
| `get_live_artifact_authoring_guide` | `apps:author` | none |
| `get_live_artifact` | `apps:author` | `object_key`, `include_html` |
| `create_live_artifact_draft` | `apps:author` | `object_key`, `draft_version`, `title`, `html`, `manifest` |
| `edit_live_artifact_draft` | `apps:author` | `object_key`, `draft_version`, `base_sha256`, `html` or `edits`, `title`, `manifest` |
| `preview_live_artifact_draft` | `apps:author` | `object_key`, `record_id` |

Requires **Draft Live Artifacts** enabled in **Admin → External AI (MCP)** and tenant-wide `schema.edit`. Always load the bundled **`live-artifacts` skill** and call `get_live_artifact_authoring_guide` first. Publication stays in DataTurner Console.

### 6. Embedded Tib
| Tool | Scope | Key params |
|---|---|---|
| `list_embed_installations` | `embed:read` | none |
| `check_embed_theme` | `embed:read` | `theme` |
| `get_embed_integration_guide` | `embed:read` | `installation_id` |
| `update_embed_theme` | `embed:author` | `installation_id`, `theme`, `version` |

All four need live tenant-wide `iam.manage`. Always run `check_embed_theme` before `update_embed_theme`.

## Refusal recovery

A refused call returns `isError: true` with `structuredContent` `{"status": "refused", "reason": "..."}`.

| `reason` | What to do |
|---|---|
| `client_not_approved` | Stop. A workspace admin must add the client to **Approved clients** in Admin → External AI (MCP), then the user reconnects. |
| `insufficient_scope` | The token lacks the scope. The user reconnects or re-consents. If the workspace doesn't allow the scope, an admin must enable it. |
| `mcp_capability_disabled` | An admin must turn the capability on (for example relationships, simulation, embed). For `workflows:simulate`, reconnect after enabling. |
| `mcp_level_insufficient` / `mcp_disabled` | An admin must raise the access level or enable MCP. Don't retry. |
| `permission_denied` | The user lacks the role (for example `workflow.edit`, `schema.edit`, `iam.manage`). Report it. Don't retry. |
| `outlet_scope_unsupported` | The user has `schema.edit` only at an outlet scope; Live Artifact drafting requires tenant-wide `schema.edit`. Report it. Don't retry. |
| `stale_version` | Re-read with `get_record_app_draft` or `list_embed_installations`, re-apply the change, and save with the fresh version. |
| `conflict` | State changed. Re-read (`get_business_object_draft`, `get_workflow`, etc.) and rebuild the request from fresh values. |
| `validation_failed` | Read `problems` (Record Apps) or `detail` (Business Data, workflows). Fix the payload and re-validate before you save. |
| `invalid_request` | The arguments failed schema validation. Check names, types, and limits against the tool schema. |
| `tenant_busy_retry` | Retry the same call after a short pause. For `start_workflow_simulation`, reuse the same `decision_key`. |
| `rate_limited` | A sliding one-minute window applies per tenant and client. Wait, then continue with fewer calls. `tools/list` counts too. |
| `read_authority_changed` | Authority changed mid-call. Re-run the read once. If it repeats, stop and report. |
| `workflow_retired` | The workflow must be restored in the Console before you save a draft. |
| `object_unavailable` / `field_unavailable` / `workflow_unavailable` / `app_unavailable` / `relationship_unavailable` / `simulation_unavailable` / `embed_unavailable` | The ID or key doesn't exist or isn't visible to this user. Re-discover it with the list tool. Never guess. |
| `source_unavailable` | Upstream failure. Retry once later, then report. |

HTTP `401` (missing or expired token) is handled by the client's OAuth flow. In Claude Code, run `/mcp` to sign in again. If a token refresh returns `invalid_grant`, the user must consent again.

## References (load when building payloads)

- `references/business-data.md`: `query_objects` operations, filter rules, field types and `constraints`, `patch` rules, relationship cardinality.
- `references/workflows-and-simulation.md`: workflow draft authoring loop, optimistic locking, runtime simulation.
- `references/record-apps-and-embed.md`: Record App `spec` v1, block kinds, and Embedded Tib theme tokens.
