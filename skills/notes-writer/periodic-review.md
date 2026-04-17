# Periodic Review

A lightweight weekly health check for vault hygiene. Unlike the full vault audit, this is quick, non-destructive, and report-only.

---

## When to Suggest

- **Time-based**: It's been more than 7 days since the last review
- **Session-based**: At the end of a long work session where multiple notes were created
- **On request**: User asks for a vault health check

Suggestion format:
> "It's been a while since the last vault review — want me to run a quick health check?"

---

## Checks

Run these 5 checks in order. Each produces a brief summary — no file modifications.

### 1. Orphan Detection
- Scan all non-daily notes per `detection-rules.md` § Orphan Definition
- Check that each note with a `moc:` field actually appears in that MOC file
- **Report**: List of orphan notes with suggested MOC placement

### 2. Stale Daily Notes
- Find daily note files with 0 or <3 lines of content
- Identify files created as placeholders that were never filled in
- **Report**: List of empty daily notes — candidates for deletion

### 3. Unlinked Recent Notes
- Find notes created in the last 7 days with no "See Also" section or outbound wikilinks
- These are notes that were created but never connected to the knowledge graph
- **Report**: List of isolated notes with suggested links based on content/tags

### 4. Tag Health
- List tags used only once — candidates for consolidation or removal
- Find notes with no tags in frontmatter per `detection-rules.md` § Frontmatter Validation Rules
- Check for tags not listed in the taxonomy (zettelkasten-conventions.md)
- **Report**: Tag summary with suggestions

### 5. Oversized Notes
- Find notes exceeding threshold per `detection-rules.md` § Oversized Threshold (excluding cheatsheets, MOCs, daily notes)
- These may have grown since last review and need splitting
- **Report**: List with line counts and content summary

---

## Output Format

```
Vault Health Check — <date>
Last review: <date or "never">

✅ Orphans: 0 (or ⚠️ N orphan notes found)
✅ Stale dailies: 0 (or ⚠️ N empty daily notes)
✅ Unlinked recent: 0 (or ⚠️ N notes from last 7 days have no outbound links)
✅ Tag health: all clean (or ⚠️ N single-use tags, M untagged notes)
✅ Oversized: 0 (or ⚠️ N notes over 150 lines)

Overall: ✅ Vault is healthy / ⚠️ N issues found
```

If issues are found, offer to fix them one category at a time:
> "Found 3 orphan notes and 2 oversized notes. Want me to start with the orphans?"

---

## After the Review

- Note the review date (mention it in the session so the skill can track recency)
- Address issues in priority order: orphans → unlinked → oversized → tags → stale dailies
- Each fix follows the normal approval workflow — show what will change, get confirmation

---

## Rules

1. **Report only** — the review itself never modifies files
2. **Quick** — should complete in under a minute for vaults with <200 notes
3. **Non-intrusive** — suggest at natural breakpoints, never interrupt active work
4. **Actionable** — every flagged issue comes with a concrete suggestion, not just a warning
5. **Skippable** — if the user declines, don't ask again for at least 7 days
