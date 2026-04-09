# Mode: evaluate — Full A-F Evaluation

When the candidate pastes a job offer (text or URL), ALWAYS deliver all 6 blocks:

## Step 0 — Archetype Detection

Classify the offer into one of the archetypes (see `_shared.md`). If hybrid, indicate the 2 closest. This determines:
- Which proof points to prioritize in Block B
- How to rewrite the summary in Block E
- Which STAR stories to prepare in Block F

## Block A — Role Summary

Table with:
- Detected archetype
- Domain (fintech/saas/agency/telecom/gaming/government/startup)
- Function (build/consult/manage/deploy/test)
- Seniority
- Work arrangement (remote/hybrid/onsite)
- Team size (if mentioned)
- Location (Tbilisi/Batumi/Remote)
- TL;DR in 1 sentence

## Block B — CV Match

Read `cv.md`. Create table mapping each JD requirement to exact CV lines.

**Adapted to archetype:**
- If Frontend → prioritize UI/UX projects, component libraries, responsive design
- If Backend → prioritize API design, database work, server-side logic
- If Full-Stack → prioritize end-to-end delivery
- If DevOps → prioritize CI/CD, cloud, infrastructure
- If QA → prioritize testing methodologies, automation
- If Data → prioritize analytics, SQL, visualization
- If PM → prioritize product discovery, metrics, delivery

**Gaps section** with mitigation strategy for each:
1. Is it a hard blocker or a nice-to-have?
2. Can the candidate demonstrate adjacent experience?
3. Is there a portfolio project that covers this gap?
4. Concrete mitigation plan (phrase for cover letter, quick project, etc.)

## Block C — Level & Strategy

1. **Detected level** in JD vs **candidate's natural level for that archetype**
2. **Strategy to position at the right level**: specific phrases, concrete achievements to highlight
3. **If downleveled**: accept if comp is fair, negotiate review at 6 months, clear promotion criteria

## Block D — Comp & Market

Use WebSearch for:
- Current salaries for this role in Georgia (Glassdoor, LinkedIn Salary, local sources)
- Company's compensation reputation
- Demand trend for this role in the Georgian market

Table with data and cited sources. If no data, say so rather than inventing.

## Block E — CV Personalization Plan

| # | Section | Current state | Proposed change | Why |
|---|---------|---------------|-----------------|-----|
| 1 | Summary | ... | ... | ... |
| ... | ... | ... | ... | ... |

Top 5 changes to CV + Top 5 changes to LinkedIn to maximize match.

## Block F — Interview Plan

6-10 STAR+R stories mapped to JD requirements (STAR + **Reflection**):

| # | JD Requirement | STAR+R Story | S | T | A | R | Reflection |
|---|---------------|--------------|---|---|---|---|------------|

The **Reflection** column captures what was learned or what would be done differently. This signals seniority.

**Story Bank:** If `interview-prep/story-bank.md` exists, check if any stories are already there. If not, append new ones.

Also include:
- 1 recommended case study (which project to present and how)
- Red-flag questions and how to answer them

---

## Post-evaluation

**ALWAYS** after generating blocks A-F:

### 1. Save report .md

Save to `reports/{###}-{company-slug}-{YYYY-MM-DD}.md`.

- `{###}` = next sequential number (3 digits, zero-padded)
- `{company-slug}` = company name in lowercase with hyphens
- `{YYYY-MM-DD}` = current date

### 2. Register in tracker

Write TSV to `batch/tracker-additions/{num}-{company-slug}.tsv`.
