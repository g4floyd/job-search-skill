# `setup` — Initialize job search context

Onboard the user into the job search suite by collecting the core inputs the other subcommands rely on.

## When to use

Run when the user is starting fresh with the `/job` skill, hasn't set up a context doc yet, or wants to reset and re-scope their search.

## Workflow

### 1. Open with intent

Say:

> "Let's set up your job search context. I'll ask you a few questions so the other tools know what you're looking for and where you're at. We can go one at a time — just answer however feels natural."

### 2. Ask the three core questions

Ask these in order, one at a time. Wait for the user's answer before moving to the next.

---

**Question 1 — Role type**

> "What type of role are you pursuing? Describe it however makes sense — job title, the kind of work you'd be doing, the level of seniority, or the type of team you want to be part of. If you're open to a few different directions, list them."

Listen for: titles, function (IC vs lead vs manager), domain, industry preferences, and anything the user explicitly rules out.

---

**Question 2 — Documents in hand**

> "What job search documents have you already created? For example: a resume, portfolio, cover letter template, LinkedIn profile, a context or positioning doc. Share links, paste content, or just tell me what exists and where it lives."

Listen for: resume (and format/version), portfolio URL, cover letter drafts, LinkedIn URL, any context or strategy doc (like a Google Drive file), Notion tracker, or other reference material.

Note any Google Drive file IDs or Notion page URLs the user shares — these may be readable via MCP tools.

---

**Question 3 — Current process**

> "Walk me through how you're currently finding and pursuing opportunities. What steps are you taking right now — where are you looking, how are you deciding what to apply to, what does your application process look like, and where do you feel like things are breaking down or slowing you down?"

Listen for: job boards used, networking habits, application volume, how the user is deciding fit, what's working, and where they feel friction or uncertainty.

---

### 3. Synthesize what you heard

After all three answers, write a structured summary:

```
## Job search setup summary

### Role target
[What the user is pursuing — titles, seniority, domain, any exclusions]

### Documents in hand
[List each document, its format/location, and any notes on its current state]

### Current process
[How the user is finding and applying to roles, what's working, what's not]

### Gaps and next steps
[What's missing, what to build next, which /job subcommands to use first]
```

Show the summary and ask: "Does this look right, or is there anything to correct?"

### 4. Recommend a starting point

Based on what the user shared, suggest the most useful next step:

- If they have no context doc → recommend running `/job update-context` to create one, or offer to draft it now from the setup answers
- If they have documents but haven't been analyzing roles strategically → suggest `/job analyze` with their next posting
- If they have no tracker → suggest `/job track` to set up a pipeline view
- If their process is unclear or scattered → walk through the recommended flow from SKILL.md

Close with:

> "You can run any of these whenever you're ready — just use `/job <subcommand>`. Or paste a job posting and I'll route you from there."

### 5. Save to context doc (optional)

If the user wants to persist what was shared here, offer to run `/job update-context` to write the setup summary into their context document.
