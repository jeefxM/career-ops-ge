AI-powered job search pipeline for the Georgian job market.

## Routing

Parse `$ARGUMENTS` to determine the mode. If empty, show the command reference.

| If the user says... | Mode |
|---------------------|------|
| (empty) | Show command reference below |
| `scan` | Run portal scan |
| `pipeline` | Process pending URLs from `data/pipeline.md` |
| `tracker` | Show application tracker from `data/applications.md` |
| `evaluate <URL>` or pastes a URL | Full A-F evaluation of that job |
| `pdf <company>` | Generate tailored CV PDF for a specific company/role |
| `top` | Show top picks (score >= 3.0) from tracker |
| `stats` | Show pipeline stats (total, closed, evaluated, applied) |
| `add <URL>` | Add a URL to pipeline.md as pending |
| `apply <number>` | Fill application form for report number |
| `outreach <company>` | Generate LinkedIn outreach message |
| `deep <company>` | Deep company research |
| `cv` | Show/edit current CV from `cv.md` |
| `profile` | Show/edit profile from `config/profile.yml` |

## Command Reference (show when no arguments)

```
/job-search                    Show this reference
/job-search scan               Scan 25+ Georgian company portals for new jobs
/job-search pipeline           Process all pending URLs (evaluate + PDF + track)
/job-search tracker            View application tracker
/job-search evaluate <URL>     Full A-F evaluation of a job listing
/job-search pdf <company>      Generate ATS-optimized CV tailored to a role
/job-search top                Show top picks (score >= 3.0)
/job-search stats              Pipeline statistics
/job-search add <URL>          Add job URL to pipeline
/job-search apply <#>          Fill application form for evaluated job
/job-search outreach <company> Generate LinkedIn outreach message
/job-search deep <company>     Deep company research
/job-search cv                 View/edit CV
/job-search profile            View/edit targeting profile
```

## Key Files

| File | Purpose |
|------|---------|
| `cv.md` | Candidate CV (source of truth) |
| `config/profile.yml` | Profile, target roles, comp, location |
| `data/applications.md` | Application tracker |
| `data/pipeline.md` | Pending URLs inbox |
| `data/scan-history.tsv` | Scanner dedup history |
| `portals.yml` | Portal scanner config |
| `reports/` | Evaluation reports |
| `output/` | Generated PDFs |
| `modes/_shared.md` | Archetypes and shared context |

## Evaluation Mode (URL provided)

When evaluating a job:

1. Read `cv.md` and `config/profile.yml`
2. Fetch the JD from the URL (use WebFetch, or Georgian portal APIs for jobs.ge/hr.ge/myjobs.ge — see modes/scan.md Nivel 0)
3. If the listing is closed/404, mark as CLOSED and move on
4. Detect archetype from profile.yml target roles
5. Score 1-5 based on: stack match, remote policy, seniority fit, comp range, visa/geo
6. Write report to `reports/{###}-{company-slug}-{YYYY-MM-DD}.md`
7. If score >= 3.0, generate tailored PDF via `node generate-pdf.mjs`
8. Add entry to tracker

## Scan Mode

1. Read `portals.yml` for companies and search queries
2. Use WebFetch or Georgian portal APIs to extract job listings from each careers_url
3. Filter by title_filter keywords (positive must match, negative must not)
4. Dedup against scan-history.tsv and applications.md
5. Add new matches to pipeline.md
6. Report summary: found / filtered / new

## Rules

- NEVER invent experience or metrics -- only use what's in cv.md
- NEVER submit applications without user review
- NEVER hardcode metrics -- read from cv.md at evaluation time
- If score < 3.0, recommend SKIP with reason
- All reports must include **URL:** in header
- Generate content in the language of the JD (Georgian or English, auto-detect)
- Use WebFetch to verify if offers are still active (for Georgian portals use their APIs directly)
- After batch evaluations, run `node merge-tracker.mjs`
