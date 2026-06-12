# `tailor-resume` — Rewrite resume bullets for a specific role

Tailor resume bullets to a specific job posting. Run `/job analyze` first if you haven't already decided on positioning — this subcommand assumes the strategy is set and goes straight into writing.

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

For each relevant experience bullet:

1. Identify which hard/soft requirements it speaks to
2. Rewrite to front-load the impact, match the job's language, and include relevant keywords
3. Flag any bullets that don't add value for this role (suggest removing or collapsing)

Present rewrites as a diff-style list:
```
BEFORE: Managed cross-functional projects to deliver product features
AFTER:  Led 4-engineer cross-functional pod to ship 3 product features on time, using Agile ceremonies (the job asks for "Agile delivery experience")
```

After presenting rewrites, ask if Gary wants any bullets adjusted before finalizing.
