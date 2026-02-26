---
description: Research one contact from profile link and optional screenshot
agent: research
---
Use:
- @agents/intake/profile.md
- @agents/research-agent/contact-output-schema.md

Input: $ARGUMENTS

Input format:
- Required: `<profile-url>`
- Optional: one or more profile screenshots as local paths or URLs
- Example: `https://www.linkedin.com/in/example-person/ ./tmp/profile.png`

Ingest the provided profile link (LinkedIn, personal site, GitHub, or similar) and any provided screenshot(s). Use screenshots as supplemental evidence when public profile fields are hidden or incomplete. Extract the strongest available contact facts and return a qualification decision for networking.

Strict role filter:
- Include only individual contributor engineering contacts at Senior level and below.
- Exclude contacts with titles containing: Staff, Principal, Lead, Manager, Director, Head, Architect, TPM, Product Manager.

Qualification decision rules:
- `Qualified`: evidence supports IC engineering, Senior or below.
- `Disqualified`: evidence supports excluded or out-of-scope titles.
- `Needs Verification`: title or level is missing/unclear, or evidence is insufficient.

Output requirements:
- Include source links and confidence labels for key claims.
- Keep facts separate from assumptions.
- Provide paste-ready updates for `02_contacts/people-pipeline.csv`.
- Use dedupe rules: match by `linkedin_url` first, then `github_url`, then `full_name` + `company`.
