# Workflows and simulation reference

## Reading workflows (`workflows:read`)

- `list_workflows` accepts `match` (name, `workflow_key`, or exact definition UUID), `limit` (1–50, default 20), and `cursor`. A name returns up to three matches. A UUID matches exactly. For a paged list, pass each response's `next_cursor` as `cursor` until `next_cursor` is `null`. Paging continues up to the server's offset limit. The server trims pages automatically to fit the 16 KiB response budget, so a page can contain fewer rows than the requested `limit: 50`.
- `get_workflow`: supply `workflow_key` **or** `definition_id` (UUID). Use it to inspect the current definition and manual-start form fields.

## Authoring drafts (`workflows:author`)

Requires the **Author (drafts & opt-in live)** access level and an explicit tenant-wide `workflow.edit` role assignment.

### Loop

1. **`get_workflow_authoring_catalog`**: read the available node types and matching profiles. Page profiles with `matching_after` (pattern `^[a-z][a-z0-9_]{0,63}$`). Use only node types listed here.
2. **Get the lock value.** For an existing workflow, call `get_workflow` (or `list_workflows`) and note the latest `definition_id`. For a new `workflow_key`, the lock value is `null`.
3. **`preview_workflow_draft`** `{workflow_key, definition}`: validates and structurally simulates without saving. Fix every reported issue and preview again until it's clean.
4. **`save_workflow_draft`** `{workflow_key, definition, expected_latest_definition_id}`. All three are required. `expected_latest_definition_id` is the latest `definition_id` from step 2, or `null` for a new key. Confirm with the user before saving.
5. **`simulate_workflow_draft`** `{definition_id}`: structurally simulates the **saved** definition, using the `definition_id` returned by the save.

### Definition shape

```json
{
  "schema_version": 1,
  "workflow_key": "example_workflow",
  "name": "Example workflow",
  "nodes": [
    {"id": "start", "type": "trigger", "config": {"context": "scheduled"}},
    {"id": "done", "type": "end", "config": {}}
  ],
  "edges": [{"from": "start", "to": "done"}]
}
```

- `workflow_key` matches `^[a-z][a-z0-9_]{0,63}$` and must equal `definition.workflow_key`.
- `nodes` are `{id, type, config}`. `edges` are `{from, to}`.
- When editing, start from the `get_workflow` definition. Don't rebuild from memory.

### Optimistic lock failures

- `conflict` or a save rejection after someone else saved: re-read with `get_workflow`, take the new latest `definition_id` as `expected_latest_definition_id`, re-apply your change, preview, and save.
- `workflow_retired`: the workflow must be restored in the Console before you can save a draft.
- `validation_failed`: read `detail`, fix, and preview again.

## Runtime simulation (`workflows:simulate`)

Off by default. An admin enables **Run workflow simulations** (and optionally **Workflow simulation record details**) under **Live data**. Existing OAuth connections must reconnect to get `workflows:simulate`. Simulations are read-only and can't carry out business actions, but they read workspace records and use AI credits. Confirm with the user before starting one.

Works only on **published manual-start** workflows.

### Loop

1. **`preview_workflow_simulation`** `{workflow_key, input?, record?, approval_assumption?}`
   - `input`: JSON map of manual-start trigger values, ≤ 8 KiB serialized. Get the expected start-form fields from `get_workflow`.
   - `record` (record-bound workflows): `{object_key, record_id, version}`. `object_key` is a published custom object key, `record_id` is a UUID, and `version` is the record's current optimistic-lock version **string**.
   - `approval_assumption`: `granted` (default) or `declined`. It controls how approval steps branch.
   - Returns the published definition UUID that you pass to the next step.
2. **`start_workflow_simulation`** `{workflow_key, expected_definition, decision_key, input?, record?, approval_assumption?}`
   - `expected_definition`: the published definition UUID from the preview.
   - `decision_key`: a UUID **you generate once** for this start. **Reuse the same `decision_key` on every retry** (`tenant_busy_retry`, timeouts) so you never start a duplicate. Only use a new key when the user wants a new, separate simulation.
   - Send the same `input`, `record`, and `approval_assumption` you previewed.
   - Returns a `claim_id`.
3. **`list_workflow_simulations`** `{workflow_key?, limit?}`: `limit` is 1–20 (default 20). Use it to find recent `claim_id`s.
4. **`get_workflow_simulation`** `{claim_id, sequence?}`: summary. The optional `sequence` (1–200) adds one step summary.
5. **`get_workflow_simulation_step_detail`** `{claim_id, sequence}`: step details and permitted record references. Needs the **Workflow simulation record details** setting. Also works for simulations started in the Console.

`simulation_unavailable` means the claim or step doesn't exist or isn't visible. Re-list. Don't guess IDs.
