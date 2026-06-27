# linkedin-post-skills

Claude skills for **writing and reviewing LinkedIn posts**. Same opinions about what makes a good post — short, punchy, human, no corporate fluff — packaged two ways depending on what your environment can do.

- **`linkedin-studio/`** → for **Claude Code**. One skill that runs the whole pipeline (write → review → revise) using real review subagents, and saves your posts to disk.
- **`linkedin-post-kit/`** → for **Claude chat / Projects**. Two lightweight skills (a writer and a reviewer) that do the same job inline, without subagents.

> **Install one set per environment, not both.** Their triggers overlap, so running `linkedin-studio` and the post-kit's writer in the same place will make them compete. Pick the package that matches where you work.

---

## At a glance

| | [`linkedin-studio/`](linkedin-studio/) | [`linkedin-post-kit/`](linkedin-post-kit/) |
|---|---|---|
| **Environment** | Claude Code | Claude chat / Projects |
| **Skills inside** | 1 (`linkedin-studio`) | 2 (`linkedin-post-writer`, `article-review`) |
| **Flow** | write → review → revise, in one skill | write and review as separate steps you trigger |
| **Review** | 3 isolated subagents in parallel | 2 lenses, inline and sequential |
| **Reviewers** | Neutral Reader · Headhunter · **Fact-Checker** (web) | Neutral Reader · Headhunter |
| **Voice source** | `voice/*.md` files you add to the skill | sample posts you upload to the Project |
| **Saves posts** | yes → `posts/<title>.md` | no (chat can't write to disk) |

---

## linkedin-studio (Claude Code)

A single orchestrator skill. When you ask Claude to write or refine a LinkedIn post, it:

1. **Calibrates** — reads your past / preferred-style articles from `voice/` and extracts your voice (rhythm, diction, humor).
2. **Writes** — drafts in that voice, inline, so you can steer it.
3. **Reviews** — spawns three `general-purpose` subagents in parallel, each seeing only the post:
   - **Neutral Reader** — logic, flow, tone, stereotypes, sensitivity
   - **Headhunter** — career branding, recruiter red flags, positioning (flags shaky claims; doesn't verify them)
   - **Fact-Checker** — verifies factual / technical / attribution claims, searching the web by its own QA judgment
4. **Consolidates** — merges every finding into one prioritized changes table.
5. **Revises** — applies the fixes while protecting your voice, then saves the accepted post to `posts/<title>.md`.

The corpus compounds: a post you love can be promoted from `posts/` back into `voice/` so future drafts sound more like you.

## linkedin-post-kit (Claude chat)

Two skills, same opinions, no engines:

- **`linkedin-post-writer`** — turns raw thoughts into a post, matching voice samples you've uploaded to the Project.
- **`article-review`** — vets a finished post through the Neutral Reader and Headhunter lenses (run inline, sequentially) and returns the same prioritized changes table.

After writing, run `article-review` as the final quality gate before you publish.

---

## Install & use

### Claude Code → `linkedin-studio`

1. Copy the **`linkedin-studio/`** folder into your skills directory:
   - User-level (all projects): `~/.claude/skills/linkedin-studio/`
   - Project-level (one repo): `<your-project>/.claude/skills/linkedin-studio/`
2. Add **2–3 voice samples** to `linkedin-studio/voice/` — one `.md` file each (your own posts, or posts whose voice you want to borrow). See [`voice/README.md`](linkedin-studio/voice/README.md). Without samples it writes in a generic house voice and tells you it's uncalibrated.
3. In Claude Code, just ask: *"write a LinkedIn post about …"* or *"refine this draft."* The skill triggers, runs the pipeline, and saves the result to `linkedin-studio/posts/`.

> Keep `voice/` and `posts/` alongside `SKILL.md` — the skill reads and writes them by relative path.

### Claude chat / Projects → `linkedin-post-kit`

1. Add **both** skills from `linkedin-post-kit/` — `linkedin-post-writer/` and `article-review/` — via Claude's skill settings. They install as two separate skills.
2. Upload **2–3 of your past posts** as Project knowledge so the writer can match your voice.
3. Ask Claude to *"write a LinkedIn post …"* (writer), then *"review this post"* (review) before publishing.

---

## Repo layout

```
linkedin-post-skills/
├── linkedin-studio/                 # Claude Code package (1 skill)
│   ├── SKILL.md                     # the pipeline orchestrator
│   ├── agents/                      # neutral-reader, headhunter, fact-checker
│   ├── voice/                       # your voice samples (you add these)
│   └── posts/                       # accepted posts saved here
└── linkedin-post-kit/               # Claude chat package (2 skills)
    ├── linkedin-post-writer/SKILL.md
    └── article-review/
        ├── SKILL.md
        └── agents/                  # neutral-reader, headhunter
```

Your personal voice samples and saved posts are git-ignored — the repo ships the tooling, not your content.

---

## Maintenance

`neutral-reader.md` and `headhunter.md` are intentionally **byte-identical** across both packages. **`linkedin-studio/agents/` is the canonical copy** — edit there, then copy into `linkedin-post-kit/article-review/agents/`. The fact-checker is Code-only and lives in `linkedin-studio` alone.
