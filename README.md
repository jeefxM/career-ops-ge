# career-ops-ge

AI-powered job search pipeline for the **Georgian job market**, built on [Claude Code](https://claude.ai/claude-code).

Fork of [career-ops](https://github.com/santifer/career-ops) — redesigned for Georgian job seekers of any profession.

## What it does

- **Scans** 25+ Georgian company career pages + job portals (jobs.ge, hr.ge, myjobs.ge)
- **Evaluates** job offers with a structured A-F scoring system
- **Generates** ATS-optimized, tailored CVs as PDFs (Georgian + English)
- **Tracks** your entire application pipeline in one place
- **Prepares** you for interviews with STAR+R stories
- **Drafts** application answers and LinkedIn outreach messages

## Quick Start

### Prerequisites

- [Claude Code](https://claude.ai/claude-code) installed and authenticated
- Node.js 18+
- A Playwright-compatible browser (Chromium) for portal scanning and PDF generation

### Setup

```bash
git clone https://github.com/jeefxM/career-ops-ge.git
cd career-ops-ge
npm install
npx playwright install chromium
```

Then open Claude Code in this directory (`claude` in terminal). The system will detect it's a fresh install and guide you through onboarding:

1. **CV** — Paste your CV, LinkedIn URL, or describe your experience
2. **Profile** — Your name, target roles, salary range, preferences
3. **Portals** — Pre-configured with 25+ Georgian companies, customizable

### Usage

```
/job-search                    Show command reference
/job-search scan               Scan company portals for new jobs
/job-search pipeline           Process all pending URLs
/job-search tracker            View application tracker
/job-search evaluate <URL>     Full A-F evaluation of a job listing
/job-search pdf <company>      Generate tailored CV PDF
/job-search top                Show top picks (score >= 3.0)
/job-search stats              Pipeline statistics
/job-search add <URL>          Add job URL to pipeline
/job-search apply <#>          Fill application form for evaluated job
/job-search outreach <company> Generate outreach message
/job-search deep <company>     Deep company research
/job-search cv                 View/edit CV
/job-search profile            View/edit targeting profile
```

Or just paste a job URL — the system will automatically evaluate it, generate a report, create a tailored PDF, and track it.

## Georgian Market Coverage

### Job Portals
- jobs.ge, hr.ge, myjobs.ge
- LinkedIn (Georgia filter)
- Company career pages (direct Playwright scanning)

### Tracked Companies (25+)
TBC Bank, Bank of Georgia, Sweeft Digital, Flat Rock Technology, Redberry, Omedia, Crystal, Liberty Bank, Silknet, Magticom, EPAM Georgia, Wrike Georgia, Crocobet, Adjarabet, Tegeta Digital, Pulsar AI, Optio AI, DataArt Georgia, and more.

### Supported Roles
Software Engineer, Frontend/Backend Developer, Full-Stack, Mobile, DevOps, QA, Data Analyst, Product/Project Manager, UI/UX Designer, IT/SysAdmin, AI/ML Engineer — and any custom role you define.

## Language Support

- **Georgian** — Full support for Georgian-language job listings, CV generation, and application content
- **English** — Full support for English listings and international remote roles
- **Auto-detect** — The system detects the JD language and generates content accordingly

## Customization

Everything is customizable:

| What | Where |
|------|-------|
| Your target roles | `config/profile.yml` |
| Company list | `portals.yml` |
| Salary expectations | `config/profile.yml` |
| CV template design | `templates/cv-template.html` |
| Scoring weights | `modes/_shared.md` |
| Role archetypes | `modes/_shared.md` |

## How It Works

career-ops-ge runs entirely inside [Claude Code](https://claude.ai/claude-code). When you open Claude Code in this directory, it loads the CLAUDE.md instructions and the `/job-search` slash command automatically.

**Under the hood:**
- **Playwright** — scans company career pages, verifies if job listings are still active, and renders HTML CVs to PDF
- **Claude Code tools** — reads/writes local files (reports, tracker, pipeline), manages the data pipeline
- **No external APIs or accounts needed** — everything runs locally on your machine

**Optional but recommended:**
- A [Playwright MCP server](https://github.com/anthropics/anthropic-quickstarts/tree/main/mcp-playwright) connected to Claude Code for browser-based scanning. Without it, scanning still works but uses basic web fetching instead of full browser rendering.

## Ethical Use

This system is designed for **quality over quantity**:
- Never submits applications without your review
- Discourages low-fit applications (score < 3.0)
- Respects recruiters' time

## License

MIT

## Credits

Based on [career-ops](https://github.com/santifer/career-ops) by [santifer](https://santifer.io). Adapted for the Georgian market.
