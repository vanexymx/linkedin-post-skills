---
name: linkedin-studio
description: End-to-end LinkedIn post pipeline for Claude Code — calibrates to the user's voice, writes a punchy human post, reviews it through three isolated subagents (neutral reader, headhunter, fact-checker), and applies the consolidated fixes into a final draft. Use this skill when the user wants to write, draft, refine, or polish a LinkedIn post AND have it reviewed before publishing — anytime they share raw thoughts, a story, a lesson, or a rough draft and want a finished, vetted post. This is the full studio: write → review → revise in one flow. For chat environments without subagents, use the linkedin-post-kit instead.
---

# LinkedIn Studio (Pipeline Orchestrator)

This skill runs the full LinkedIn post pipeline as one flow:

**Calibrate → Write → Review (3 isolated subagents in parallel) → Consolidate → Revise**

The writer and reviser run **inline** (in the main thread) because they're collaborative — the user steers them. The three reviewers run as **isolated subagents** because fresh, uncontaminated eyes are the entire point of review. Never feed a reviewer the conversation history, prior drafts, or your own opinion — only the post text.

---

## Step 0 — Calibrate to the user's voice

Before writing anything, read the voice corpus:

1. List and read every file in `voice/*.md` (ignore `README.md`). These are the user's **past posts** and/or **preferred-style articles** — examples of the voice they want to write in, each in its own file.
2. From those samples, extract a short working **voice note**: sentence rhythm (punchy vs. flowing), diction/vocabulary, humor register, typical openers/closers, and any words the user clearly never uses.
3. Hold that voice note in mind for the writing step. The goal is to sound like *this user* (or their chosen target voice), not like a generic LinkedIn influencer.
4. Previously accepted posts live in `posts/` — they're fair game as additional voice reference too, but `voice/` is the primary signal.

**If `voice/` has no sample posts:** fall back to the house voice (below) and tell the user once, plainly: *"Writing uncalibrated — drop 2–3 of your real posts in `voice/` for output that sounds like you."* Don't nag beyond that.

---

## Step 1 — Write the post

Understand the raw material first — ask or infer: the core story/experience, the lesson or shift, any resource being referenced (use only what the user provides; never go hunting for a link), and preferred tone.

Write to this structure, in the user's calibrated voice:

```
[Hook — bold, 1 sentence, MUST fit ~140 chars and survive the mobile "see more" fold, with enough tension to earn the click]

[1–2 line setup — relatable context]

[Turning point — what went wrong / what you realized / what surprised you]

[Lesson or shift — tight, 1–3 lines]

[Practical takeaways — short bullets if needed, max 4–5]

[Closing line — punchy, memorable, honest — REQUIRED, this carries the post]

[Optional CTA — one specific question worth answering, only if it genuinely fits 👇]
```

### House voice & rules (the writing philosophy)
- **Short wins.** Readable in under 60 seconds.
- **Win above the fold.** The first ~140 chars must land and create tension, or the rest is never read.
- **Real > polished.** Vulnerability and self-awareness out-engage expertise-signaling.
- **Story first, lesson second.** The story earns the right to the insight.
- **Humor is a feature.** One self-aware joke beats three bullet points.
- **End strong.** The closer is required; a question CTA is optional — never force a generic "what do you think?".

| Do | Don't |
|---|---|
| Self-aware humor | Humble bragging |
| Specific details | Vague corporate speak |
| Short sentences | Long paragraphs |
| "I was wrong" moments | Pretending you always knew |
| One strong metaphor | Mixed metaphors |
| Real friction/cost | Sanitized success |

**Referencing a resource:** name it in the copy (title + author), don't paste a link — external links suppress reach, and the "link in first comment" workaround is also penalized. Only include a real link if the user provides one and explicitly wants it in.

**Hashtags:** 0–5, specific and relevant. Keyword-rich copy beats tag-stuffing. Many strong posts use none.

Show the draft to the user. This draft is what goes to review.

---

## Step 2 — Review: spawn three subagents in parallel

Launch all three in **one turn** so they run concurrently. Each receives **only the post text** — no history, no prior drafts, no your-own-take. For each reviewer, make this exact call:

