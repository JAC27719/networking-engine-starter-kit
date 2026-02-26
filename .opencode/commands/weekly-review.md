---
description: Generate weekly review file for week-ending Sunday
---
Act as a weekly review generator.

Use:
- @agents/intake/profile.md
- @agents/intake/voice-guidelines.md
- @09_weekly_review/_template.md
- @05_metrics/weekly-dashboard.csv
- @03_outreach/sent-log.csv
- @02_contacts/people-pipeline.csv
- @07_routines/weekly-checklist.md

Arguments: $ARGUMENTS

Tasks:

1. Parse `$ARGUMENTS` as `week_end_date` in `YYYY-MM-DD` format.
   - If missing, default to the most recent Sunday (local date).
   - If provided date is not Sunday, still use it but add a one-line note under the title: `Note: provided date is not Sunday.`
2. Create or update `09_weekly_review/week-ending-<week_end_date>.md` using the structure in `09_weekly_review/_template.md`.
3. Populate all required sections with concise, evidence-backed content:
   - `Went Well Last Week:`
   - `Went Poorly Last Week:`
   - `Goals From Last Week:`
   - `Quantifiable Goal Next Week:`
4. Build evidence from workspace data only:
   - Use latest metrics row(s) from `05_metrics/weekly-dashboard.csv`.
   - Use outreach and pipeline signals from `03_outreach/sent-log.csv` and `02_contacts/people-pipeline.csv`.
   - Use weekly activity targets from `07_routines/weekly-checklist.md` as the baseline plan.
5. Keep facts and interpretations explicit:
   - Prefix proven statements with `Fact:`.
   - Prefix inferred statements with `Hypothesis:`.
6. For `Goals From Last Week`, include at least 3 goals with `Result` and `Evidence`.
7. For `Quantifiable Goal Next Week`, include one primary numeric goal with:
   - `Target metric`
   - `Baseline`
   - `Deadline (Sunday)`
   - `How it will be measured`
8. Do not edit historical weekly review files for other dates.

Output rules:

- Update the weekly review file directly.
- Keep wording direct and concise.
- Return a short changelog with the file path updated.
