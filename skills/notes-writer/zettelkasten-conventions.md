# Zettelkasten Conventions

## Note Types

Each note type maps to an existing vault folder. The type determines structure, atomicity, and linking expectations.

| Type | Folder | Purpose | Atomic? | Template |
|------|--------|---------|---------|----------|
| Fleeting | `110 Daily notes/` | Quick captures, daily work log | No — append entries | Daily note |
| Literature | `130 Tech notes/` | Summarize external knowledge, docs, articles | Yes | Tech note |
| Permanent | `130 Tech notes/` | Original insight, architecture decision, discovered pattern | Yes | Tech note or Decision record |
| Project | `800 Projects/<project>/` | Project-scoped documentation | Yes | Project note |
| Reference | `300 Cheatsheets/` | Commands, configs, quick lookups | No — living doc | Cheatsheet |
| Meeting | `120 Meeting notes/` | Meeting captures with action items | Yes | Meeting note |
| Setup guide | `130 Tech notes/` | Installation & configuration walkthroughs | Yes | Setup guide |
| MOC | `000 Index/` | Maps of Content — link clusters of related notes | No — living doc | MOC |

### Choosing a note type

```
Did you learn something new from an external source?
  → Literature note

Did you make a decision or discover a pattern through your own work?
  → Permanent note (use Decision record template for architecture/design choices)

Did you set up or configure a service/tool?
  → Setup guide

Is this a daily log entry?
  → Fleeting note (append to today's daily note)

Is this project-specific and not reusable outside the project?
  → Project note

Is this a command reference or config snippet you'll look up repeatedly?
  → Reference note (cheatsheet)
```

---

## Frontmatter Standard

Every note (except daily/fleeting notes) must include YAML frontmatter:

```yaml
---
type: permanent | literature | project | reference | meeting | setup | moc
created: YYYY-MM-DD
tags: [domain-tag, type-tag]
related: [Note A, Note B]
moc: Parent MOC
---
```

### Field definitions

| Field | Required | Description |
|-------|----------|-------------|
| `type` | Yes | Note type from the table above |
| `created` | Yes | Creation date in ISO format |
| `tags` | Yes | At least one domain tag and one type tag |
| `related` | No | Plain-text note titles (Obsidian resolves these as links in Properties view) |
| `moc` | Yes (except MOCs) | Plain-text title of the parent MOC this note belongs to |

Daily notes do not use frontmatter — they are append-only logs.

---

## Note Maturation

Knowledge often starts as a fleeting observation and matures into a standalone note. The skill should recognize and facilitate this progression.

### Maturation path

```
Fleeting (daily note entry) → Literature or Permanent note (standalone)
```

### When to suggest extraction
- A daily note entry is **substantial** (>3 lines on one topic)
- The same topic appears in **multiple daily entries** across different days
- The entry contains **reusable knowledge** (commands, configs, architecture patterns)
- The user **refers back** to a daily entry from another context

### Extraction process
1. Identify the mature content in the daily note
2. Propose: `"Your daily entry on [topic] is substantial — worth extracting into a [[tech note]]?"`
3. Create a new atomic note with proper frontmatter, using the daily entry as the seed content
4. Replace the daily entry with a link: `- See [[New Note Title]]`
5. Update the relevant MOC

### Status lifecycle
Use status tags to track note maturity:
```
draft → stable → outdated
```
- **`draft`**: Note exists but may be incomplete or unverified
- **`stable`**: Reviewed, considered reliable, linked properly
- **`outdated`**: Superseded or no longer accurate — should link to its successor via `superseded_by:` in frontmatter

When marking a note as `outdated`, add a frontmatter field:
```yaml
superseded_by: "Successor Note Title"
```

---

## Tagging Taxonomy

Tags are lowercase, hyphenated, and organized into three categories.

### Domain tags — what product/area this relates to
- `rumo` — Rumo recommendation platform
- `spideocentral` — SpideoCentral / search platform
- `infrastructure` — Kubernetes, AWS, CI/CD, Terraform
- `go-product` — Go product onboarding
- `tooling` — Dev tools, editors, CLI utilities

### Type tags — what kind of knowledge this captures
- `architecture` — System design, service interactions
- `debugging` — Bug investigation, root cause analysis
- `setup` — Installation, configuration, onboarding
- `performance` — Optimization, benchmarks, tuning
- `decision` — Architecture or design decision record
- `process` — Workflows, pipelines, release procedures
- `api` — API design, endpoints, contracts

