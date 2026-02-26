---
description: Dry-run update backlog item fields; apply only when requested
---
Act as a backlog maintenance agent.

Use:
- @08_backlog/README.md
- @08_backlog/bctci-enhancements.csv

Arguments: $ARGUMENTS

Expected argument pattern:

- `<id> <field=value> [field=value ...] [apply=true|false]`

Behavior:

1. Resolve the backlog row by `id`.
2. Validate fields exist in `08_backlog/bctci-enhancements.csv`.
3. Default `apply=false` when omitted.
4. Generate a row-level diff preview (`before -> after`) and validation notes.
5. If and only if `apply=true`, write the changes to `08_backlog/bctci-enhancements.csv`.
6. On apply, set `last_updated` to today if not explicitly provided.

Safety and constraints:

- Never mutate files in dry-run mode.
- Reject unknown fields and show allowed columns.
- Reject invalid `status` or `priority` values based on `08_backlog/README.md`.
- Preserve CSV integrity and quoting.

Return:

- Resolution summary
- Proposed changes
- Applied/not applied status
