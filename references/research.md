# `research` — Company deep-dive

Produce a company cheat sheet in under 5 minutes.

## Workflow

### 1. Load context

Fetch `mcp__claude_ai_Google_Drive__read_file_content` on ID `1XqHyizJqXic1Ud8gnclzJL2FGNQ-qi5W1RxaHkfL6TY` (gary_meyer_job_search_summary.md). Use Gary's domain experience and specializations to make the "Smart questions to ask" section and red flag analysis more specific to his background.

### 2. Identify the company

Ask for company name (and optionally the role they're interviewing for — context improves the "questions to ask" section).

### 3. Pull structured data

Call `mcp__claude_ai_Indeed__get_company_data` with the company name. Extract:
- Industry, size, headquarters, founding year
- Glassdoor rating + review themes (if available)
- Salary ranges for common roles

Use WebSearch to supplement with:
- Recent news (funding, layoffs, product launches, leadership changes)
- LinkedIn About page summary if available
- Any notable controversies or awards

### 4. Output the cheat sheet

```
# [Company Name] — Research Brief

## At a glance
- Industry: | Size: | HQ: | Founded:
- Glassdoor: X/5 (N reviews) — top themes: [culture, WLB, etc.]

## What they do
[2-3 sentence plain-English description of the business]

## Recent news
- [bullet] [date]: [event]
- [bullet] [date]: [event]

## Culture signals
[What Glassdoor reviews and news suggest about the actual work environment]

## Financials & trajectory
[Funded / public / bootstrapped. Growth or contraction signals.]

## Red flags to watch for
[Anything from reviews, news, or job posting language worth probing in the interview]

## Smart questions to ask them
1. [Specific to their recent news or challenges]
2. [About team structure / how this role fits]
3. [About what success looks like in 90 days]
```

### 5. Update Notion tracker (optional)

If this company is in the tracker, offer to add research notes to the row's Notes field.
