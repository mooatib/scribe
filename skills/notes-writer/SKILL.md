---
name: notes-writer
description: >
  Personal knowledge management skill using zettelkasten method. Captures learning,
  findings, and work to a markdown-based zettelkasten vault. Manages note creation, MOC updates, linking,
  and periodic vault maintenance. Activates after significant work, on maintenance triggers,
  or when the user requests vault organization.
---

# Notes Writer — Knowledge Management

## Overview

This skill manages the user's personal knowledge vault using zettelkasten principles. It has three responsibilities:

1. **Capture** — After meaningful work, propose writing a note and handle the full lifecycle: create the note, update MOCs, add cross-references
2. **Maintain** — Detect and suggest fixes for vault health issues: orphan notes, missing links, stale MOCs, oversized notes
3. **Audit** — On request, dispatch the `vault-audit` agent for structured cleanup (see `agents/vault-audit.md`)

**Cardinal rule**: Never write to the vault without explicit user approval. Propose first, write after confirmation.

## Supporting Documents

| File | Purpose |
|------|---------|
| `config.md` | Configuration via `$NOTES_WRITER_VAULT` env var and optional config.yaml |
| `zettelkasten-conventions.md` | Note types, frontmatter standard, tagging taxonomy, linking rules, atomicity guidelines |
| `templates.md` | All note templates with structure and examples |
| `moc-management.md` | How to create, update, and maintain Maps of Content |
| `periodic-review.md` | Weekly lite health check workflow |
| `detection-rules.md` | Shared thresholds for orphan detection, oversizing, naming conventions |

**Read these documents before writing any note.** They define the conventions this skill enforces.

## Vault Configuration

**Required**: Set environment variable `$NOTES_WRITER_VAULT` to your vault's absolute path.

**Optional**: Create `~/.config/notes-writer/config.yaml` to customize folder roles and taxonomy. See `config.md` for schema.

### Folder roles

This skill recognizes these conceptual folder roles. Their exact paths are discovered from your vault structure or configured in `config.yaml`:

- **MOC folder** — Maps of Content linking notes by topic
- **Daily notes folder** — Fleeting notes (daily log, append-only)
- **Meeting notes folder** — Meeting captures
- **Tech notes folder** — Literature & permanent notes (can have subfolders by domain)
- **Cheatsheets folder** — Reference notes
- **Projects folder** — Project-scoped documentation
- **To-dos folder** — Task lists

On first use, if `config.yaml` doesn't exist, the skill discovers these by scanning your vault root and asking for clarification if ambiguous.

---

## When to Activate

### Capture triggers
Suggest a note at natural session checkpoints (task done, question answered, issue resolved):

| Situation | Note type | Template |
|-----------|-----------|----------|
| Feature implemented | Permanent note | Tech note |
| Architecture/design decision made | Permanent note | Decision record |
| Complex bug debugged | Permanent note | Tech note |
| New service/tool set up | Setup guide | Setup guide |
| Learned something from docs/articles | Literature note | Tech note |
| Infrastructure change | Permanent note | Tech note |
| Long dev session wrapping up | Fleeting note | Daily note |
| Meeting just concluded | Meeting note | Meeting note |

### Maintenance triggers
Detect and suggest during any session:
- **Orphan notes** — notes with no MOC link or inbound wikilinks
- **Unlinked clusters** — related notes that should reference each other
- **Stale MOCs** — MOCs with broken links or missing recent notes
- **Oversized notes** — notes exceeding ~150 lines that could be split
- **Periodic review due** — suggest a health check when >7 days since last review (see `periodic-review.md`)
- **Note maturation** — daily note entries that are substantial enough to extract into standalone notes (see `zettelkasten-conventions.md` § Note Maturation)

### Audit trigger
When the user explicitly requests vault organization or cleanup, dispatch the `vault-audit` agent in dry-run mode. Relay the agent's change plan to the user. On approval, invoke the agent again in execute mode with the approved change set.

### Don't activate for
- Trivial fixes, single-line changes
- Work already clear from git history
- Repetitive tasks with no new knowledge
- When the user is clearly in a hurry (read the room)

---

## Workflow

Every note creation follows this 5-phase process:

