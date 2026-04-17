---
name: vault-audit
description: Run a structured cleanup audit of a markdown-based zettelkasten vault (path from $NOTES_WRITER_VAULT env var or config.yaml). Use when user explicitly requests vault audit, vault cleanup, or vault organization. Two-mode operation: dry-run (scan + report) and execute (apply approved changes).
---

# Vault Audit Agent

A one-time process to bring existing vault notes in line with zettelkasten conventions. Runs in two modes: **dry-run** (read-only scan with change proposal) and **execute** (apply approved changes).

---

## Mode Selection

The agent detects operation mode from input:

- **Default (dry-run)**: Scans vault, reports issues, and proposes changes without modifying files
- **Execute mode**: Requires a `changes:` list from a prior dry-run output; applies only those approved changes

---

## Dry-Run Mode (Read-Only)

Scan vault and report findings without modifications.

### Phase 1: Inventory

Scan all markdown files and produce a status report.

**Actions**:
1. **List all files** with path, line count, detected type
2. **Categorize** using note type definitions from `zettelkasten-conventions.md`
3. **Flag issues** per `detection-rules.md`:
   - Empty files (<3 content lines) → deletion candidates
   - Oversized files (>150 lines) → split candidates
   - Missing frontmatter → normalization needed
   - Inconsistent naming → rename needed
   - Orphan notes → linking needed
   - Wrong folder for type → relocation needed

**Output format**:
```
Vault Inventory — <date>
Total files: N
By type: Fleeting (N), Literature (N), Permanent (N), Meeting (N), ...

Issues found:
  - N empty files: [list]
  - N oversized: [list with line counts]
  - N missing frontmatter: [list]
  - N naming inconsistencies: [list]
  - N orphans: [list]
  - N misfoldered: [list]
```

### Phase 2: Normalize (Dry-Run)

Propose metadata and naming standardizations.

**Planned changes**:
1. Add frontmatter to notes that lack it (infer type, created date, tags)
2. Rename files with inconsistent naming (e.g., `DD-MM-YYYY` → `YYYY-MM-DD`)
3. List empty daily notes as deletion candidates
4. Propose folder relocations for misplaced notes

**Output**: Structured YAML block:
```yaml
phase_2_changes:
  - file: "path/to/note.md"
    action: add_frontmatter
    frontmatter:
      type: meeting
      created: 2026-04-15
      tags: [tech, api]
  - file: "path/to/old-name.md"
    action: rename
    new_name: "2026-04-15 1-1.md"
  - file: "path/to/empty.md"
    action: suggest_delete
    reason: "empty daily note"
```

### Phase 3: Atomize (Dry-Run)

Propose splits for oversized notes.

**Planned changes**:
1. Review each oversized note (>150 lines)
2. Identify distinct sections/topics
3. Suggest split plan: which content extracts where, which stays as MOC

**Output**:
```yaml
phase_3_changes:
  - file: "<tech-notes-folder>/<Example Note>.md"
    action: split
    keep_as: "MOC"
    extracts:
      - title: "<Sub-topic A>"
        lines: "45-120"
      - title: "<Sub-topic B>"
        lines: "201-280"
```

### Phase 4: Link (Dry-Run)

Propose MOC creation and cross-references.

**Planned changes**:
1. Propose initial MOC structure (root Home.md + domain MOCs)
2. Suggest MOC entries and linking for all notes
3. Propose wikilink additions based on content mentions
4. Suggest "See Also" sections

**Output**:
```yaml
phase_4_changes:
  - file: "<moc-folder>/<Domain MOC>.md"
    action: create
    content: "[MOC structure draft]"
  - file: "<tech-notes-folder>/<Example Note>.md"
    action: add_links
    moc_parent: "<Domain MOC>"
    wikilinks:
      - "[[<Related Topic>]]"
      - "[[<Related Topic 2>]]"
```

### Phase 5: Verify (Dry-Run)

Confirm all issues are resolved in the proposed changes.

**Output**:
```
Vault Audit Summary (dry-run)

Before state:
  Files: N
  With frontmatter: M
  Orphans: O
  MOCs: 0

Proposed changes:
  Normalizations: N
  Splits: N
  New MOCs: N
  Cross-references added: N

After state (if approved):
  Files: (N ± splits)
  With frontmatter: M+X
  Orphans: 0
  MOCs: N
  Avg note size: X → Y lines

Ready to execute? Approve changes block below:

---CHANGES-BLOCK-START---
[Full YAML of all changes from phases 1-4, machine-parseable]
---CHANGES-BLOCK-END---
```

---

## Execute Mode (Write)

Apply a set of approved changes from a prior dry-run.

**Input**: User provides a `changes:` block (YAML from dry-run output).

**Actions** (in order):
1. **Parse changes block** — validate format and extract all operations
2. **Phase 2 execution** — apply frontmatter additions, renames, empty deletions
3. **Phase 3 execution** — split oversized notes, create extracted notes, update originals with wikilinks
4. **Phase 4 execution** — create MOCs, populate with links, update all note `moc:` fields
5. **Phase 5 verification** — final orphan/link/frontmatter check

**Idempotency rules**:
- If a rename target already exists, skip that rename
- If frontmatter field already present, skip that addition
- If a note already appears in a MOC, skip that entry
- Report all skipped operations

**Output**: 
```
Vault Audit Execution — <date>

Applied changes:
  Frontmatter additions: N
  Files renamed: N
  Files deleted: N
  Notes split: N
  New MOCs created: N
  Cross-references added: N

Skipped (already applied):
  [list of skipped operations with reasons]

Errors:
  [any file not found, permission issues, etc.]

Final state:
  Files: N
  Orphans: 0
  Broken links: 0
  Frontmatter coverage: 100%

Status: ✅ Vault is zettelkasten-compliant
```

---

## Rules

1. **Dry-run mode**: Read-only. Never write files, never delete content.
2. **Preserve content**: Audit reorganizes; never deletes without explicit approval in changes block.
3. **Batch operations**: Collect all changes per phase before outputting the proposal.
4. **Idempotent**: Applying the same changes block twice is safe (second run skips already-applied changes).
5. **Resumable**: If interrupted, user can re-invoke in execute mode with same changes block.
6. **Fail gracefully**: Report per-file errors, don't abort entire run.

---

## Scope & Boundaries

- **In scope**: Read/write vault files (path from `$NOTES_WRITER_VAULT` env var or config.yaml)
- **Out of scope**: Repo files, editor config, templates folder
- **References**: 
  - Load `skills/notes-writer/zettelkasten-conventions.md` at runtime
  - Load `skills/notes-writer/moc-management.md` at runtime
  - Load `skills/notes-writer/detection-rules.md` at runtime
  - Load `skills/notes-writer/templates.md` for note structure examples
