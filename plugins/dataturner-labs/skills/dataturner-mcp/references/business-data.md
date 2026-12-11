# Business Data reference

Scopes: `objects:read` (discover, describe, query) and `objects:author` (drafts, fields, relationships).

## Object key forms

| Tool(s) | Parameter | Form |
|---|---|---|
| `describe_object` | `object_key` | `core.item` or `custom.<key>` (max 120) |
| `query_objects` | `object` | `core.item` or `custom.<key>` (max 120) |
| Draft tools (`get_`/`create_business_object_draft`, `add_`/`update_`/`deprecate_business_object_field`) | `object_key` | bare snake_case key, no `custom.` prefix (max 64) |
| `list_business_object_relationships` | `object_key` (optional) | `core.item` or `custom.<key>` (max 80) |
| `create_business_object_relationship` | `source_object_key`, `target_object_key` | `core.item` or `custom.<key>` (max 80) |

## `query_objects`

Required: `object`, `operation`. Always call `describe_object` first to learn readable fields, supported operators, and named conditions.

| `operation` | Use | Relevant params |
|---|---|---|
| `lookup` | One record | `identity_ref` (server-issued sealed ref from a prior read), `fields` |
| `list` | Rows | `fields`, `filters`, `order`, `limit`, `search` |
| `count` | Row count | `filters` |
| `measure` | Aggregates over all matching rows | `measures`, `filters` |
| `group` | Aggregates per group | `group_by` (max 2), `measures`, `order`, `limit` |
| `time_series` | Aggregates per time bucket | `time_field`, `time_grain` (`day`/`week`/`month`), `measures` |

Limits: `fields` ≤ 40, `filters` ≤ 16 (combined with AND), `measures` ≤ 4, `group_by` ≤ 2, `order` ≤ 2, `limit` 1–50 (default 20), `search` 1–120 chars. Optional `model_checksum` (64 lowercase hex from `describe_object`) pins the schema contract.

### Filters

Two shapes. Both are `additionalProperties: false`.

**FieldFilter** `{field, op, value?, values?}`. `op` is one of `eq`, `ne`, `in`, `gt`, `gte`, `lt`, `lte`, `between`, `is_null`, `not_null`.

| `op` | Supply |
|---|---|
| `eq`, `ne`, `gt`, `gte`, `lt`, `lte` | `value` (string, integer, or boolean) |
| `in` | `values`: up to 50 strings or integers. Omit `value`. |
| `between` | `values`: exactly `[start, end]`. Omit `value`. |
| `is_null`, `not_null` | Neither `value` nor `values`. |

Pass money as exact decimal **text** (`"1250.00"`) and dates as ISO text (`"2026-12-01"`). Only use operators that `describe_object` lists as supported for the field.

**ConditionFilter** `{condition, negate?}`. `condition` is a named semantic condition key advertised by `describe_object`. `negate: true` inverts it.

### Measures and order

- `MeasureSpec` `{op, field?, alias?}`. `op` is one of `count`, `sum`, `min`, `max`, `avg`. Omit `field` for a row count. `alias` matches `^[a-z][a-z0-9_]{0,79}$`.
- `OrderKey` `{field, direction}`. `direction` is `asc` or `desc`. `field` may be a readable field or a measure `alias`.

Example:
```json
{"object": "core.item", "operation": "group", "group_by": ["status"],
 "measures": [{"op": "count", "alias": "n"}], "order": [{"field": "n", "direction": "desc"}], "limit": 10}
```

## Custom object drafts

- `create_business_object_draft`: `object_key`, `label` (1–120), `source` (`stored` default, or `connection`), `workflow_managed` (default `false`). The new object is unpublished.
- `get_business_object_draft` returns field definitions and the current `schema_version`. Every field write needs `expected_schema_version` equal to that value. Re-read after each write, because the version changes.
- `list_business_object_drafts`: `include_deprecated` (default `false`).

### Field types and `constraints`

`field_type` is one of `string`, `integer`, `number`, `boolean`, `date`, `string_list`, `row_list`.

| `field_type` | Allowed `constraints` keys |
|---|---|
| `string` | `minLength`, `maxLength`, `enum` |
| `integer`, `number` | `minimum`, `maximum`, `enum` |
| `date`, `boolean` | `enum` |
| `string_list` | **required** `maxItems` (1–64) and `maxLength` (1–500); optional `minLength`, `enum` |
| `row_list` | `maxItems` (1–50) and `columns`: a list of 1–12 flat scalar columns |

For the exact `columns` shape, inspect an existing `row_list` field with `get_business_object_draft`. Don't guess it.

`add_business_object_field` flags (all default `false`): `required`, `indexable` (for filtering and lookup), `model_visible` (lets Tib and AI tools read the field once it's published). `default_value` must match the type and constraints, or be `null`.

### `update_business_object_field` and `patch` (FieldPatchIn)

- `patch` must contain **at least one** property (`minProperties: 1`). Unknown keys are rejected.
- Allowed keys: `label`, `field_type`, `constraints`, `default_value`, `required`, `indexable`, `model_visible`.
- `default_value: null` **clears** the existing default. It is the only key where `null` means something. Every other key takes its typed value and nothing else.
- On **published stored** objects, setting `required: true` without a default, or changing a published field's type or constraints, needs Console verification. Tell the user.

`deprecate_business_object_field`: `object_key`, `field_key`, `expected_schema_version`.

## Relationships (live, immediate)

Needs **Manage Business Data relationships** turned on in Admin → External AI (MCP). The setting starts off.

- `list_business_object_relationships`: optional `object_key` matches either endpoint. `include_core: true` adds built-in mapped relationships (`provenance='core'`).
- `create_business_object_relationship`: both objects must be **published**. `source_field` and `target_field` must be compatible, scalar-joinable fields (max 64). For core targets, use a business key such as `code`. `label` is optional (1–120, auto-generated if omitted).
- `cardinality` is one of `many_to_one` (default), `one_to_one`, `one_to_many`. Pick it from the source's point of view. Many site visits pointing to one item is `many_to_one`.
- `delete_business_object_relationship`: `relationship_id` (UUID) from `list_business_object_relationships`. Only `provenance='tenant'` relationships can be deleted. **Destructive. Get explicit user confirmation first.**

Example create:
```json
{"source_object_key": "custom.site_visit", "source_field": "item_code",
 "target_object_key": "core.item", "target_field": "code",
 "cardinality": "many_to_one", "label": "Site visit item"}
```
