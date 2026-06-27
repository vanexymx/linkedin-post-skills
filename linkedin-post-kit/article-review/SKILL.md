---
name: article-review
description: Review and audit LinkedIn posts, articles, or any written content before publishing. Use this skill when the user asks to review, check, audit, proofread, or evaluate a post or article — especially for LinkedIn or professional content. Also triggers when the user says "review this", "check this post", "does this make sense", "is this too extreme", "would a recruiter like this", or wants feedback before publishing. The skill applies two independent review lenses — a neutral reader and a headhunter — then consolidates them into a single prioritized changes table.
---

# Article Review

This skill reviews finished content through two independent lenses and merges them into one verdict plus a single table of suggested changes.

The two lenses:
- **Neutral Reader** — `agents/neutral-reader.md` — logic, flow, tone, stereotypes, sensitivity, from a stranger's POV.
- **Headhunter** — `agents/headhunter.md` — career branding, recruiter red flags, technical credibility, positioning.

> **Environment note.** This is the **chat** kit — it runs both lenses inline, sequentially, as the normal path. If you are in Claude Code with subagent support, prefer `linkedin-studio`, which runs these as truly isolated subagents in parallel plus a fact-checker. Here, the isolation is simulated by treating each pass as a fresh read.

---

## Process

### Step 1 — Isolate the article
Extract the exact text to be reviewed. If the user pasted a draft, use that verbatim. If it came from an earlier turn, copy just the latest version. This is the ONLY content the review judges — ignore conversation history and prior drafts while reviewing.

### Step 2 — Run the Neutral Reader pass
Read `agents/neutral-reader.md` and apply it to the article exactly as written there. Treat this as a fresh read: judge only what is on the page, as if you'd never seen the draft before. Produce its structured review block verbatim in that file's return format.

### Step 3 — Run the Headhunter pass
Now read `agents/headhunter.md` and apply it. **Deliberately reset** — ignore what the Neutral Reader just said and re-read the article from a recruiter's POV. If the user shared author context (role, level, career goals) and wants positioning checked, factor that in here only. Produce its structured review block verbatim.

> Running both passes yourself means there is no true context isolation between them. Counteract this on purpose: don't let the first pass's conclusions bleed into the second. Each lens reaches its own verdict.

### Step 4 — Consolidate
Read both blocks. Identify overlaps (issues both lenses raised) and merge them into one row. Keep each lens's distinct findings. Don't re-litigate or override either pass — consolidate, don't re-review.

### Step 5 — Output
Produce, in this order:

1. A one-line **verdict**: publish as is / minor tweaks / needs rework.
2. The two raw review blocks (Neutral Reader, then Headhunter) so the user can see the source reasoning.
3. The **consolidated changes table** (below).

---

## Consolidated changes table

Merge every actionable flag from both lenses into one prioritized table, highest severity first. Cap at the ~8 changes that matter most; if there are more, note how many were trimmed.

```
## Suggested changes

| # | Severity | Source | Line / section | Issue | Suggested change |
|---|----------|--------|----------------|-------|------------------|
| 1 | 🔴 | Both | "<exact quote>" | <what's wrong> | <specific rewrite or action> |
| 2 | 🟡 | Headhunter | "<exact quote>" | ... | ... |
| 3 | 🟢 | Reader | "<exact quote>" | ... | ... |
```

- **Source** = `Reader`, `Headhunter`, or `Both`.
- **Severity** = 🔴 critical / 🟡 moderate / 🟢 minor.
- An issue caught by both lenses becomes ONE row marked `Both` — never duplicate it.
- Every row must have a concrete suggested change, never just a complaint.
- If neither lens found anything actionable, say so plainly and skip the table — don't invent rows.

---

## Global rules

- Always run BOTH lenses — never skip one, never collapse them into a single blended pass.
- Each lens judges ONLY the article (plus optional author context for the headhunter). No history, no prior reviews, no your-own-take.
- Stay neutral when consolidating. Don't add new criticism the lenses didn't raise.
- Quote exact lines in the table — no vague references.
- If the content is strong, say so. Don't pad the table to look thorough.

---

## After the review

Offer to apply the consolidated table back into a revised draft (this is the manual equivalent of `linkedin-studio`'s revise step). When revising, always address 🔴 flags; treat 🟡/🟢 as judgment calls and protect the author's voice — don't sand the post into corporate sameness just to clear every note.
