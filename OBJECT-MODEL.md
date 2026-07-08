# OBJECT-MODEL.md — typed notes

> The "everything is an object" layer: every markdown note that represents a *thing* (not prose)
> carries YAML frontmatter conforming to one of the schemas below. Anything that can query
> frontmatter — Obsidian Bases, a script, an agent — can build views without parsing prose.
> Templates in `templates/`.

## Conventions

- **`type` is required** on every typed note — it's the discriminator every view filters on.
- **Dates are ISO `YYYY-MM-DD`** in frontmatter.
- **`status: needs-review`** is valid on every type — it marks a note whose classification was
  ambiguous. Review those first.
- **Links are wikilinks in quotes**: `client: "[[jane-doe]]"`.
- Property budget: **max 8 per type**. Every property must be justified by a real query you run.

## Starter types

### task
| Property | Values | Required |
|---|---|---|
| `type` | `task` | yes |
| `status` | `todo` `doing` `blocked` `done` `needs-review` | yes |
| `due` | ISO date | no |
| `domain` | domain name | yes |
| `about` | wikilink to project/person | no |

### project
| Property | Values | Required |
|---|---|---|
| `type` | `project` | yes |
| `status` | `idea` `scoping` `in-progress` `delivered` `on-hold` `needs-review` | yes |
| `client` | wikilink | no |
| `due` | ISO date | no |
| `next_action` | text — a project with a next action is an open loop | no |
| `domain` | domain name | yes |

### person
| Property | Values | Required |
|---|---|---|
| `type` | `person` | yes |
| `relation` | `colleague` `client` `friend` `family` `other` | yes |
| `contact` | text | no |
| `domain` | domain name | yes |

### doc
Any authored/generated document — one type replaces six near-identical would-be types.

| Property | Values | Required |
|---|---|---|
| `type` | `doc` | yes |
| `doc_kind` | `spec` `plan` `research` `update` `log` `other` | yes |
| `status` | `draft` `final` `superseded` `needs-review` | yes |
| `about` | wikilink | no |
| `created` | ISO date | no |
| `domain` | domain name | yes |

### draft
An outbound comms draft — pairs with the draft-only rule: `status: draft` means it's waiting for
*you* to send it.

| Property | Values | Required |
|---|---|---|
| `type` | `draft` | yes |
| `status` | `draft` `sent` `dropped` | yes |
| `channel` | `email` `message` `post` `other` | no |
| `recipient` | text | no |
| `domain` | domain name | yes |

Add types sparingly. If a new type would share 6+ properties with `doc`, it's a `doc_kind`.
