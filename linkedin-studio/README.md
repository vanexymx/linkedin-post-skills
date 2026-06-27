# linkedin-studio

A LinkedIn post **pipeline** for Claude Code: calibrate → write → review → revise → save, in one skill.

When you ask Claude to write or refine a post, it drafts in your voice, runs three review subagents in parallel (Neutral Reader, Headhunter, Fact-Checker), merges their findings into one prioritized changes table, applies the fixes while protecting your voice, and saves the result.

## Install

Copy this whole folder into your skills directory:

- User-level: `~/.claude/skills/linkedin-studio/`
- Project-level: `<your-project>/.claude/skills/linkedin-studio/`

Keep `voice/`, `posts/`, and `agents/` next to `SKILL.md` — the skill reads and writes them by relative path.

## Set up your voice (do this first)

Add 2–3 `.md` files to [`voice/`](voice/) — your own past posts, or posts whose voice you want to borrow (one per file). This is the biggest lever on quality. Details in [`voice/README.md`](voice/README.md).

Without samples, the skill writes in a generic house voice and tells you once it's running **uncalibrated**.

## Use

In Claude Code, just ask:

- *"Write a LinkedIn post about the time I …"*
- *"Turn these notes into a post."*
- *"Refine this draft."*

The skill triggers, runs the full pipeline, and saves each accepted post to [`posts/`](posts/) as `<title>.md`. Love one? Copy it into `voice/` so future posts sound more like you.

## In Claude chat instead?

Use the sibling **`linkedin-post-kit`** package — chat has no subagents, so it runs the same approach inline.

See the [repo README](../README.md) for the full picture and maintenance notes.
