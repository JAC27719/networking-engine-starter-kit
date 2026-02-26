# Networking Engine Starter Kit

This repository is a reusable, no-code operating system for running a networking pipeline.

Core loop:

1. Prioritize target companies.
2. Source qualified contacts.
3. Send personalized outreach.
4. Run better conversations.
5. Track outcomes and improve weekly.

Use it in weekly sprints.

## Folder map

- `00_strategy/`: goals, targeting, and geo focus
- `01_companies/`: company list and per-company notes
- `02_contacts/`: people pipeline and persona guidance
- `03_outreach/`: templates and send logging
- `04_meetings/`: prep, question bank, and call notes
- `05_metrics/`: dashboard, scorecard, and experiment log
- `06_assets/`: intro pitch, story bank, and links
- `07_routines/`: daily and weekly checklists
- `08_backlog/`: workflow enhancement backlog
- `09_weekly_review/`: weekly recap template and files
- `agents/`: reusable agent specs, schemas, and runbooks
- `.opencode/`: project-native agents and slash commands

## Quick start

1. Read `GETTING_STARTED.md`.
2. Fill in `agents/intake/profile.md`, `agents/intake/voice-guidelines.md`, and `06_assets/resume-links.md`.
3. Start each week in `07_routines/weekly-checklist.md`.
4. Run commands and track outputs into the CSV/markdown system files.

## Native commands

Project-native command files live in `.opencode/commands/`.

- Research: `/research-company`, `/research-company-fit`, `/research-opportunities`, `/research-news`, `/research-contact`, `/research-contacts`, `/research-existing-contact`
- Narrative: `/narrative-draft-outreach`, `/narrative-prep-call`, `/narrative-refine-voice`, `/narrative-build-story`
- Tracking: `/track`
- Weekly review: `/weekly-review <week_end_date>`
- Backlog: `/backlog-view`, `/backlog-update`, `/backlog-act`
- Scorecard: `/bctci-scorecard`

Example commands:

- `/research-contact https://www.linkedin.com/in/example-person/ ./tmp/profile.png`
- `/research-contacts https://www.linkedin.com/in/example-one/ https://www.linkedin.com/in/example-two/`
- `/research-existing-contact https://www.linkedin.com/in/example-person/ ./tmp/profile.png`

Use `/research-contact` for net-new contacts.
Use `/research-existing-contact` for contacts already in `02_contacts/people-pipeline.csv`.
