# Research Agent Output Schema

Use this exact structure in responses.

## 1) Executive fit view

- Company:
- Fit score (0-100):
- Fit verdict: strong fit / partial fit / weak fit
- Recommendation: pursue now / monitor / deprioritize
- Why in one sentence:

## 2) Scoring breakdown

- Tooling/systems relevance (0-40):
- Team ownership scope (0-20):
- Backend/platform overlap (0-15):
- Hiring signals (0-15):
- CA geo fit (0-10):

## 3) Opportunity signals

- Role filter applied: IC engineering only, Senior and below

- Signal:
- Evidence/source:
- Confidence:
- Implication for outreach:

## 4) Team/domain hypotheses

- Likely relevant teams:
- Why each team may fit:
- Top role/team matches (ranked):
- Key risks or skill gaps to close:
- Best engineer personas to contact first (IC, Senior and below):

## 5) News brief

- Item:
- Date:
- Source:
- Why it matters for role fit:

## 6) Outreach angles

- Angle 1:
- Angle 2:
- Angle 3:

## 7) Paste-ready updates

### CSV row for `01_companies/company-list.csv`

`company_name,region,city_or_area,domain_fit,hiring_signal,priority_tier,status,notes,last_updated`

### Note template for `01_companies/company-notes/<company>.md`

- Snapshot
- Why this company
- Target teams/domains
- Outreach angles
- Open questions
