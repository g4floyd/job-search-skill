# `write-cover-letter` — Draft a cover letter for a specific role

Write a targeted cover letter for one job posting. Run `/job analyze` first if you haven't already decided on positioning — this subcommand assumes the strategy is set and goes straight into writing.

## Workflow

### 1. Load context documents

Before doing anything else, load the user's job search materials:

- **Background + positioning** — ask the user for their context doc (Google Drive link, Notion page, or paste), or check if it's already in the conversation
- **Any recommendation letters or proof points** — if available, use for voice and supporting claims

### 2. Get the strategy brief and job posting

Check if an application strategy summary from `/job analyze` is already in context. If yes, use it — skip re-extracting requirements and positioning from scratch.

If not, ask for a job URL or pasted job description. If a URL is provided, call `mcp__claude_ai_Indeed__get_job_details` to fetch the full description. Extract:

- **Top 2 requirements** the letter needs to address directly
- **Company language and tone** — what words do they use to describe themselves and the role
- **One unusual or specific thing** about this company worth referencing in the hook
- **Positioning angle** — which version of the user's background leads

If there's no strategy brief, ask: "Do you want to think through the positioning first with `/job analyze`, or should I proceed with my own read of the role?"

### 3. Draft the cover letter

Structure:
1. **Hook** (1 sentence) — why this company and role specifically; reference something concrete about them, not a generic opener
2. **Fit** (2-3 sentences) — match the user's strongest experience to their top 2 requirements; use their language
3. **Differentiator** (1-2 sentences) — something from the user's background that's unusual and relevant to this specific role
4. **Close** — express enthusiasm, invite a call

Rules:
- Keep it under 250 words
- No em dashes
- No colons
- Use the company's own language where possible
- Do not start with "I"
- Avoid generic openers ("I am excited to apply...")

### 4. Offer a revision pass

After presenting the draft, ask: "Anything to punch up, adjust in tone, or swap out for a different proof point?"

### 5. Update Notion tracker (optional)

If the job is already in the tracker, offer to update status to "Applied" after the letter is finalized.
Use `mcp__claude_ai_Notion__notion-search` to find the row, then `mcp__claude_ai_Notion__notion-update-page` to update it.
