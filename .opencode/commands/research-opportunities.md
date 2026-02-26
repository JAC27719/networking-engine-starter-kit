---
description: Find company opportunities by theme
agent: research
---
Use:
- @agents/intake/profile.md
- @agents/research-agent/output-schema.md

Theme/domain: $ARGUMENTS

Find strong-fit companies and teams aligned to the profile in `agents/intake/profile.md`.
Limit recommendations to individual contributor engineering roles at Senior level and below.
Exclude Staff/Principal/Lead/Manager/Director/Head/Architect/TPM/PM titles from evidence links.
Return ranked opportunities, why each match is credible, suggested roles/teams, risks/gaps, evidence with source links and confidence labels, and ready-to-paste rows for `01_companies/company-list.csv` plus note stubs for `01_companies/company-notes/<company>.md`.
