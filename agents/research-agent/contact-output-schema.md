# Research Contact Output Schema

Use this exact structure in responses.

## 1) Contact intake

- Input URL:
- Input screenshot(s):
- Source type: linkedin / personal-site / github / other
- Research timestamp:

## 2) Extracted contact profile

- Full name:
- Company:
- Current title:
- Level:
- Team/domain:
- Region:
- Primary profile URL:
- Other relevant links:

## 3) Qualification decision

- Decision: Qualified / Disqualified / Needs Verification
- Reason in one sentence:
- Role filter applied: IC engineering only, Senior and below

## 4) Evidence and confidence

- Claim:
- Evidence/source:
- Evidence type: first-party link / screenshot / third-party link
- Confidence: high / medium / low

## 5) Outreach relevance

- Why this contact may be useful:
- Suggested outreach anchor:
- Risks/unknowns to resolve first:

## 6) Verification follow-ups (required when decision is Needs Verification)

- Missing fields to verify:
- Recommended next source:
- Proposed verification action:

## 7) Paste-ready updates

### CSV row for `02_contacts/people-pipeline.csv`

`date_added,full_name,company,title,level,team_or_domain,region,linkedin_url,github_url,stage,last_touch_date,next_action_date,message_template,response_status,meeting_date,referral_generated,notes`

### Update behavior

- Match existing row by `linkedin_url` first.
- If no `linkedin_url` match, match by `github_url`.
- If no URL match, match by `full_name` + `company`.
- If match exists, return an update diff summary instead of a duplicate row.
