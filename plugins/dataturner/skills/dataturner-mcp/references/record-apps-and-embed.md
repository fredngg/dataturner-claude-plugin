# Record Apps and Embedded Tib reference

## Record Apps

Scopes: `apps:read` (`list_record_apps`, `get_record_app`) and `apps:author` (`get_record_app_draft`, `validate_record_app`, `save_record_app_draft`). Draft tools need the **Author** access level and tenant-wide `schema.edit`.

`object_key` on every Record App tool is the **published custom object key without the `custom.` prefix** (for example `site_visit`).

### Authoring loop

1. `get_record_app_draft` `{object_key}`: read the current draft and its `draft_version`. Use `0` for the first draft.
2. `describe_object` `{object_key: "custom.<key>"}`: get the real field keys. Never invent field keys.
3. Build or edit the `spec`. Start from the existing draft or `get_record_app` when there is one.
4. `validate_record_app` `{object_key, spec}`: fix every entry in `problems` and validate again until it's clean.
5. `save_record_app_draft` `{object_key, spec, draft_version}`, after user confirmation.
6. On `stale_version`, go back to step 1, re-apply the change to the fresh draft, validate, and save with the new `draft_version`.

### PageSpec v1

The serialized `spec` must be **≤ 32 KiB**.

| Key | Content |
|---|---|
| `spec_version` | `1` |
| `object_key` | Same bare key as the tool argument |
| `list_page` | `columns` (field keys). Optional: `sort`, `filters` (field keys), `allow_create` (boolean) |
| `record_page` | `blocks` (list). Optional: `tabs` |

Every block has a unique `id` and a `kind`. The 10 allowed block kinds are:

`header`, `field_form`, `rows_table`, `grouped_columns`, `matrix_grid`, `related_records`, `runs`, `files`, `changes`, `checks_summary`.

Documented block properties:
- `header`: `title_field`, `status_field`
- `field_form`: `title`, `fields` (list of field keys)

Properties for the other eight kinds aren't published. Copy them from an existing spec (`get_record_app` or `get_record_app_draft`) and let `validate_record_app` confirm them. Don't guess.

Minimal valid example:
```json
{
  "spec_version": 1,
  "object_key": "site_visit",
  "list_page": {"columns": ["title", "status"], "filters": ["status"], "allow_create": true},
  "record_page": {"blocks": [
    {"id": "header", "kind": "header", "title_field": "title", "status_field": "status"},
    {"id": "details", "kind": "field_form", "title": "Details", "fields": ["title", "status"]}
  ]}
}
```

## Embedded Tib

Scopes: `embed:read` (`list_embed_installations`, `check_embed_theme`, `get_embed_integration_guide`) and `embed:author` (`update_embed_theme`). Both are off by default and must be enabled per workspace. `embed:author` also needs the **Author (drafts & opt-in live)** level or higher. All four tools need live tenant-wide `iam.manage`. Credentials, subject mappings, installation management, and brand header changes happen only in the Console (**Admin → Embedded Tib**).

### IDs and versions

- `list_embed_installations` returns each installation's UUID (`id`) and current `version`.
- Pass that UUID as **`installation_id`** to `get_embed_integration_guide` and `update_embed_theme`.
- Pass that `version` as `version` (integer ≥ 1) to `update_embed_theme`.

### Theme tokens

`theme` is a flat map of token → string (a plain color value, or a font name for `--font-sans`). The only allowed tokens are these 12:

- Colors: `--color-ground`, `--color-surface`, `--color-shell`, `--color-ink`, `--color-muted`, `--color-faint`, `--color-hairline`, `--color-accent`, `--color-accent-strong`, `--color-accent-soft`, `--color-on-accent`
- Font: `--font-sans`

Contrast pairs that the readiness check tests: `--color-ink` and `--color-muted` against `--color-ground` and `--color-surface`, plus the accent pairs.

### Loop

1. `list_embed_installations`: get the `id` and `version`.
2. `check_embed_theme` `{theme}`: the readiness check tests WCAG contrast of ink and muted text on ground and surface, and of the accent pairs. Adjust colors until it passes.
3. `update_embed_theme` `{installation_id, theme, version}`, after user confirmation.
4. On `stale_version`, re-run `list_embed_installations`, take the new `version`, and save again.

Example:
```json
{"installation_id": "<id from list_embed_installations>", "version": 1,
 "theme": {"--color-ground": "#fff", "--color-surface": "#fafafa", "--color-ink": "#111",
           "--color-muted": "#555", "--color-accent": "#005abc"}}
```
