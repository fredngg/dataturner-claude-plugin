---
name: dataturner-mcp
description: Use DataTurner Hosted MCP tools safely and accurately to query Business Data, author custom object drafts and relationships, validate and save Record App drafts, author and simulate workflows, and configure Embedded Tib themes.
---

# DataTurner Hosted MCP Guide

Follow a read-before-write loop for every DataTurner MCP workflow. Never guess object keys, field keys, schema versions, draft versions, or workflow definition IDs — always inspect live tenant metadata first.

## 1. Querying Business Data (`objects:read`)
1. Call `discover_objects` (`{}`) to see readable core and custom objects.
2. Call `describe_object` with `object_key` to inspect exact field keys, types, and supported filter operators.
3. Call `query_objects` with `operation` (`lookup`, `list`, `aggregate`, or `group`), explicit `fields` or `measures`, and valid `filters` (`value` for scalar operators; `values` for `in` and `[start, end]` for `between`; omit both for `is_null`/`not_null`).

## 2. Authoring Custom Business Objects & Relationships (`objects:author`)
1. Call `list_business_object_drafts` and `get_business_object_draft` to read the current `schema_version` and existing fields.
2. Use `create_business_object_draft`, `add_business_object_field`, `update_business_object_field`, or `deprecate_business_object_field` with the exact `expected_schema_version`.
3. When the workspace opts in to live relationships, inspect existing links with `list_business_object_relationships` before calling `create_business_object_relationship` or `delete_business_object_relationship` (note: delete is immediate and destructive — confirm with the user first).

## 3. Authoring Record Apps (`apps:read`, `apps:author`)
1. Call `list_record_apps`, `get_record_app`, or `get_record_app_draft` to inspect existing specs and `draft_version` (use `0` for the first draft).
2. Call `describe_object` to confirm valid field keys on the owning object.
3. Always call `validate_record_app` first and fix any returned `problems` before calling `save_record_app_draft`.

## 4. Authoring & Simulating Workflows (`workflows:read`, `workflows:author`, `workflows:simulate`)
1. Call `get_workflow_authoring_catalog` to discover permitted node types, triggers, and matching profiles.
2. Inspect existing workflows with `list_workflows` and `get_workflow` to get `expected_latest_definition_id` (or `null` for a new workflow key).
3. Always validate with `preview_workflow_draft` before `save_workflow_draft`, and structurally check saved drafts with `simulate_workflow_draft`.
4. For runtime read-only simulations (when enabled), call `preview_workflow_simulation` first to obtain the published `expected_definition`, then `start_workflow_simulation`, `list_workflow_simulations`, `get_workflow_simulation`, and `get_workflow_simulation_step_detail`.

## 5. Embedded Tib Setup (`embed:read`, `embed:author`)
1. Call `list_embed_installations` to get `installation_id` and current `version`.
2. Verify contrast and tokens with `check_embed_theme` before calling `update_embed_theme`.

## Refusal Handling
All MCP refusals return `isError: true` with `structuredContent: {"status": "refused", "reason": "..."}`.
- `stale_version`: reload the draft/installation and retry with the new version.
- `mcp_capability_disabled` / `mcp_level_insufficient` / `insufficient_scope`: explain which workspace setting or OAuth scope is needed under **Admin → External AI (MCP)**.
