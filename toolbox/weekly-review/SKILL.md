---
name: weekly-review
description: End-of-week review — close loops, surface drift, set next week's top three. Run once a week.
---

# weekly-review

## Reads
- The week's daily briefs in `personal/outputs/brief-*.md`
- All `objects/` notes, every domain
- `memory/` for context on ongoing threads

## Writes
- `personal/outputs/review-YYYY-Www.md` (typed `doc`, `doc_kind: update`)

## Steps
1. **Closed** — everything that hit `done`/`sent`/`delivered` this week, grouped by domain.
2. **Open loops** — objects with `next_action` set, `status: blocked`, or `status: draft`
   older than 7 days. Each gets a one-line "what unblocks it".
3. **Drift** — projects untouched for 14+ days. Ask: still real, or should it be `on-hold`?
4. **Needs review** — list every `status: needs-review` note; propose a classification for each.
5. **Next week's three** — propose the top three priorities. The human confirms or edits.

## Rules
- Never write to `inputs/`.
- Propose status changes to `objects/`; apply them only to frontmatter, never rewrite bodies.
