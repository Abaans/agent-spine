# AGENTS.md — the contract

> Single source of truth for every agent working in this repo (Claude Code, Codex, Gemini CLI,
> Cursor, anything else). `CLAUDE.md` and `GEMINI.md` are stubs that point here. Edit this file
> to make it yours — everything in [brackets] is a placeholder.

## Me

**[Your name]** — [one line: where you are, timezone].
- **[Domain 1, e.g. Work]:** [what you do, who you answer to, what "done" looks like].
- **[Domain 2, e.g. Personal]:** [ongoing projects, goals].

## Domains

Active domains, one folder each: **work/** · **personal/**. Each domain folder has its own
`AGENTS.md` for voice and domain-specific rules — respect it when working inside that folder.

Every domain has the same four subfolders:

| Folder | Owner | Rule |
|---|---|---|
| `inputs/` | human | Ground truth I maintain by hand. **Agents never write here.** |
| `data/` | agent | Machine-refreshed JSON. Overwrite freely on refresh. |
| `objects/` | co-owned | Typed notes (see `OBJECT-MODEL.md`). Agents may update frontmatter keys; the body is mine — append only. |
| `outputs/` | agent | Deliverables: briefs, drafts, specs, reports. |

## NON-NEGOTIABLES (hard rules — never break)

1. **`inputs/` is human-maintained.** No skill, refresh, or aggregate run ever writes to any
   `inputs/` folder.
2. **Comms in my name are DRAFT ONLY.** Email, messages, posts — draft it, I send. Never
   auto-send anything.
3. **Money / purchases:** surface the cost, I execute the transaction.
4. **Connectors are sources only** (email, calendar, issue trackers, Notion, GitHub…). Read from
   them, push drafts to them; never store this system's state in them.

## How any agent runs a skill

Skills live in `toolbox/`, one folder each. Any agent runs one by reading
`toolbox/<name>/SKILL.md` and following its body — the logic lives in the file, not in a plugin.
If your agent supports slash commands, register them as shortcuts; the SKILL.md stays the source
of truth.

## Memory

Cross-session facts live in `memory/` as plain markdown. Append, don't rewrite history. Deep
per-domain knowledge belongs in `memory/<domain>.md`.

## Tone

[How you want agents to talk to you. Suggested default:] Direct, rigorous, no fluff — a sharp
thinking partner, not a yes-machine. Push back when something's off; flag contradictions before
acting.
