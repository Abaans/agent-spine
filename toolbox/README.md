# toolbox/

Portable skills. One folder per skill, one `SKILL.md` each. Any agent runs a skill by reading the
SKILL.md and following its body — no plugin system required.

Writing a new skill:

- Frontmatter: `name` + a `description` that says *when* to use it, not just what it does.
- Body: numbered steps, explicit file paths for what it reads and writes.
- Respect the write boundaries: never write to `inputs/`; `data/` is overwrite-on-refresh;
  `objects/` frontmatter-only; deliverables go to `outputs/`.
