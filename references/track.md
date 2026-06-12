# `track` — Notion job tracker

Manage the Notion job application tracker.

## Notion database

Use `mcp__claude_ai_Notion__notion-search` to find the user's "Job Applications" database if not already known. If no database ID is on hand, run `setup` first.

Schema: **Name** (title) | **Company** | **Role** | **Status** (Exploring → Applied → Phone Screen → Interview → Offer → Rejected/Withdrawn) | **URL** | **Date Applied** | **Source** | **Notes**

## Commands

Detect intent from context, or ask if unclear.

### `setup` — Create the database

Run when no tracker exists yet.

1. Use `mcp__claude_ai_Notion__notion-create-database` to create "Job Applications" in the user's default workspace.
2. Add these properties:
   - **Name** (title) — "Role @ Company"
   - **Company** (rich_text)
   - **Role** (rich_text)
   - **Status** (select) — options: Exploring, Applied, Phone Screen, Interview, Offer, Rejected, Withdrawn
   - **URL** (url)
   - **Date Applied** (date)
   - **Source** (select) — options: Indeed, LinkedIn, Referral, Company Site, Other
   - **Notes** (rich_text)
3. Tell the user: "Your tracker is set up. I'll use this database for all future job tracking. Save the database ID if you need to reference it: [ID]"

### `add` — Log a new job

Collect: company, role, URL, source, and optional notes.

Call `mcp__claude_ai_Notion__notion-create-pages` with Status = Exploring.

Confirm: "Logged [Role] at [Company] as Exploring."

### `update` — Change status or add notes

Ask which job and what to update. Use `mcp__claude_ai_Notion__notion-search` to find the row, then `mcp__claude_ai_Notion__notion-update-page` to apply the change.

Valid status transitions (suggest the next logical one):
- Exploring → Applied → Phone Screen → Interview → Offer
- Any status → Rejected or Withdrawn

### `view` — Show the pipeline

Use `mcp__claude_ai_Notion__notion-search` to fetch all rows. Group by Status and display:

```
## Job Pipeline

Exploring (N): [company/role list]
Applied (N):   [company/role list]
Interview (N): [company/role list]
Offer (N):     [company/role list]
---
Rejected/Withdrawn (N): [collapsed]
```

Highlight any application that has been in "Applied" for 14+ days with no update — may be worth following up.
