---
name: dataturner-mcp
description: Use DataTurner Hosted MCP tools safely and accurately to query Business Data, author custom object drafts and relationships, validate and save Record App drafts, author and simulate workflows, and configure Embedded Tib themes.
---

# DataTurner Hosted MCP Guide

Follow a read-before-write loop for every DataTurner MCP workflow. Never guess object keys, field keys, schema versions, draft versions, or workflow definition IDs — always inspect live tenant metadata first.

## 1. Querying Business Data (`objects:read`)
1. Call `discover_objects` (`{}`) to see readable core and custom objects.
2. Call `describe_object` with `object_key` to inspect exact field keys, types, and supported filter operators.
3. Call `query_objects` (pass the key as `object`, not `object_key`) with a valid `operation`:
   - `lookup` or `list` (pass explicit `fields`)
   - `count` (total matching rows)
   - `measure` or `group` (pass `measures`; add `group_by` for `group`)
   - `time_series` (pass `measures`, `time_field`, and `time_grain`)
   - For `filters`: use `value` for scalar operators, `values` for `in` (up to 50) and `between` (`[start, end]`), and omit both for `is_null` / `not_null`.

## 2. Authoring Custom Business Objects & Relationships (`objects:author`)
1. Call `list_business_object_drafts` and `get_business_object_draft` to read the current `schema_version` and existing fields.
2. Use `create_business_object_draft`, `add_business_object_field`, `update_business_object_field`, or `deprecate_business_object_field` with the exact `expected_schema_version`.
3. When the workspace opts in to live relationships, inspect existing links with `list_business_object_relationships` before calling `create_business_object_relationship` or `delete_business_object_relationship` (delete is immediate and destructive — confirm with the user first).

## 3. Authoring Record Apps (`apps:read`, `apps:author`)
1. Call `list_record_apps`, `get_record_app`, or `get_record_app_draft` to inspect existing specs and `draft_version` (use `0` for the first draft).
2. Call `describe_object` (requires `objects:read`) to confirm valid field keys on the owning object.
3. Always call `validate_record_app` first and fix any returned `problems` before calling `save_record_app_draft`.

## 4. Authoring & Simulating Workflows (`workflows:read`, `workflows:author`, `workflows:simulate`)
1. Call `get_workflow_authoring_catalog` to discover permitted node types, triggers, and matching profiles (use `matching_after` to page matching profiles).
2. Inspect existing workflows with `list_workflows` and `get_workflow`; use the latest `definition_id` as `expected_latest_definition_id` (or `null` when creating a new workflow key).
3. Always validate with `preview_workflow_draft` before `save_workflow_draft`, and structurally check saved drafts with `simulate_workflow_draft`.
4. For runtime read-only simulations (when enabled), call `preview_workflow_simulation` first to obtain the published `definition_id` to pass as `expected_definition`. On `start_workflow_simulation`, generate a fresh client UUID for `decision_key` and reuse that same `decision_key` on retries so retries do not start duplicate simulations. Inspect results with `list_workflow_simulations`, `get_workflow_simulation`, and `get_workflow_simulation_step_detail`.

## 5. Embedded Tib Setup (`embed:read`, `embed:author`)
1. Call `list_embed_installations` and use each installation's `id` as `installation_id` along with its current `version`.
2. Verify contrast and tokens with `check_embed_theme` before calling `update_embed_theme`; use `get_embed_integration_guide` for host embed snippets.

## Refusal Handling
All MCP refusals return `isError: true` with `structuredContent: {"status": "refused", "reason": "..."}`. Full reference: https://docs.dataturner.io/mcp/overview#tool-refusals.
- `client_not_approved`: ask a workspace admin to add `https://claude.ai/oauth/claude-code-client-metadata` under **Admin → External AI (MCP) → Approved clients**.
- `mcp_disabled` / `mcp_capability_disabled` / `mcp_level_insufficient` / `insufficient_scope`: explain which workspace setting or OAuth scope is needed under **Admin → External AI (MCP)** (reconnect OAuth after enabling new scopes).
- `stale_version`: reload using the returned `current_schema_version`, `current_draft_version`, or `current_latest_definition_id` (or reload the installation) and retry.
- `validation_failed`: inspect `problems` (Record Apps) or `detail` (Business Data / workflows) and fix the payload.
- `invalid_request`: check schema types, strict booleans, and required fields.
- `tenant_busy_retry` / `rate_limited`: wait briefly and retry.
- `permission_denied` / `read_authority_changed`: operator permissions changed or are insufficient; do not retry blindly.