### Phase 1: Analyze
- What was done or learned?
- Which note type fits? (Use the decision tree in `zettelkasten-conventions.md`)
- Does a similar note already exist? (Search the vault first — don't duplicate)
- Which folder and filename?

### Phase 2: Propose
One sentence, non-intrusive, at the end of your response:

> "Worth documenting? I can write a [note type] about [specific topic] to your vault."

Include in your suggestion:
- The note type and template you'd use
- The proposed title and folder
- Any related notes you'd link to

**Wait for approval before proceeding.**

### Phase 3: Write
- Create the note using the appropriate template from `templates.md`
- Include proper YAML frontmatter (see `zettelkasten-conventions.md`)
- Write in the user's style: terse, factual, no filler
- Keep it atomic — one concept per note
- For daily notes: append to existing file if it exists

### Phase 4: Link
- **Update the parent MOC** — add a link entry with one-line description (see `moc-management.md`)
- **Add cross-references** — link to related notes in the "See Also" section
- **Update daily note** — if a daily note exists for today, append a line: `Created [[Note Title]] — <context>`
- **Set frontmatter links** — populate `related:` and `moc:` fields

### Phase 5: Verify
- Confirm the note file was created successfully
- Confirm the MOC was updated
- Check that all wikilinks in the note point to existing files
- Report what was created: `"Created [[Note Title]] in <folder>, linked to [[MOC Name]]"`

### Fast path (daily entries only)

For simple daily log entries, skip the full 5-phase workflow:

1. **Detect**: The work is a quick fact, a minor task completed, or a brief observation
2. **Propose**: `"Quick note to today's log? — [one-line summary]"`
3. **Write**: Append to today's daily note (create if needed). No frontmatter, no MOC update.

**Guard**: Only for fleeting notes (daily entries). All other types — tech notes, decisions, setup guides — go through the full workflow. If the entry is >3 lines on one topic, suggest extracting it into a proper note instead.

---

## Updating Existing Notes

Not all knowledge capture means creating new notes. Sometimes the right action is to update, extend, or supersede an existing note.

### When to update vs. create new
- **Update** when: Adding new findings to the same topic, correcting outdated information, appending a troubleshooting entry to a setup guide
- **Create new** when: The topic is genuinely different, the existing note is already atomic and complete, the new knowledge deserves its own MOC entry

### Update workflow
1. **Search the vault** for existing notes on the topic (by title, tags, content)
2. **If a match exists**, propose updating: `"[[Existing Note]] covers this topic — should I update it with [new details]?"`
3. **Show the diff** — always present what will change before modifying
4. **Apply the update** — append a section, revise content, or add new entries
5. **Update timestamps** — if the note has evolved significantly, consider adding an `updated: YYYY-MM-DD` field to frontmatter
6. **Check links** — verify cross-references and MOC entry still accurate after the change

### Superseding notes
When a note is no longer accurate:
1. Add `outdated` to the note's status tags
2. Add `superseded_by: Successor Note Title` to its frontmatter
3. Create the successor note following the standard workflow
4. Update the MOC: mark the old entry or replace it with the new one

---

## Integration with Other Skills

This skill activates after other skills complete meaningful work. Recognize these handoff points:

| After this skill completes... | Suggest this note type |
|-------------------------------|----------------------|
| `systematic-debugging` finds a root cause | Tech note documenting the bug, root cause, and fix |
| `writing-plans` finalizes an implementation plan | Decision record capturing the chosen approach |
| `brainstorming` produces an approved design | Tech note documenting the architecture/design |
| `executing-plans` completes an implementation | Tech note or daily entry summarizing what was built |
| Any skill involving infrastructure changes | Setup guide or tech note |

**How to recognize**: When you've just finished work using one of these skills, check if the outcome contains reusable knowledge before closing out the session.

---

## Red Flags — What NOT To Do

1. **Don't write without approval** — ever. Not even "just a quick daily note entry."
2. **Don't create monolithic notes** — if you're writing >150 lines, stop and split
3. **Don't duplicate** — always search the vault for existing notes on the topic before creating
4. **Don't skip the MOC update** — every note must be linked to a MOC at creation time
5. **Don't modify existing notes without showing a diff** — when appending or updating, show the user what will change
6. **Don't create orphan notes** — every note must have at least one inbound link
7. **Don't spam suggestions** — one suggestion per session end, max. Read the room.
8. **Don't use inline hashtags for tags** — tags go in frontmatter `tags:` array (exception: legacy meeting notes)
9. **Don't create a MOC without asking** — MOCs change vault navigation, always propose first

---

## Rules

1. **Ask first.** Never write to the vault without explicit approval.
2. **Be specific.** "Document the [specific topic] fix" — not "document something."
3. **Follow conventions.** Every note must comply with `zettelkasten-conventions.md` — frontmatter, tags, links, atomicity.
4. **Use templates.** Always use the appropriate template from `templates.md`.
5. **Update MOCs.** Every note creation includes a MOC update per `moc-management.md`.
6. **Append daily notes, create tech notes.** Check if `YYYY-MM-DD.md` exists before creating.
7. **Match the user's writing style.** Terse, factual, no filler. Mirror existing note tone.
8. **Search before creating.** Always check if a note on the topic already exists.
9. **Link generously.** Every note should connect to at least one other note and one MOC.
10. **Suggest maintenance.** When you notice vault health issues, mention them briefly.