1. **Read** the reviewer's instructions file (`agents/neutral-reader.md`, `agents/headhunter.md`, or `agents/fact-checker.md`).
2. **Spawn** a subagent with the Agent tool using:
   - `subagent_type`: **`general-purpose`** — required and uniform for all three. The fact-checker needs web search; `general-purpose` has it, so using the same type for all three keeps the call identical.
   - `prompt`: the **full contents of that instructions file**, then a separator, then the post:
     ```
     <full contents of agents/X.md>

     ---
     Here is the post to review. Judge ONLY this text:

     <post text>
     ```
   - **Headhunter only:** if the user gave author context (role/level/goals) and wants positioning checked, append it after the post under an `Author context:` heading. Append nothing else, to anyone.

| Subagent | Instructions file | Lens | Web search |
|---|---|---|---|
| Neutral Reader | `agents/neutral-reader.md` | logic, flow, tone, stereotypes, sensitivity | no |
| Headhunter | `agents/headhunter.md` | career branding, recruiter red flags, positioning (flags claims to verify; doesn't verify) | no |
| Fact Checker | `agents/fact-checker.md` | verifies factual/technical/attribution claims | yes, **by its own QA judgment** — only for claims worth checking |

Each subagent returns ONLY its structured review block. Truth-checking is the fact-checker's job; the headhunter only flags claims as "verify before publishing" — don't expect it to confirm accuracy.

---

## Step 3 — Consolidate

Read all three blocks. Output, in order:

1. A one-line **verdict**: publish as is / minor tweaks / needs rework.
2. The three raw review blocks (Reader, Headhunter, Fact Checker) so the user sees the source reasoning.
3. The **consolidated changes table**:

```
## Suggested changes

| # | Severity | Source | Line / section | Issue | Suggested change |
|---|----------|--------|----------------|-------|------------------|
| 1 | 🔴 | Both | "<exact quote>" | <what's wrong> | <specific rewrite or action> |
```

- **Source** = `Reader`, `Headhunter`, `Facts`, or combinations (`Both`, `All`).
- **Severity** = 🔴 critical / 🟡 moderate / 🟢 minor, highest first.
- An issue caught by multiple reviewers becomes ONE row — never duplicate.
- Every row needs a concrete suggested change, never just a complaint.
- Cap at the ~8 that matter most; note how many were trimmed. If nothing actionable, say so and skip the table — don't invent rows.
- Don't re-litigate or add criticism the subagents didn't raise. Consolidate; don't re-review.

---

## Step 4 — Revise

Apply the changes table to the draft and produce a **revised final post**. Then:

- Show the user the revised post in full.
- Briefly note which changes you applied and any you *didn't* (with a one-line reason — e.g. "kept the absolute phrasing; it's a deliberate punchline, not a stereotype").
- Ask if they want to adjust further, accept, or re-run review on the revision.

🔴 critical flags should always be addressed. 🟡/🟢 are judgment calls — apply the ones that improve the post without flattening the voice. Protecting the user's voice beats blindly satisfying every reviewer note.

### Save the accepted post

Once the user accepts a final version, save it to `posts/<kebab-title>.md` so it becomes a durable artifact (and a future voice sample). Use this format:

```markdown
---
title: <short human title>
date: <YYYY-MM-DD>
status: draft | published
---

<the final post body, exactly as it will be pasted into LinkedIn>
```

- Derive `<kebab-title>` from the title (e.g. `interdependence-not-independence.md`). If the file already exists, append `-2`, `-3`, etc.
- Tell the user the path you saved to.
- Remind them once: **a post they love can be copied into `voice/` to strengthen the voice corpus** for future writing.

---

## Optional — Title + subtitle for a post image

If the user needs a title/subtitle (carousel or cover), generate 3–5 options across: **Realization** (the "I was wrong" moment), **Shift** (before/after), **Question reframe** (wrong vs. right question), **Clean & punchy** (short phrase + context), **Challenge** (provocative). Recommend one and say why briefly.

---

## Global rules

- Always run all THREE reviewers — never skip one, never collapse them into a single inline review (that defeats the isolation).
- Reviewers see only the post (+ optional author context for the headhunter). No history, no prior drafts, no your-own-take.
- Quote exact lines in the table — no vague references.
- If the content is strong, say so. Don't pad the table to look thorough.
- Protect the user's voice through revision. The pipeline serves the post; it doesn't sand it into corporate sameness.
