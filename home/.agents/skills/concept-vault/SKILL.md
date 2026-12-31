---
name: concept-vault
description: "Capture, deduplicate, crawl related concepts, and run daily spaced reviews against the user's Obsidian concept vault (/Users/jwyce/omoi/Learning) and GitHub OSS Radar (/Users/jwyce/omoi/Radar). Use when capturing a concept/link, running a daily concept review, crawling sources for new concepts, or running the weekly OSS radar."
---

# Concept Vault & OSS Radar

Manage the user's personal learning vault in `/Users/jwyce/omoi/Learning/` and open-source radar in `/Users/jwyce/omoi/Radar/`.

## Vault Layout

- **Concepts:** `/Users/jwyce/omoi/Learning/Concepts/<slug>.md` (one note per concept)
- **Table view:** `/Users/jwyce/omoi/Learning/Concepts.base`
- **Tracked sources:** `/Users/jwyce/omoi/Learning/Sources.md`
- **OSS Radar:** `/Users/jwyce/omoi/Radar/` (`taste-neighbors.json`, `seen-repos.json`, `Digests/YYYY-MM-DD.md`)

## Concept Note Schema

Every concept lives in its own file `/Users/jwyce/omoi/Learning/Concepts/<kebab-slug>.md`:

```markdown
---
title: <Concept Name>
topic: gaming | ui | software | product-distribution | <future-domain>
tags: []
status: new # new | learning | reviewed | mastered
added: YYYY-MM-DD
last_reviewed:
review_count: 0
source_author: "@handle or author"
source_url: "https://..."
related:
  - "[[Other Concept]]"
---

# <Concept Name>

**Gist:** 1–2 plain-English sentences explaining what it is.

**Why it matters:** How it helps inspire a project, build a better product, or distribute it.

**Key details & vocab:**
- Bullet 1
- Bullet 2

**Sources & further reading:**
- [Original post](https://...)
- [Canonical reference](https://...)
```

## Deduplication Rule (Strict)

Before creating any concept note:
1. Search `/Users/jwyce/omoi/Learning/Concepts/` by filename, `title`, and aliases/synonyms.
2. If the concept already exists, **do not create a duplicate**. Instead, append any new source link or sharper insight to the existing note and update `related`.

## Workflows

### 1. Capture & Crawl Out
When given a post, link, idea, or batch of new posts from `Sources.md`:
1. Extract the concrete technical, design, gaming, or product/distribution concepts and vocabulary (skip generic hot takes or ephemeral news).
2. Deduplicate against `Learning/Concepts/`.
3. **Crawl out:** For each genuinely new high-signal concept, do 1–2 targeted web searches to find its canonical name, best reference/article, and 1–2 closely related concepts worth linking (`[[...]]`).
4. Write the concise note(s) with `status: new`, `review_count: 0`, and source links.

### 2. Daily Review (3–5 concepts)
When running a daily review:
1. Scan `Learning/Concepts/*.md` frontmatter and pick **3–5 concepts**:
   - 1–2 with `status: new` (never reviewed)
   - 2–3 with `status: learning` or `reviewed` whose `last_reviewed` is oldest (skip `mastered`).
2. Present each briefly (name + topic + 1-line prompt or question, or full crisp refresher depending on user preference) and ask which ones they want to dive deeper into, mark `reviewed`, or mark `mastered`.
3. After reviewing, update each note's frontmatter: set `last_reviewed: YYYY-MM-DD`, increment `review_count`, and update `status` (`learning` → `reviewed` → `mastered`).

### 3. Weekly X Likes Taste Refresh
When refreshing from X likes (using the logged-in preview browser or an exported archive):
1. Check recent liked posts since `Last Weekly X Likes Sync` in `Sources.md`.
2. Add/update high-signal authors in `Sources.md` under `Tracked X / Twitter Accounts` with their topics and any blog/RSS links.
3. Run **Capture & Crawl Out** on the best new concepts from those likes, and update `Last Weekly X Likes Sync`.

### 4. Weekly GitHub OSS Radar
1. Run `/Users/jwyce/omoi/Radar/scripts/oss_radar.py` (or fetch recent stars from top taste neighbors in `taste-neighbors.json` + `https://console.dev/rss.xml`).
2. Filter out repos already starred by `jwyce` or listed in `seen-repos.json`.
3. Write a concise weekly digest to `/Users/jwyce/omoi/Radar/Digests/YYYY-MM-DD.md` (top 10–15 repos grouped by theme with star count, 1-line description, and who starred it) and record them in `seen-repos.json`.
