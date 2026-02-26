---
description: Draft outreach in configured voice
agent: narrative
---
Use:
- @agents/intake/profile.md
- @agents/intake/voice-guidelines.md
- @agents/narrative-agent/output-schema.md

Context: $ARGUMENTS

Draft a concise outreach message in the configured tone from `agents/intake/voice-guidelines.md`.
Use the strongest known contact facts first (role, team/domain, location, recent work) and identify at least one explicit commonality to strengthen relevance.
Classify stage as one of: `initial_connection_request`, `unaccepted_connection_followup`, or `post_connect_or_active_thread_followup`.
Enforce stage policy:
- For `initial_connection_request` and `unaccepted_connection_followup`: do not ask for referrals, job guidance, career advice, or role-targeting help.
- For `post_connect_or_active_thread_followup`: soft mention of job guidance/career advice is allowed if context exists.
Keep the message conversation-first (talk and learn) with one clear, low-friction CTA.
Use subtle humor only if low-risk.
Return ready-to-paste drafts that map to `03_outreach/templates/`.
