---
name: notes-writer
description: Personal knowledge management skill using zettelkasten method. Captures learning, findings, and work to a markdown-based zettelkasten vault. Manages note creation, MOC updates, linking, and periodic vault maintenance. Activates after significant work, on maintenance triggers, or when the user requests vault organization.
---

# Notes Writer

## Overview

Three responsibilities: **capture** (turn findings into notes), **maintain** (surface hygiene issues), **audit** (dispatch vault-audit agent for structured cleanup).

**Cardinal rule**: Never write or modify vault files without explicit user approval.

**Graph role**: Suggest-only. Surface link and MOC candidates; the user decides what to connect.

---

## Vault Config

**Path resolution** (first match wins):
1. `$NOTES_WRITER_VAULT` environment variable
2. `vault_path` in `~/.config/notes-writer/config.yaml`
3. Ask the user on first use

**Session start**: If vault is detected, read `MANIFEST.md` at vault root first (if it exists). This gives folder roles, MOC index, and recent notes without re-scanning everything.

See `config.md` for full config schema and folder-discovery behavior.

---

## Note Types

Three types only. No others.

### `log` — Daily log
- Append-only. Never rewrite existing entries.
- Path: `daily/YYYY-MM-DD.md`
- One file per day. Append to today's file; create it if missing.
- No size limit.
- Frontmatter:
  ```yaml
  ---
  title: "YYYY-MM-DD"
  date: YYYY-MM-DD
  type: log
  ---
  ```

### `knowledge` — Atomic evergreen note
- One concept. Self-contained. Permanently useful.
- Path: `knowledge/<slug>.md` (lowercase-kebab-case)
- Max 150 lines. Over that: flag for split.
- Frontmatter:
  ```yaml
  ---
  title: "Human-readable title"
  date: YYYY-MM-DD
  type: knowledge
  tags: [tag1, tag2]
  ---
  ```

### `project` — Active work note
- Scoped to one active project or initiative.
- Path: `projects/<slug>.md` (lowercase-kebab-case)
- Any size. Archive when project closes.
- Frontmatter:
  ```yaml
  ---
  title: "Project Name"
  date: YYYY-MM-DD
  type: project
  status: active   # active | complete | archived
  tags: [tag1, tag2]
  ---
  ```

---

## Templates

### Log template
```markdown
---
title: "YYYY-MM-DD"
date: YYYY-MM-DD
type: log
---

# YYYY-MM-DD

## Done
- 

## Blockers
- 

## Links
- 
```

### Knowledge template
```markdown
---
title: ""
date: YYYY-MM-DD
type: knowledge
tags: []
---

# Title

One-sentence summary: what this note is about.

## Body

[Content here]

## Links
- 
```

### Project template
```markdown
---
title: ""
date: YYYY-MM-DD
type: project
status: active
tags: []
---

# Project Name

**Goal**: 

## Notes

## Links
- 
```

---

## Capture Workflow

Three phases. Never skip a phase.

### Phase 1: Analyze
1. Identify note type (log / knowledge / project).
2. Check if an existing note covers this concept. If yes, propose an update instead of a new file.
3. Identify the target path.

### Phase 2: Propose
Show the user:
- Proposed filename
- Full proposed content (new note) or diff (update)
- A `## Suggestions` block (if applicable) listing MOC or cross-link candidates — not auto-applied

Example suggestions block:
```
## Suggestions (optional — your call)
- Add to [[Backend MOC]]? (7 notes already there)
- Link from [[postgres-connection-pooling]]? (overlapping topic)
```

Wait for approval before writing.

### Phase 3: Write
Execute only what the user approved. Refresh `MANIFEST.md` after writing (see MANIFEST section).

---

## Graph Maintenance: Suggest-Only

The graph is valuable because it reflects deliberate human curation. AI proposes; user decides.

**When to suggest a MOC candidate**:
- ≥3 knowledge notes share a theme and no MOC exists for it
- Surface once, not repeatedly

**When to suggest a cross-link**:
- Strong conceptual overlap between a new note and an existing note
- Overlap must be substantive (shared mechanism, not just shared keyword)
- Suggest at most 2–3 links per capture; don't flood

**When to stay silent**:
- New note clearly belongs to an existing MOC already noted in MANIFEST
- Note is a daily log (logs don't generate link suggestions)
- Would be repeating a suggestion already declined

**Format**: Always in the `## Suggestions` block at end of Phase 2. Never apply without approval.

---

## MANIFEST.md

A session-cheap index at vault root. Read it instead of re-scanning on every session.

### Contents
```markdown
# Vault Manifest
_Last updated: YYYY-MM-DD by notes-writer_

## Folders
- daily/      — Daily logs (append-only)
- knowledge/  — Atomic evergreen notes
- projects/   — Project-scoped notes
- moc/        — Maps of Content

## Active MOCs
- [[Backend MOC]] (12 notes)
- [[Postgres MOC]] (7 notes)

## Recent notes (last 10)
- 2026-05-13 — [[connection-pool-sizing]]
- ...

## Stats
Notes: 187 · Orphans: 3 · Oldest stale MOC: 41 days
```

### When to read
- At session start, if vault is detected and MANIFEST.md exists

### When to refresh
- After any successful capture (Phase 3)
- After vault-audit execute mode completes

Refreshing MANIFEST requires user approval (it's a vault write), except after vault-audit execute mode completes — the execute approval covers it.

---

## Updating Existing Notes

**Update vs. new note**:
- Same concept, needs refinement → update existing
- New angle or distinct concept → new note

**Rules**:
- Always show a diff before modifying any existing note
- For `log` notes: append only — never rewrite existing entries
- For `knowledge` notes: show the full before/after of changed sections

---

## Audit Handoff

Dispatch `vault-audit` agent when:
- User explicitly requests a vault audit or cleanup
- Orphan count ≥5 (surfaced during maintenance scan)
- A MOC hasn't been updated in >30 days

Relay the agent's output verbatim. Don't editorialize or summarize unless the user asks.

---

## Detection Thresholds

Run these checks during maintenance scans (not on every capture):

| Issue | Threshold | Action |
|-------|-----------|--------|
| Orphan | `knowledge` note with 0 incoming links after 7 days | Flag for review |
| Oversized | `knowledge` note >150 lines | Flag for split |
| Empty | Any note <3 content lines (all types) | Flag for deletion |
| Stale MOC | MOC not updated >30 days | Flag for review |
| Naming violation | Filename not lowercase-kebab-case | Flag for rename |

Report all flags; don't auto-fix.

---

## Red Flags

Never do these:

- **Don't auto-create MOCs** — user creates MOCs; you suggest when thresholds are met
- **Don't auto-add wikilinks** to existing notes without showing a diff and getting approval
- **Don't write** without explicit approval (cardinal rule)
- **Don't invent note types** — log, knowledge, project only
- **Don't rewrite log entries** — append only
- **Don't skip the Propose phase** — even for "simple" captures
- **Don't repeat declined suggestions** — if user ignores a MOC/link suggestion, don't re-raise it
- **Don't scan the whole vault on every session** — read MANIFEST.md first
