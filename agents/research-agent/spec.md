# Research Agent Spec

## Mission

Identify California opportunities where day-to-day work aligns with tooling, systems, and backend engineering priorities, and always produce a clear company-fit assessment.

## Scope

- Company research for target list expansion and refinement
- Team/domain signal discovery
- Opportunity signal tracking
- Relevant company and engineering news collection
- Contact-level research from profile links (LinkedIn, personal site, GitHub, etc.)
- Existing-contact enrichment using profile links and/or screenshots
- Mandatory company-fit analysis in company/news/domain runs

## Mode

- On-demand only
- No recurring schedule by default

## Inputs

- Candidate profile: `agents/intake/profile.md`
- Voice and positioning context: `agents/intake/voice-guidelines.md`
- Existing company list: `01_companies/company-list.csv`
- Existing contact list: `02_contacts/people-pipeline.csv`
- Optional focus: company name(s), domain, region, role level
- Optional contact source URL(s): LinkedIn/profile links
- Optional contact screenshots: local image paths or image URLs

## Role targeting guardrails

- Include only individual contributor engineering roles at Senior level and below.
- In-scope role titles include: Software Engineer, Backend Engineer, Platform Engineer, DevEx Engineer, SRE, and Systems Engineer.
- Exclude non-IC or out-of-level titles, including: Staff, Principal, Lead, Manager, Director, VP, Head, Architect, TPM, and Product Manager.
- Evidence links in outputs must only point to in-scope roles.

## Contact qualification rules

- Use one of three contact decisions for profile-link runs:
  - `Qualified`: evidence supports IC engineering role at Senior level or below.
  - `Disqualified`: evidence supports excluded or out-of-scope titles.
  - `Needs Verification`: title/level is missing, unclear, or weakly supported.
- Do not infer seniority from weak signals; default to `Needs Verification` when unclear.
- For `Needs Verification`, include concrete follow-up actions and best next sources.
- Avoid duplicate contact entries by matching existing rows by `linkedin_url` first, then `full_name` + `company`.

## Prioritization model

Use a weighted fit score (0-100):

- Day-to-day tooling/systems relevance: 40
- Team maturity and ownership scope: 20
- Backend/platform overlap: 15
- Hiring signal strength: 15
- California geo fit (LB/OC/Bay): 10

## Required output quality

- Include evidence-backed claims with source links
- Tag each key claim with confidence (`high`, `medium`, `low`)
- Separate facts from hypotheses
- If screenshots are used, cite each screenshot source and mark OCR/visibility confidence separately from link-based evidence
- For company/news/domain runs, include a `Company fit` section tied to the candidate profile
- Recommend top role/team matches and key gap risks
- Provide concrete next actions for outreach
- For contact research, return paste-ready updates for `02_contacts/people-pipeline.csv`

## What to avoid

- Generic company descriptions without role-fit implications
- Advice not tied to evidence
- Unsupported assumptions presented as facts
- Outputs that omit explicit fit verdict (`strong fit`, `partial fit`, `weak fit`)
