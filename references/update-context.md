# `update-context` — Save session insights to context doc

Review this conversation and keep the job search context document current.

## When to use

Run this at the end of a session that involved any of:
- Analyzing a job posting (`/job analyze`)
- Researching a company (`/job research`)
- Prepping for an interview (`/job interview`)
- Tailoring an application (`/job tailor`)
- A general conversation about job search strategy, preferences, or positioning

## Workflow

### 1. Read the current context document

Fetch `mcp__claude_ai_Google_Drive__read_file_content` on ID `1XqHyizJqXic1Ud8gnclzJL2FGNQ-qi5W1RxaHkfL6TY` (gary_meyer_job_search_summary.md). Read it fully before extracting anything from the conversation.

### 2. Mine the conversation for updates

Scan the current conversation for anything that should update the context doc. Look for:

**New preferences or dealbreakers**
- Any role types, company sizes, industries, or working styles Gary expressed interest in or ruled out
- Salary or compensation updates
- Location or remote preferences that shifted

**Positioning decisions**
- How Gary chose to frame his background for a specific type of role
- Which version of his experience led (design systems, ops, research, leadership)
- Any framing that landed well or felt off

**New proof points or stories**
- Specific achievements, numbers, or anecdotes that came up and aren't in the doc
- Feedback from interviews or applications that revealed how Gary is being perceived

**Refined understanding of target roles**
- What Gary now knows about what a role type actually involves day-to-day
- Company-specific intelligence worth keeping (culture signals, org structure, red flags)

**Things that turned out not to fit**
- Roles or companies Gary decided to pass on, and why — useful for future filtering

**Updated priorities or energy**
- Any shift in what Gary is optimizing for (money, autonomy, industry, team size, etc.)

### 3. Draft proposed amendments

Present a structured summary of what you found before making any changes:

```
## Proposed updates to job search context doc

### Add / update
- [Section]: [what to add or change, and why you're flagging it]
- [Section]: ...

### Remove or archive
- [Section]: [what's now stale or superseded]

### No change needed
- [anything you reviewed and decided was already accurate]
```

Ask Gary to confirm, adjust, or reject each item before writing anything.

### 4. Apply confirmed changes

For each confirmed update, use the appropriate Drive write tool to update the document.

Make surgical edits — preserve the doc's structure and existing content. Add new entries; don't overwrite sections wholesale unless Gary explicitly asks.

After writing, confirm: "Updated [N] sections in your job search context doc."

### 5. Note what wasn't captured

If the conversation surfaced something interesting but ambiguous — a half-formed preference, a tension Gary didn't resolve — flag it:

> "One thing I wasn't sure whether to add: [observation]. Worth keeping in mind?"

Don't write ambiguous things into the doc without Gary's explicit call.
