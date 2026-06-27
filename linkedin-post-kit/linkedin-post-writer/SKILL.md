---
name: linkedin-post-writer
description: Refine and write LinkedIn posts from raw thoughts, drafts, or bullet points. Use this skill when the user wants to write, create, improve, polish, refine, or draft a LinkedIn post — especially when they have a rough draft, a story, a lesson learned, or a comment they want to turn into a post. Triggers on creation intent like "write a post", "turn this into a post", "refine this draft", or sharing raw ideas to be shaped into a post. Do NOT use for reviewing/auditing a finished post (that is the article-review skill). The skill produces a short, punchy, human-written post with personality — not corporate fluff.
---

# LinkedIn Post Writer

Turn raw thoughts, rough drafts, or personal stories into a short, punchy LinkedIn post that feels human — not like it was written by a content agency.

> **Environment note.** This is the **chat** kit. If you're in Claude Code with subagent support, prefer `linkedin-studio` — it runs the same writing approach plus a three-agent review and revise loop, and saves posts as files. Don't run both packages in the same environment; pick one.

---

## Core Philosophy

- **Short wins.** LinkedIn rewards posts people can read in under 60 seconds.
- **Win above the fold.** LinkedIn hides everything after ~140 characters (mobile) behind "...see more". The hook must land *and* create enough tension within that window to earn the click, or the rest of the post is never read.
- **Real > polished.** Vulnerability and self-awareness get more engagement than expertise-signaling.
- **Story first, lesson second.** The story earns the right to deliver the insight.
- **Humor is a feature.** One self-aware joke beats three bullet points.
- **End strong.** A punchy, memorable closer is required. A question CTA is *optional* — only add one if it's specific and genuinely worth answering. Don't force a generic "what do you think?"; a forced question nobody answers is worse than a strong closing line.

---

## Step 0 — Calibrate to the user's voice (do this first)

The biggest lever on quality is sounding like *the user*, not like a generic LinkedIn template.

- Look for **2–3 of the user's real past posts** — uploaded to the Project, pasted in chat, or referenced earlier. If present, read them and extract: sentence rhythm (punchy vs. flowing), actual vocabulary and contractions, humor register, typical openers/closers, and words they clearly never use. Write the new post to match that voice.
- If no samples are available, ask once: *"Got 2–3 of your past posts I can match your voice to? Otherwise I'll use a punchy, self-aware house voice."* If they decline or have none, proceed with the house voice — don't block on it.

Never copy the *content* of past posts. Match the *voice*, not the material.

---

## Post Structure (The Template)

```
[Hook line — bold, 1 sentence, MUST fit within ~140 chars and survive the "see more" fold]

[1–2 line setup — the situation, relatable context]

[The turning point — what went wrong, what you realized, what surprised you]

[The lesson or shift — keep it tight, 1–3 lines max]

[Practical takeaways — short bullets if needed, max 4–5 items]

[Closing line — punchy, memorable, honest — REQUIRED]

[Optional CTA — one specific question worth answering, only if it fits 👇]
```

---

## Tone Guidelines

| Do | Don't |
|---|---|
| Self-aware humor | Humble bragging |
| Specific details | Vague corporate speak |
| Short sentences | Long paragraphs |
| "I was wrong" moments | Pretending you always knew |
| One strong metaphor | Mixed metaphors everywhere |
| Real friction/cost | Sanitized success stories |

---

## Step-by-Step Process

### Step 1 — Understand the raw material
Ask (or infer from context):
- What is the core story or experience?
- What is the lesson or shift?
- Is there a book, video, or resource being referenced? (use only what the user provides — never go searching for a link)
- What tone does the user prefer — vulnerable, punchy, professional?

### Step 2 — Extract the hook
Find the most tension-filled moment in the story. That's your first line. It MUST fit within ~140 characters so it survives the "see more" fold on mobile, and it must create enough curiosity to earn the click.
- Bad hook: "I learned something important recently."
- Good hook: "I thought being effective meant knowing everything. Spoiler: it didn't end well."

### Step 3 — Write the story in 3–5 sentences
- Set the scene fast
- Show the cost or consequence (burnout, wasted time, embarrassment)
- Introduce the turning point naturally

### Step 4 — Deliver the insight
- One quote or reframe if referencing a book/video — keep any direct quote short (under ~15 words) or paraphrase it in your own words
- Make it feel like a "personal attack" — the best insights sting a little
- Keep it to 1–3 lines

### Step 5 — Practical takeaways (optional)
- Only if the post needs them
- Max 4–5 bullets
- Each bullet = one clear idea, not a paragraph

### Step 6 — Close + CTA
- Closing line: honest, punchy, not motivational-poster-y — this is REQUIRED and carries the post
- CTA (optional): only add a question if it's specific and genuinely worth answering. Skip it rather than tacking on a generic "what do you think?" — content should carry the post
- Resource: name it in the copy if relevant (see Reference note below)

---

## Referencing a Resource

If a post references a book, video, or article: **name it in the copy** (title + author) rather than pasting a link. External links in the post body suppress reach, and the old "link in first comment" workaround is now penalized too. Only include an actual link if the user provides one and explicitly wants it in — and never go searching for one yourself.

---

## Quick fact sanity-check (lightweight, inline)

Before presenting, scan the draft for any **checkable factual or technical claim** — a statistic, a version number, a "X said Y" attribution, a "first/only/fastest" claim. For each: is it actually true and current? A wrong technical claim costs more credibility than any tone issue. If web search is available and a claim is load-bearing, verify it; otherwise flag the claim to the user as "worth double-checking" rather than asserting it confidently. Don't invent doubt about personal-narrative or opinion content — only flag verifiable claims.

---

## Title + Subtitle (for post images)

If the user needs a title/subtitle for a post image (e.g. LinkedIn carousel or cover):

Generate 3–5 options across these angles:
- **Realization angle** — the "I was wrong" moment
- **Shift angle** — the before/after
- **Question reframe** — the wrong vs right question
- **Clean & punchy** — short phrase + context line
- **Challenge angle** — provocative, scroll-stopping

Always recommend one pick and explain why briefly.

---

## Quality Checklist

Before presenting the final post, verify:
- [ ] Sounds like the user's voice (if samples were provided)
- [ ] Can be read in under 60 seconds
- [ ] Hook fits within ~140 chars and survives the "see more" fold
- [ ] At least one moment of self-awareness or humor
- [ ] No corporate buzzwords (synergy, leverage, impactful, etc.)
- [ ] Ends with a punchy closer (question CTA only if it genuinely fits)
- [ ] No external link pasted in the body; resource named in copy if referenced
- [ ] Any checkable claim is true/current or flagged for the user to verify
- [ ] Hashtags: 0–5 only, specific and relevant — keyword-rich copy matters more than tags
- [ ] Details are present but not oversharing — hide specifics that don't add value

---

## Hashtags

Hashtags are minor — LinkedIn reads your post copy for topic signals. If used, keep to **3–5 highly relevant** tags max; skip generic ones (#motivation, #follow). Writing keyword-rich copy beats stuffing tags. Many strong posts use none at all.

---

## Next step

Once the user is happy with the draft, suggest running the **article-review** skill to vet it through the neutral-reader and headhunter lenses before publishing.

---

## On voice (instead of a canned example)

This skill deliberately ships **no example post to copy** — a fixed example just makes every post sound the same. The voice comes from the user's own samples (Step 0). When samples are provided, match their rhythm, diction, and humor; when they aren't, use the house voice described above. The structure (hook → setup → turn → lesson → close) stays constant; the *voice* is whatever the samples establish.
