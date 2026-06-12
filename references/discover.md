# `discover` — Search for roles

Search Indeed → score matches → log to Notion.

## Workflow

### 1. Load context

Fetch `mcp__claude_ai_Google_Drive__read_file_content` on ID `1XqHyizJqXic1Ud8gnclzJL2FGNQ-qi5W1RxaHkfL6TY` (gary_meyer_job_search_summary.md). Use the "Role & Positioning" and search criteria sections to pre-fill defaults so you ask fewer questions.

### 2. Gather search criteria

Ask for anything not already stated (defaults from context doc apply):

- **Role title(s)** — e.g. "Senior Product Manager", "Data Engineer"
- **Location** — city/state, or "remote"
- **Salary floor** — minimum acceptable
- **Must-haves** — tech stack, industry, company size, etc.
- **Dealbreakers** — anything to exclude

### 3. Search Indeed

Use `mcp__claude_ai_Indeed__search_jobs` with the gathered criteria. Fetch up to 10 results.

For each result that looks promising (title/company match), call `mcp__claude_ai_Indeed__get_job_details` to get the full description.

### 4. Score and present results

For each job, output a card:

```
## [Role Title] — [Company]
Location: [city/remote] | Salary: [range or "not listed"]
Posted: [date]

**Fit score: X/5**
- ✓ Matches: [bullet the strong fits]
- ~ Gaps: [bullet any mismatches against must-haves]

[Job URL]
```

Sort by fit score descending. Present top 5.

### 5. Log to Notion (optional)

After presenting results, ask: "Want to log any of these to your tracker?"

For each selected job, use `mcp__claude_ai_Notion__notion-create-pages` to add a row:
- **Name**: Role Title — Company
- **Company**, **Role**, **URL**: from job details
- **Status**: Exploring
- **Source**: Indeed
- **Date Applied**: (leave blank until applied)

If no Notion database exists yet, suggest running `/job track setup`.
