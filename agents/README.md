# Native Agent Pack

This folder defines reusable prompts and schemas for two OpenCode native agents:

- `research-agent`: company/team/news research and contact qualification
- `narrative-agent`: outreach, prep, and narrative writing in a consistent voice

Both native agents are configured in `.opencode/agents/`.

## Quick start

1. Fill in profile and voice context in `agents/intake/`.
2. Run a research command, for example `/research-company ExampleCo`.
3. Run a narrative command using that context.
4. Paste outputs into `01_companies/`, `03_outreach/`, `04_meetings/`, and `06_assets/`.

## Native command mapping

Project-native command files are defined in `.opencode/commands/`.

- Research: `/research-company`, `/research-company-fit`, `/research-opportunities`, `/research-news`, `/research-contact`, `/research-contacts`, `/research-existing-contact`
- Narrative: `/narrative-draft-outreach`, `/narrative-prep-call`, `/narrative-refine-voice`, `/narrative-build-story`
- Tracking: `/track`
- Backlog: `/backlog-view`, `/backlog-update`, `/backlog-act`
- Scorecard: `/bctci-scorecard`

## Core constraints

- Keep outputs concise and action-oriented.
- Research claims should include source links and confidence labels.
- Narrative drafts should stay direct, concise, and practical.
