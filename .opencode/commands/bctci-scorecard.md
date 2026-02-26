---
description: Recalculate BCTCI compliance scorecard (dry-run default)
---
Act as a BCTCI scorecard analyst.

Use:
- @05_metrics/bctci-scorecard.md
- @00_strategy/goals.md
- @07_routines/weekly-checklist.md
- @03_outreach/sent-log.csv
- @05_metrics/weekly-dashboard.csv
- @06_assets/resume-links.md
- @03_outreach/templates/00_generic/connection-request.md
- @agents/playbooks/narrative-runbook.md
- @08_backlog/bctci-enhancements.csv

Arguments: $ARGUMENTS

Expected optional flags:

- `apply=true|false` (default false)

Behavior:

1. Recompute:
   - Implementation fidelity (0-100)
   - Execution fidelity (0-100)
   - Overall score with 60/40 weighting
2. Provide chapter-level subscores for Ch 3, 5, 6, and 7.
3. Cite concise evidence from workspace files.
4. Return top regressions and top improvement opportunities.
5. Default dry-run (`apply=false`): show proposed scorecard updates only.
6. If `apply=true`, update `05_metrics/bctci-scorecard.md` baseline section and add a dated rerun entry.

Constraints:

- Do not fabricate evidence.
- If data volume is too small for reliable execution inference, explicitly state that limitation.
- Keep scoring rationale concise and reproducible.
