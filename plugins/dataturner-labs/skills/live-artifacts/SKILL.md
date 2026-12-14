---
name: live-artifacts
description: Use when the user asks Claude to build, inspect, edit, or preview an interactive DataTurner Live Artifact (custom interactive Record App view) over DataTurner Hosted MCP. Enforces live authoring guide loading, Model Atlas schema discovery, no embedded customer data, dual-mode draft editing, and Console-only publication.
---

# Authoring DataTurner Live Artifacts over MCP

Live Artifacts are interactive HTML, CSS, SVG/Canvas, and JavaScript views attached to a DataTurner Record App (`object_key` + `record_id`). Publication stays strictly inside the DataTurner Console — MCP only drafts, validates, and returns a Console preview/publish link.

**Prerequisites:** Workspace access level **Author**, **Draft Live Artifacts** enabled in **Admin → External AI (MCP)**, OAuth scope `apps:author`, and a tenant-wide `schema.edit` role on the signed-in user (outlet-scoped editors receive `outlet_scope_unsupported`).

## Tool mapping (server guide → MCP)

The server's authoring guide uses Tib tool names. Use these exact MCP equivalents:

| Server guide name | MCP tool | Mode |
|---|---|---|
| `tib_load_skill("live-artifact-authoring")` | `get_live_artifact_authoring_guide` | Read |
| `tib_get_artifact_source` | `get_live_artifact` | Read |
| `tib_create_artifact_draft` | `create_live_artifact_draft` | Draft write |
| `tib_edit_artifact_draft` | `edit_live_artifact_draft` | Draft write |
| `tib_preview_artifact_draft` | `preview_live_artifact_draft` | Read + validate |

## Mandatory authoring loop

1. **Load the live server guide first.** Always call `get_live_artifact_authoring_guide` at the start of the task. Never rely on memory for allowed HTML/SVG/Canvas tags, JS sandbox rules, Design Foundation classes (`.card`, `.kpi`, `.badge`), or `window.dataturner.callTool(...)` manifest bindings — the server owns the current rules.
2. **Discover exact Atlas metadata (never guess keys).**
   - Call `describe_object` (`object_key: "custom.<key>"`) and `get_record_app_draft` (`object_key: "<bare_key>"`) to get the published field keys, visible row-list columns, reference targets, relationship edges, and current `draft_version` (`0` if no draft exists yet).
   - If the UI triggers manual workflows, call `list_workflows` / `get_workflow` to get exact published workflow keys and pinned `expected_definition` UUIDs.
   - If an artifact already exists on that object, call `get_live_artifact` (`include_html: true` when you need source, `include_html: false` when you only need `draft_version`, `sha256`, and `manifest`).
3. **Never embed customer data in shared source.**
   - Author against field keys and synthetic placeholders only. Live records are fetched at runtime through `window.dataturner.callTool(...)` (`get_record`, `get_related_records`, `search_reference`, `validate_record`, `compute_bom`, `cost_components`).
   - Do not put customer names, real row IDs, prices, or sample query output in `title`, `html`, comments, or `manifest`.
   - You do **not** need a `record_id` to build a clickable preview link — `/console/artifacts/preview?object_key=<key>&draft=1` opens the editor's first readable record automatically.
4. **Create or edit the draft cleanly.**
   - **New artifact:** Call `create_live_artifact_draft` with `object_key`, `draft_version` (from `get_record_app_draft`), `title`, `html` (≤ 100,000 UTF-8 bytes), and `manifest`. For multi-tab apps, separate each tab with explicit `<!-- TAB: <name> -->` markers and modular per-tab render functions (e.g. `renderTab2()`) so future edits stay surgical.
   - **Update existing artifact:** Call `edit_live_artifact_draft` with `object_key`, `draft_version`, and `base_sha256` (from `get_live_artifact` or the previous save), plus:
     - **Prefer `edits`** (1–20 ordered `{find, replace}` pairs, each matching exactly once) for incremental refinements so untouched tabs stay intact, **OR**
     - `html` only for a full redesign. Never pass both `edits` and `html` in the same call.
     - Optional `title` and/or complete replacement `manifest` in the same atomic call when a tab gains new fields, `related_reads`, or `workflows` (omit `manifest` when bindings are unchanged).
   - Never pass `"artifact"` inside `save_record_app_draft` or `validate_record_app` — layout tools refuse it and preserve any existing artifact automatically.
5. **Fix validation and concurrency refusals cleanly.**
   - `validation_failed`: Read every item in `problems` (`path` + `message`), fix the HTML/JS rule or manifest binding, and retry against the unchanged `draft_version` and `base_sha256`.
   - `stale_version` or `conflict`: Reload with `get_live_artifact` (or `get_record_app_draft`), re-apply your changes, and retry with the fresh `draft_version` and `base_sha256`.
   - HTTP `413`: Keep the full JSON-RPC request under 256 KiB (and raw HTML ≤ 100,000 UTF-8 bytes).
6. **Validate, preview, and hand off for human publication.**
   - Call `preview_live_artifact_draft` with `object_key` (omit `record_id` unless the user gave you a specific record UUID).
   - Present the returned clickable `preview_url` (for example `https://.../console/artifacts/preview?object_key=<key>&draft=1`) and summarise what changed in the UI and `manifest`.
   - **Never claim the artifact is published.** Tell the user to open the link in DataTurner Console, test the interactive preview against live data, check the review box, and click **Publish artifact**. If `has_unpublished_page_changes` is `true`, mention that unpublished Record App layout edits exist on the same draft.
