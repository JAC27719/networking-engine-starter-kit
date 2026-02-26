# Outreach Templates

Use these folders to keep templates easy to find as the library grows.

- `00_generic/`: Reusable baseline templates by stage.
- `contacts/`: Contact-specific drafts and finalized variants.
- `campaigns/`: Multi-company or batch outreach packs.

Tracking rule for contact files:

- When a message is sent, append a `## Send log` section in that contact file.
- Include: date sent, channel, subject used (if email-capable), final sent body (verbatim when available), narrative alignment check, and response status.
- Keep facts vs hypotheses explicit and include source + confidence for any reconstructed or inferred sent copy.

Messaging guardrails:

- Default to no contact work-location mention in initial outreach (city/office); only include if location is the explicit personalization anchor.
- Keep one clear CTA (15-20 minute conversation) and avoid referral/job-guidance asks in first-touch stages.

Naming guidance:

- Contact files: `<first-last>-<stage>.md` (example: `nan-z-initial-connection-request.md`).
- Generic files: `<stage>-<variant>.md` where helpful.
- Keep stage classification inside each file (`initial_connection_request`, `unaccepted_connection_followup`, or `post_connect_or_active_thread_followup`).

Starter-kit note:

- This repository ships without contact-specific or campaign-specific drafts.
- Add your own files in `contacts/` and `campaigns/` as you run outreach.
