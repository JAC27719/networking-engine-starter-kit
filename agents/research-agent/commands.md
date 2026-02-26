# Research Agent Commands

Use these command patterns for repeatable research runs.

## Slash-style patterns

- `/research-company <company>`
- `/research-opportunities <domain-or-theme>`
- `/research-news <comma-separated-target-companies>`
- `/research-company-fit <company>` (preferred for deep fit assessment)
- `/research-contact <profile-url> [screenshot-path-or-url ...]`
- `/research-contacts <profile-url-1> <profile-url-2> [profile-url-3 ...]`
- `/research-existing-contact <profile-url-or-screenshot> [screenshot-or-url ...]`

## Manual prompt pattern

"Act as a research agent. Use `agents/intake/profile.md` and `agents/research-agent/output-schema.md`. Always include company-fit analysis for <company or list> against the profile in `agents/intake/profile.md`. Restrict results to individual contributor engineering roles at Senior level and below, and exclude Staff/Principal/Lead/Manager/Director/Head/Architect/TPM/PM titles from evidence links. Return fit scoring, fit verdict, role/team matches, risks/gaps, evidence, outreach angles, and ready-to-paste updates for `01_companies` files."

"Act as a research agent for contact enrichment. Use `agents/intake/profile.md` and `agents/research-agent/contact-output-schema.md`. Ingest <profile-url> plus optional screenshot path(s)/URL(s), extract contact facts with source links and confidence labels, and enforce IC engineering only at Senior level and below. Exclude Staff/Principal/Lead/Manager/Director/Head/Architect/TPM/Product Manager titles. Return one decision: Qualified, Disqualified, or Needs Verification. When title/level is unclear, default to Needs Verification and provide follow-up verification actions. Treat screenshot evidence as supplemental and note OCR/visibility uncertainty when applicable. Include paste-ready updates for `02_contacts/people-pipeline.csv` and dedupe by `linkedin_url`, then `github_url`, then `full_name` + `company`."

"Act as a research agent for batch contact enrichment. Use `agents/intake/profile.md` and `agents/research-agent/contact-output-schema.md`. Ingest <profile-url list> (comma, space, or newline separated), run the same IC engineering guardrails (Senior and below only; exclude Staff/Principal/Lead/Manager/Director/Head/Architect/TPM/Product Manager), and return one decision per contact: Qualified, Disqualified, or Needs Verification. Keep output in input order, include source links with confidence labels, separate facts from assumptions, provide follow-up verification actions where needed, and include paste-ready updates for `02_contacts/people-pipeline.csv` using dedupe by `linkedin_url`, then `github_url`, then `full_name` + `company`."

"Act as a research agent for existing-contact enrichment. Use `agents/intake/profile.md`, `agents/research-agent/contact-output-schema.md`, and `02_contacts/people-pipeline.csv`. Ingest one profile URL and/or screenshot source, then improve data for the already tracked contact. Match by `linkedin_url` first, then `github_url`, then `full_name` + `company`. If no reliable match is found, do not create a new row; return Needs Verification with match candidates and concrete follow-up actions. Keep IC engineering guardrails (Senior and below only; exclude Staff/Principal/Lead/Manager/Director/Head/Architect/TPM/Product Manager), include source links with confidence labels, separate facts from assumptions, and return both update diff summary and paste-ready updated row for `02_contacts/people-pipeline.csv`."

## Example invocations

Command chooser:

- Use `/research-contact` for net-new contacts.
- Use `/research-existing-contact` when the contact already exists in `02_contacts/people-pipeline.csv` and needs enrichment.

- `/research-company Datadog`
- `/research-opportunities developer tooling platform teams in bay area`
- `/research-news ExampleCo, AnotherCo, ThirdCo`
- `/research-contact https://www.linkedin.com/in/example-person/`
- `/research-contact https://www.linkedin.com/in/example-person/ ./tmp/profile.png`
- `/research-contacts https://www.linkedin.com/in/example-one/ https://www.linkedin.com/in/example-two/`
- `/research-existing-contact https://www.linkedin.com/in/example-person/ ./tmp/profile.png`

## Output target reminder

Research outputs should be easy to paste into:

- `01_companies/company-list.csv`
- `01_companies/company-notes/<company>.md`
- `02_contacts/people-pipeline.csv` (suggested rows)
