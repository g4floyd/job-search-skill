# `tailor-resume` — Rewrite resume bullets for a specific role

Tailor resume bullets to a specific job posting. Run `/job analyze` first if you haven't already decided on positioning — this subcommand assumes the strategy is set and goes straight into writing.

## Workflow

### 1. Load context documents

Before doing anything else, load the user's job search materials:

- **Background + positioning** — ask the user for their context doc (Google Drive link, Notion page, or paste), or check if it's already in the conversation
- **Resume** — ask the user to share their resume if not already in context (Google Drive link or paste)
- **Any recommendation letters or proof points** — if available, use for supporting claims

Do not proceed without at least a resume and some sense of the user's background.

### 2. Get the strategy brief and job posting

Check if an application strategy summary from `/job analyze` is already in context. If yes, use it — skip re-extracting requirements and positioning from scratch.

If not, ask for a job URL or pasted job description. If a URL is provided, call `mcp__claude_ai_Indeed__get_job_details` to fetch the full description. Extract:

- **Hard requirements** (must-have skills, tools, years of experience)
- **Keywords** that should appear in the resume for ATS matching
- **What they're really hiring for** (the one-sentence core of the role)
- **Positioning angle** — which version of the user's background leads

If there's no strategy brief, ask: "Do you want to think through the positioning first with `/job analyze`, or should I proceed with my own read of the role?"

### 3. Rewrite resume bullets

For each relevant experience bullet:

1. Identify which hard/soft requirements it speaks to
2. Rewrite to front-load the impact, match the job's language, and include relevant keywords
3. Flag any bullets that don't add value for this role (suggest removing or collapsing)

Present rewrites as a diff-style list:
```
BEFORE: Managed cross-functional projects to deliver product features
AFTER:  Led 4-engineer cross-functional pod to ship 3 product features on time, using Agile ceremonies (the job asks for "Agile delivery experience")
```

After presenting rewrites, ask if the user wants any bullets adjusted before finalizing.
