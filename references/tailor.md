# `tailor` — Resume bullets + cover letter

Tailor resume bullets + draft a cover letter for one specific job posting.

Run `/job analyze` first if you haven't already thought through fit and positioning — this subcommand assumes the strategy is already decided and goes straight into writing.

## Workflow

### 1. Load context documents

Fetch these from Google Drive before doing anything else:

- **Background + positioning** — `mcp__claude_ai_Google_Drive__read_file_content` on ID `1XqHyizJqXic1Ud8gnclzJL2FGNQ-qi5W1RxaHkfL6TY` (gary_meyer_job_search_summary.md)
- **Resume** — `mcp__claude_ai_Google_Drive__download_file_content` on ID `15jxym2C7kGlrym4wnNN8m3MxKsCuG6G8` (Senior PD Resume)
- **Recommendation letter** — `mcp__claude_ai_Google_Drive__read_file_content` on ID `15P4_TF2NMemaNvU8Tuk04ys2j_5QLf_Qb0ueZt6tzr0` (for proof points)

Do not ask the user to paste their resume. Use the Drive version.

### 2. Get the strategy brief and job posting

Check if an application strategy summary from `/job analyze` is already in context. If yes, use it — skip re-extracting requirements and positioning from scratch.

If not, ask for a job URL or pasted job description. If a URL is provided, call `mcp__claude_ai_Indeed__get_job_details` to fetch the full description. Extract:

- **Hard requirements** (must-have skills, tools, years of experience)
- **Keywords** that should appear in the resume for ATS matching
- **What they're really hiring for** (the one-sentence core of the role)
- **Positioning angle** — which version of Gary's background leads

If there's no strategy brief, ask: "Do you want to think through the positioning first with `/job analyze`, or should I proceed with my own read of the role?"

### 3. Rewrite resume bullets

For each relevant experience bullet in the user's resume:

1. Identify which hard/soft requirements it speaks to
2. Rewrite to front-load the impact, match the job's language, and include relevant keywords
3. Flag any bullets that don't add value for this role (suggest removing or collapsing)

Present rewrites as a diff-style list:
```
BEFORE: Managed cross-functional projects to deliver product features
AFTER:  Led 4-engineer cross-functional pod to ship 3 product features on time, using Agile ceremonies (the job asks for "Agile delivery experience")
```

### 4. Draft the cover letter

Structure:
1. **Hook** (1 sentence) — why this company and role specifically
2. **Fit** (2-3 sentences) — match your strongest experience to their top 2 requirements
3. **Differentiator** (1-2 sentences) — something from your background that's unusual and relevant
4. **Close** — express enthusiasm, invite a call

Keep it under 250 words. Use the company's own language where possible.

### 5. Update Notion tracker (optional)

If the job is already in the tracker, offer to update status to "Applied" after materials are finalized.
Use `mcp__claude_ai_Notion__notion-search` to find the row, then `mcp__claude_ai_Notion__notion-update-page` to update it.
