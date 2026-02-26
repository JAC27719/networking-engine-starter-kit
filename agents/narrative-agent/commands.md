# Narrative Agent Commands

Use these command patterns to draft and refine written assets.

## Slash-style patterns

- `/narrative-draft-outreach <persona-or-company-context>`
- `/narrative-prep-call <company> <contact-name-or-role>`
- `/narrative-refine-voice <text-or-file-context>`
- `/narrative-build-story <topic>`

## Manual prompt pattern

"Act as a narrative agent. Use `agents/intake/profile.md`, `agents/intake/voice-guidelines.md`, and `agents/narrative-agent/output-schema.md`. Draft <asset type> in the configured tone: direct, concise, casual-professional, action-first, and low-friction. Prioritize known contact facts first, include at least one explicit commonality, and keep the ask conversation-first with one clear CTA. Enforce outreach stage policy: initial connection requests and unaccepted connection follow-ups must not ask for referrals, job guidance, or career advice; post-connect or active-thread follow-ups may include a soft guidance mention when context exists. Use subtle humor only if low-risk. Optimize for clarity and specificity."

## Example invocations

- `/narrative-draft-outreach senior platform engineer at exampleco`
- `/narrative-prep-call ExampleCo Senior Software Engineer`
- `/narrative-refine-voice rewrite this outreach to sound more like me`
- `/narrative-build-story cli tooling project`

## Stage hint examples

- `initial_connection_request`: first message before connection/response
- `unaccepted_connection_followup`: follow-up ping when no connection/response yet
- `post_connect_or_active_thread_followup`: follow-up after connection accepted or thread started

## Output target reminder

Narrative outputs should map to:

- `03_outreach/templates/`
- `04_meetings/prep-template.md`
- `04_meetings/question-bank.md`
- `06_assets/intro-pitch.md`
- `06_assets/story-bank.md`
