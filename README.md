# /job — Job Search Skill for Claude Code

A Claude Code skill that turns your job search into a structured workflow. One skill, ten subcommands covering everything from role discovery to interview prep.

## Requirements

- Claude Code with the following MCP servers connected:
  - **Indeed** — job search and company data
  - **Google Drive** — read/write your context doc and resume
  - **Notion** — application tracker
  - **Google Calendar** (optional) — interview scheduling

## Installation

Copy this skill into your Claude Code skills directory and ensure it's referenced in your configuration.

## Subcommands

| Command | What it does |
|---------|-------------|
| `/job setup` | Onboard into the suite — collect your role targets, documents, and current process |
| `/job discover` | Search Indeed for roles matching your criteria, score them, log to Notion |
| `/job analyze` | Think through fit and positioning for a specific posting before writing anything |
| `/job tailor-resume` | Rewrite resume bullets for a specific role |
| `/job write-cover-letter` | Draft a targeted cover letter |
| `/job tailor` | Bullets + cover letter in one pass |
| `/job research` | Company deep-dive cheat sheet |
| `/job interview` | Build a tailored prep kit for one interview |
| `/job linkedin` | Profile critique or LinkedIn post drafts |
| `/job track` | Manage your Notion application pipeline |
| `/job update-context` | Save session insights back to your context doc |

## Recommended flow for a new application

1. `/job discover` — find the role
2. `/job analyze` — think through fit and strategy before writing anything
3. `/job research` — company deep-dive (can run in parallel with analyze)
4. `/job tailor-resume` — rewrite bullets using the strategy from analyze
5. `/job write-cover-letter` — draft the cover letter using the same strategy
6. `/job track` — log or update status in Notion
7. `/job update-context` — save new insights back to your context doc

## Context doc

Most subcommands work best when you have a job search context document — a living doc with your target roles, positioning, key stories, and preferences. Run `/job setup` to create one, or share an existing Google Drive/Notion link when prompted.

## Bare invocation

Running `/job` without a subcommand will ask what you're trying to do and route you to the right command.
