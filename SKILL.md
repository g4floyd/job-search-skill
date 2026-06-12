---
name: job
description: Personal job search suite — search for roles, analyze fit, tailor resume bullets, write cover letters, research companies, prep for interviews, manage LinkedIn presence, track applications, and update your context doc. Use when user mentions job hunting, applying for jobs, interview prep, LinkedIn, or job tracking. Subcommands: setup, discover, analyze, tailor-resume, write-cover-letter, research, interview, linkedin, track, update-context.
triggers:
  - /job
  - /job setup
  - /job discover
  - /job analyze
  - /job tailor-resume
  - /job write-cover-letter
  - /job research
  - /job interview
  - /job linkedin
  - /job track
  - /job update-context
---

# /job

Personal job search suite. One skill, ten subcommands.

## Subcommand routing

When the user invokes any subcommand, load the corresponding reference file and follow its instructions:

| User invocation | Load |
|----------------|------|
| `/job setup` | references/setup.md |
| `/job discover` | references/discover.md |
| `/job analyze` | references/analyze.md |
| `/job tailor-resume` | references/tailor-resume.md |
| `/job write-cover-letter` | references/write-cover-letter.md |
| `/job research` | references/research.md |
| `/job interview` | references/interview.md |
| `/job linkedin` | references/linkedin.md |
| `/job track` | references/track.md |
| `/job update-context` | references/update-context.md |

Each reference file is a complete instruction set for the subcommand. Read it, then execute its workflow.

## Entry point (no subcommand given)

If the user invokes bare `/job` or hasn't named a subcommand, ask:

> "What are you trying to do — set up your job search context, find new roles, work on an existing application, prep for an interview, or something with LinkedIn?"

Route to the matching subcommand above.

## Auto-routing for freeform requests

When the user runs `/job <freeform request>` without a specific subcommand, pattern-match and pick the right reference file:

| Request language | Routes to |
|-----------------|-----------|
| "set up my job search", "get started", "initialize", "I'm new here" | setup.md |
| "find jobs", "search for roles" | discover.md |
| "is this a good fit", "analyze this posting", "what do you think of this role" | analyze.md |
| "tailor my resume", "rewrite my bullets" | tailor-resume.md |
| "write a cover letter", "draft a cover letter" | write-cover-letter.md |
| "research this company", "what do I know about X" | research.md |
| "prep for my interview", "interview questions" | interview.md |
| "analyze my LinkedIn", "write a LinkedIn post" | linkedin.md |
| "log this job", "update my tracker", "show my pipeline" | track.md |
| "update my context doc", "save what we discussed" | update-context.md |

## Recommended flow for a new application

1. `discover` — find the role
2. `analyze` — think through fit and strategy before writing anything
3. `research` — company deep-dive (can run in parallel with analyze)
4. `tailor-resume` — rewrite bullets using the strategy brief from analyze
5. `write-cover-letter` — draft a cover letter using the same strategy brief
6. `track` — log or update status in Notion
7. `update-context` — save new insights, preferences, or proof points back to the context doc
