---
description: Research multiple contacts from profile links
agent: research
---
Use:
- @agents/intake/profile.md
- @agents/research-agent/contact-output-schema.md

Input: $ARGUMENTS

Input format:
- Required: two or more profile URLs
- Supported separators: comma, space, or newline
- Example: `https://www.linkedin.com/in/example-one/ https://github.com/example-two https://example.dev`

Ingest each provided profile link (LinkedIn, personal site, GitHub, or similar). Extract the strongest available contact facts for each person and return a qualification decision per contact.

Strict role filter:
- Include only individual contributor engineering contacts at Senior level and below.
- Exclude contacts with titles containing: Staff, Principal, Lead, Manager, Director, Head, Architect, TPM, Product Manager.

Qualification decision rules (per contact):
- `Qualified`: evidence supports IC engineering, Senior or below.
- `Disqualified`: evidence supports excluded or out-of-scope titles.
- `Needs Verification`: title or level is missing/unclear, or evidence is insufficient.

Output requirements:
- Return results in the same order as input URLs.
- Include source links and confidence labels for key claims.
- Keep facts separate from assumptions.
- Provide paste-ready updates for `02_contacts/people-pipeline.csv`.
- Use dedupe rules: match by `linkedin_url` first, then `github_url`, then `full_name` + `company`.