### Status tags (optional) — note maturity
- `draft` — Incomplete, needs review
- `stable` — Reviewed, considered reliable
- `outdated` — May no longer be accurate

### Rules
- Every note must have at least one domain tag and one type tag
- Use existing tags before creating new ones
- When creating a new tag, **immediately add it** to this taxonomy with a one-line description — do not defer
- Tags go in frontmatter `tags:` array, not inline `#hashtags` in body text
  - Exception: meeting notes may use inline hashtags for topic filtering (existing convention)

### Evolving the taxonomy
- **New domain detection**: When writing notes about a product or area with no matching domain tag, propose creating one: `"No domain tag for [X] — should I add it to the taxonomy?"`
- **Tag consolidation**: During periodic reviews, flag tags used only once — candidates for removal or merging into a broader tag
- **Rename propagation**: If a tag is renamed, update all notes using it (batch operation with user approval)

---

## Language

All notes are written in **English only**, regardless of the conversation language.

### Handling French legacy notes
- **During MOC updates**: If a French note is being linked into a MOC, offer to translate it: `"[[Note Title]] is in French — want me to translate it to English while linking it?"`
- **During cross-referencing**: Write MOC descriptions and "See Also" entries in English, even if the linked note is in French
- **Translation rule**: Only translate when actively working with the note — don't batch-translate unprompted
- **Preserve originals**: When translating, replace the content in-place (same file) after showing the user the translation

---

## Linking Rules

### Mandatory links
1. **Every permanent/literature/setup note** must link to at least one MOC via the `moc:` frontmatter field
2. **Every note** should have at least one `[[wikilink]]` in its body to a related note (the "no orphans" rule)
3. **Daily notes** should link to any notes created or modified that day: `Created [[Note Title]] today`

### Link types
- `[[wikilinks]]` — for all internal vault links
- Standard markdown `[text](url)` — for external URLs (Jira tickets, docs, GitHub)
- `![[embed]]` — for embedding images or note sections

### Linking patterns
- **"See also" section** — at the end of tech notes, list related notes
- **Contextual inline links** — link terms naturally in the body: `This builds on [[Kafka SSL Configuration]]`
- **Daily note anchors** — in daily notes, link back to the tech notes you worked on

### Anti-patterns
- Don't create circular-only link clusters (A→B→A with no outward links)
- Don't link to notes that don't exist yet without marking them explicitly
- Don't duplicate content — link to the source note instead

---

## Atomicity Guidelines

### The one-concept rule
Each permanent or literature note should capture **one concept, one decision, or one procedure**. If you find yourself writing about two distinct topics, split into two notes and link them.

### Size guidance
- **Target**: 40–120 lines (including frontmatter)
- **Warning**: >150 lines — consider splitting
- **Hard limit**: None, but anything over 200 lines should be reviewed for split opportunities

### Splitting strategy
When a note is too large:
1. Identify distinct sub-topics or sections
2. Extract each into its own note with proper frontmatter
3. Create or update a MOC that links all the pieces
4. Replace extracted content in the original with a link: `See [[Extracted Note]]`
5. The original may become the MOC itself if it was primarily organizational

### What NOT to split
- Cheatsheets / reference notes — these are lookup docs, length is fine
- MOCs — they grow as the vault grows
- Daily notes — they're append-only logs

---

## File Naming Conventions

| Note type | Pattern | Example |
|-----------|---------|---------|
| Daily note | `YYYY-MM-DD.md` | `2026-04-15.md` |
| Meeting note | `YYYY-MM-DD <type>.md` | `2026-04-15 Grooming.md` |
| Tech note | `<descriptive-title>.md` | `Kafka SSL Certificate Rotation.md` |
| Setup guide | `<service> - Setup.md` | `Rumo MCP - Setup.md` |
| Decision record | `<topic> - Decision.md` | `Search Scorer Algorithm - Decision.md` |
| Project note | `<topic>.md` (inside project folder) | `API Migration Plan.md` |
| Cheatsheet | `<tool>.md` | `Vim.md` |
| MOC | `<domain>.md` (inside `000 Index/`) | `Rumo.md` |

### Rules
- Use title case for note names
- Use hyphens in tags, spaces in filenames
- Keep filenames concise but descriptive — they appear in `[[wikilinks]]`
- No date prefix on tech notes (the `created` frontmatter field handles dating)
