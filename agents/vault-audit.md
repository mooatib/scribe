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
2. **Categorize** into three types: `log` (daily/), `knowledge` (knowledge/), `project` (projects/). Files in other folders: classify by content or flag as unclassified.
3. **Flag issues**:
   - Empty files (<3 content lines) → deletion candidates
   - Oversized `knowledge` notes (>150 lines) → split candidates
   - Missing frontmatter → normalization needed
   - Inconsistent naming (not lowercase-kebab-case) → rename needed
   - Orphan `knowledge` notes (0 incoming links, >7 days old) → linking needed
   - Wrong folder for type → relocation needed

**Output format**:
```
Vault Inventory — <date>
Total files: N
By type: log (N), knowledge (N), project (N), unclassified (N)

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
1. Add frontmatter to notes that lack it (infer type, date, tags)
2. Rename files with inconsistent naming (e.g., uppercase or spaces → lowercase-kebab-case)
3. List empty notes as deletion candidates
4. Propose folder relocations for misplaced notes

**Output**: Structured YAML block:
```yaml
phase_2_changes:
  - file: "path/to/note.md"
    action: add_frontmatter
    frontmatter:
      type: knowledge
      date: 2026-04-15
      tags: [tech, api]
  - file: "path/to/old-name.md"
    action: rename
    new_name: "connection-pool-sizing.md"
  - file: "path/to/empty.md"
    action: suggest_delete
    reason: "empty note (<3 content lines)"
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

### Phase 4: Link Candidates (Dry-Run, Suggest-Only)

Surface MOC and cross-link candidates. **Do not auto-apply.** The user decides what to connect.

**Planned output**:
1. MOC creation candidates (only when ≥3 notes share a theme and no MOC exists)
2. Cross-link candidates (strong conceptual overlap — shared mechanism, not just keyword)
3. Notes that appear orphaned but have a natural MOC home

**Output** (candidates only — nothing is committed until user approves individual items):
```yaml
phase_4_candidates:
  moc_candidates:
    - theme: "<theme name>"
      notes: ["[[Note A]]", "[[Note B]]", "[[Note C]]"]
      suggested_moc: "<moc-folder>/<Theme MOC>.md"
  cross_link_candidates:
    - from: "<note A>"
      to: "<note B>"
      reason: "<one-line explanation of overlap>"
  orphan_homes:
    - note: "<orphan note>"
      suggested_moc: "<existing MOC>"
```

**Execute mode applies only items the user explicitly approved** (by including them in the changes block). Items not in the approved changes block are skipped.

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
  Orphans: (depends on approved Phase 4 candidates)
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
4. **Phase 4 execution** — apply only the MOC creations and cross-links that the user explicitly included in the approved changes block; skip all others
5. **Phase 5 verification** — final orphan/link/frontmatter check
6. **MANIFEST.md refresh** — generate/update `MANIFEST.md` at vault root with current folder roles, MOC index (name + note count), last-10 notes by date, and stats (total notes, orphan count, oldest stale MOC)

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
  Orphans: N (N link candidates not applied)
  Broken links: N
  Frontmatter coverage: N%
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
- **References**: `skills/notes-writer/config.md` for vault path resolution
