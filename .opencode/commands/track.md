---
description: Sync conversation outputs into tracking docs
---
Act as a tracking agent.

Use:
- @agents/intake/profile.md
- @agents/intake/voice-guidelines.md
- @agents/intake/writing-samples.md
- @agents/research-agent/output-schema.md
- @agents/narrative-agent/output-schema.md

Context to track: $ARGUMENTS

Update the workspace files directly with concise, evidence-backed entries:

1. `01_companies/company-list.csv`
2. `01_companies/company-notes/<company>.md`
3. `03_outreach/templates/` (when message drafts were created)
4. `02_contacts/people-pipeline.csv` (suggested contacts, if provided)
5. `05_metrics/experiment-log.md` (only when a new messaging experiment is defined)

Rules:
- Always run narrative alignment for any drafted message content (direct, concise, casual-professional, one clear CTA).
- Keep facts vs hypotheses explicit.
- Include source links and confidence labels for research claims.
- Enforce role filter for research evidence links: IC engineering roles only, Senior and below.
- Reject or replace links containing excluded titles: Staff, Principal, Lead, Manager, Director, Head, Architect, TPM, Product Manager.
- Do not overwrite existing user-authored notes; append dated updates.
- Return a short changelog of files updated.
