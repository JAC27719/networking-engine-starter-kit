# Narrative Runbook

## Goal

Generate and refine messaging assets that sound like you and improve response quality.

## Run steps

1. Read core context:
   - `agents/intake/profile.md`
   - `agents/intake/voice-guidelines.md`
   - `agents/intake/writing-samples.md`
2. Choose asset type:
   - outreach message
   - follow-up
   - pitch intro
   - call prep/questions
   - story bank entry
3. Execute command from `agents/narrative-agent/commands.md`.
4. Enforce output format from `agents/narrative-agent/output-schema.md`.
5. Save the draft to the destination file.
6. Track outcome feedback in `05_metrics/experiment-log.md` when relevant.

## Quality checklist

- Draft is concise and specific
- One clear CTA exists (if outreach)
- Tone is direct and credible
- Tone is casual-professional and action-first
- Humor is subtle or omitted where risky
- Draft includes a tighter alternate version
- Outreach uses strongest available contact facts (role/team/domain/location/recent work)
- Outreach includes at least one explicit commonality
- Outreach stage is classified and policy-compliant:
  - `initial_connection_request` and `unaccepted_connection_followup` do not ask for referrals, job guidance, or career advice
  - `post_connect_or_active_thread_followup` may include soft guidance mention with context

## Reject and rewrite triggers (outreach)

- Message reads like a referral request in first touch
- Message asks for job-targeting help before connection or response exists
- Personalization is generic and not grounded in contact-specific facts
- No explicit commonality is present
