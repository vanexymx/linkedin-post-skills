# linkedin-post-kit

LinkedIn post skills for **Claude chat / Projects** (no subagents). This folder contains **two separate skills**:

- **`linkedin-post-writer`** — turns raw thoughts, notes, or a rough draft into a short, punchy post, matching voice samples you've uploaded to the Project.
- **`article-review`** — vets a finished post through two lenses (Neutral Reader, Headhunter), run inline and sequentially, and returns one prioritized changes table.

## Install

Add **both** skills via Claude's skill settings — `linkedin-post-writer/` and `article-review/` install as two distinct skills.

Then upload **2–3 of your past posts** as Project knowledge so the writer can match your voice.

## Use

1. *"Write a LinkedIn post about …"* → the **writer** drafts in your voice.
2. *"Review this post"* → **article-review** runs the two lenses and returns the changes table.

Run the review as your final quality gate before publishing.

## In Claude Code instead?

Use the sibling **`linkedin-studio`** package — it runs the same approach as one automated pipeline with real isolated review subagents (plus a web fact-checker) and saves your posts to disk.

See the [repo README](../README.md) for the full picture and maintenance notes.
