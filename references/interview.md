# `interview` — Interview prep kit

Build a tailored prep kit for one interview.

## Workflow

### 1. Load context documents

Fetch the user's job search materials before building the prep kit:

- **Background + key stories** — ask the user for their context doc (Google Drive link, Notion page, or paste), or check if it's already in the conversation. Look for pre-built STAR narratives and use them directly when building the answer guide.
- **Any recommendation letters** — if available, mine for specific praise and proof points that can be cited verbally.

### 2. Gather context

Ask for anything not already provided:

- **Company name** and **role title**
- **Interview type**: behavioral, technical, case, or mixed
- **Round**: recruiter screen, hiring manager, panel, final
- **Anything you already know** about the interviewer or team

Optionally run `/job research` first if the user hasn't researched the company yet.

### 3. Pull job details

If a job URL or description is available, extract the key requirements using `mcp__claude_ai_Indeed__get_job_details`. This makes questions more specific.

### 4. Generate the prep kit

#### Likely questions (6-8 total)

Split by type based on interview round:

**Behavioral** (use STAR format):
- "Tell me about a time you [relevant challenge from job description]"
- "Describe a situation where [common friction point for this role]"

**Role-specific / technical:**
- Questions that probe the hard requirements from the job description
- At least one that tests for depth ("walk me through how you'd approach…")

**Company/culture fit:**
- Why this company? Why this role?
- One question unique to their recent news or product

#### For each behavioral question:

```
Q: [Question]

STAR prompt:
- Situation: [what context to set up]
- Task: [what your responsibility was]
- Action: [what you specifically did — this is where interviewers focus]
- Result: [quantified outcome if possible]

Coaching note: [what interviewers are really probing for here]
```

#### Closing section

**Questions to ask the interviewer** (3-5):
- One about the team/day-to-day
- One about success metrics for this role
- One that shows you did your research (reference something specific to the company)

**Cheat sheet** (1 page summary):
- 3 things to emphasize about yourself for this role
- 1 key company fact to reference
- Your 30-second intro / "tell me about yourself" answer

### 5. Update Notion tracker

Offer to update the job's Status to "Interview" in the Notion tracker.
