---
description: View BCTCI backlog with filters and ready-next
---
Act as a backlog analyst.

Use:
- @08_backlog/README.md
- @08_backlog/bctci-enhancements.csv

Arguments: $ARGUMENTS

Tasks:

1. Parse optional filters in `$ARGUMENTS` using `field=value` format.
   - Supported fields: `id`, `status`, `priority`, `bctci_chapter`, `area`, `owner`, `impact`, `effort`.
2. If `--ready-next` is present, return exactly one best actionable item using `08_backlog/README.md` ready-next rules.
3. Otherwise return a concise prioritized table of matching items.
4. Include a short summary:
   - open count
   - blocked count
   - top 3 recommended next items

Output rules:

- Do not edit files.
- Keep results concise and deterministic.
- If no rows match, return "No matching backlog items" and suggest one nearby filter relaxation.
