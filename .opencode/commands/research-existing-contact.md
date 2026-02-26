---
description: Enrich an existing contact from link or screenshot
agent: research
---
Use:
- @agents/intake/profile.md
- @agents/research-agent/contact-output-schema.md
- @02_contacts/people-pipeline.csv

Input: $ARGUMENTS

Input format:
- Required: one profile URL and/or one or more profile screenshots (local path or URL)
- Example (URL only): `https://www.linkedin.com/in/example-person/`
- Example (URL + screenshot): `https://www.linkedin.com/in/example-person/ ./tmp/profile.png`
- Example (screenshot only): `./tmp/profile.png`

Goal:
- Improve and verify data for an existing contact already tracked in `02_contacts/people-pipeline.csv`.

Matching and update rules:
- First match by `linkedin_url` when available.
- If no `linkedin_url` match, match by `github_url` when available.
- If no URL match, match by `full_name` + `company` inferred from evidence.
- If still unmatched, do not create a new contact entry. Return `Needs Verification` with likely match candidates and precise follow-up actions.

Strict role filter:
- Include only individual contributor engineering contacts at Senior level and below.
- Exclude contacts with titles containing: Staff, Principal, Lead, Manager, Director, Head, Architect, TPM, Product Manager.

Qualification decision rules:
- `Qualified`: evidence supports IC engineering, Senior or below.
- `Disqualified`: evidence supports excluded or out-of-scope titles.
- `Needs Verification`: title or level is missing/unclear, evidence is insufficient, or existing-row match is uncertain.

Output requirements:
- Include source links and confidence labels for key claims.
- Keep facts separate from assumptions.
- Return an update diff summary against the matched existing row.
- Provide paste-ready updated CSV row content for `02_contacts/people-pipeline.csv`.
