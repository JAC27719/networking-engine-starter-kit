# Research Runbook

## Goal

Produce action-ready company intelligence for CA networking and opportunity targeting, with explicit company-fit conclusions every run.

## Run steps

1. Read baseline context:
   - `agents/intake/profile.md`
   - `01_companies/company-list.csv`
2. Choose run type:
   - company deep dive
   - domain opportunity scan
   - target-list news update
   - contact profile enrichment
3. Execute command from `agents/research-agent/commands.md`.
4. Enforce output format from `agents/research-agent/output-schema.md` (company/news runs) or `agents/research-agent/contact-output-schema.md` (contact runs).
5. Confirm every output includes a company-fit section:
   - fit verdict (`strong fit`, `partial fit`, `weak fit`)
   - top role/team matches
   - key risks and gaps to close
6. Paste updates into:
   - `01_companies/company-list.csv`
   - `01_companies/company-notes/<company>.md`
7. Add suggested contacts into `02_contacts/people-pipeline.csv`.

## Contact enrichment flow

1. Use `/research-contact <profile-url> [screenshot-path-or-url ...]` for each lead profile link.
2. Extract strongest available person facts with source links and confidence labels.
3. If screenshots are provided, treat them as supplemental evidence and explicitly call out OCR/visibility uncertainty.
4. Apply strict role filter (IC engineering only, Senior and below):
   - `Qualified`: in-scope and supported by evidence.
   - `Disqualified`: excluded or out-of-scope title.
   - `Needs Verification`: title/level unclear or missing.
5. Return paste-ready update for `02_contacts/people-pipeline.csv`.
6. Dedupe by `linkedin_url`; fallback match by `full_name` + `company`.
7. For `Needs Verification`, include explicit next source/action to resolve missing fields.

## Quality checklist

- Evidence links included
- Confidence labels set
- Facts and hypotheses separated
- Company-fit verdict included
- Role/team matches and gap risks included
- At least 2 outreach angles provided
- Clear recommendation (pursue now / monitor / deprioritize)
- Contact runs include decision (`Qualified`, `Disqualified`, or `Needs Verification`)
