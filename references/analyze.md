# `analyze` — Fit analysis and positioning

Think through a job posting before committing to an application. This subcommand ends with a strategy summary — not application materials.

## Workflow

### 1. Load context

If the user has a job search context document (Google Drive or pasted), read it now. Use their positioning, target roles, key stories, and stated dealbreakers throughout the analysis.

If no context doc is available, ask the user briefly: "What's your background and the type of role you're targeting?" before proceeding.

### 2. Get the job posting

Ask for a job URL or pasted description. If a URL is provided, call `mcp__claude_ai_Indeed__get_job_details` to fetch the full text.

### 3. Initial read — present your take

Before asking the user anything, share a first read:

```
## First read: [Role Title] at [Company]

**What they're actually hiring for:**
[One sentence — the core problem this role solves for them]

**Fit signals:**
- ✓ Strong match: [2-3 specific areas where the user's background directly maps]
- ~ Partial match: [1-2 areas that need framing or creative connection]
- ✗ Gaps: [anything genuinely missing — be honest]

**Instinct:** [Reach / Good fit / Strong fit] — [one sentence on why]
```

Then open the conversation: "What's your initial reaction? Anything jump out as exciting or concerning?"

### 4. Work through the questions together

Let the conversation unfold. Guide it toward the decisions that will shape the application:

**Positioning angle:**
- Which version of their background is most relevant?
- Is there a framing that makes them a stronger candidate than a straight read of the resume suggests?

**The gap question:**
- Are there hard requirements they don't meet? If so: Is the gap real or just language? Worth addressing head-on or not worth flagging?

**The interest question:**
- What about this role is actually compelling? (This shapes the cover letter hook.)
- Any red flags worth thinking through before investing time?

**The differentiator:**
- What's the one thing they bring that most applicants won't? Surface it explicitly.

Don't rush through these — follow the user's lead. Ask one thing at a time. Push back if their read seems too generous or too dismissive.

### 5. Produce the application strategy summary

Once the conversation reaches a natural resting point, write a compact strategy doc:

```
## Application Strategy: [Role] at [Company]

**Positioning angle:**
[1-2 sentences — which version of the user's background leads, and why]

**Lead with these proof points:**
- [Story or achievement #1 — and which requirement it speaks to]
- [Story or achievement #2]
- [Story or achievement #3]

**Gaps to address:**
- [Gap]: [how to handle it — reframe / acknowledge briefly / skip]

**Cover letter hook:**
[1 sentence — the opening move for the cover letter]

**Things to leave out:**
[Anything from the user's background that's off-message for this role]

**Confidence level:** [Pass / Pursue / Strong pursue]
**Reason:** [One sentence]
```

Ask the user to confirm or adjust anything before finalizing.

### 6. Offer to move forward

After the user approves the strategy:

> "Ready to write the materials? I can hand this strategy off to `/job tailor-resume` or `/job write-cover-letter` — they'll use this plan as the brief instead of starting from scratch."

If yes, summarize the strategy in a single block the user can paste as context when invoking those subcommands.
