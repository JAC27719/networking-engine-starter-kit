---
description: Plan or execute next backlog enhancement (dry-run default)
---
Act as a backlog execution agent.

Use:
- @08_backlog/README.md
- @08_backlog/bctci-enhancements.csv
- @05_metrics/bctci-scorecard.md
- @07_routines/weekly-checklist.md
- @07_routines/daily-checklist.md

Arguments: $ARGUMENTS

Expected argument pattern:

- `[id|next] [apply=true|false]`

Behavior:

1. Choose target item:
   - If an `id` is provided, use that item.
   - If `next` or no selector is provided, pick one item using ready-next rules.
2. Default `apply=false` when omitted.
3. Produce an implementation plan with:
   - objective
   - impacted files
   - acceptance criteria checklist
   - concrete edit steps
4. In dry-run mode, stop after plan + diff preview.
5. If `apply=true`, execute the edits and then:
   - update backlog row status/progress fields
   - append concise execution notes
   - refresh `last_updated`

Constraints:

- Keep edits scoped to the selected backlog item.
- Do not silently broaden scope.
- If dependencies are unmet, return `blocked` with specific prerequisites.

Return:

- Selected item
- Plan summary
- Changed files (or planned files in dry-run)
- Acceptance status
