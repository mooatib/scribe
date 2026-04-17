# Detection Rules & Thresholds

Shared detection rules for vault audits and periodic reviews. Both `agents/vault-audit.md` and `periodic-review.md` reference these definitions to maintain consistency.

---

## Orphan Definition

**Orphan note**: A note that has NO inbound wikilinks from any MOC or other note AND is missing the `moc:` frontmatter field.

**Detection**:
1. Extract `moc:` field from note frontmatter (if missing, note is candidate)
2. Search vault for inbound `[[Note Title]]` references pointing to this note
3. If zero inbound links AND no `moc:` field → flag as orphan

---

## Oversized Threshold

**Oversized note**: Any note exceeding **150 lines** (excluding frontmatter/metadata, counting only content lines).

**Exceptions**: 
- MOCs (Maps of Content) — no line limit
- Cheatsheets — no line limit
- Daily notes — no line limit

**Detection**:
- `wc -l <file>` ≥ 150 → flag for review
- Review for splitting opportunities (see `agents/vault-audit.md` Phase 3)

---

## Empty Threshold

**Empty note**: Note with fewer than **3 non-frontmatter content lines**.

**Detection**:
1. Parse frontmatter block (YAML between `---` delimiters)
2. Count remaining lines
3. If ≤ 2 → flag as empty
4. Daily notes: likely placeholders, candidates for deletion

---

## Frontmatter Validation Rules

All notes EXCEPT daily fleeting notes must include required frontmatter fields per type. Reference `zettelkasten-conventions.md` § Note Structure (lines 42-66) for full definitions.

**Minimum required fields** by type:

| Type | Required Fields |
|------|-----------------|
| Fleeting (non-daily) | `type`, `created` |
| Literature | `type`, `created`, `source` |
| Permanent | `type`, `created`, `tags`, `moc` |
| Meeting | `type`, `created`, `attendees` |
| Cheatsheet | `type`, `created` |
| Setup Guide | `type`, `created`, `tool` |

---

## Naming Convention Checks

### Daily Notes
- **Format**: `YYYY-MM-DD.md`
- **Invalid**: `DD-MM-YYYY.md`, `YYYY/MM/DD.md`, other variants
- **Action**: Rename to ISO 8601 format

### Meeting Notes  
- **Format**: `YYYY-MM-DD <type>.md` (e.g., `2026-04-15 1-1.md`)
- **Invalid**: `DD-MM-YYYY <type>.md` or other date orders
- **Action**: Rename to match format

### Regular Notes
- **Format**: Title case with dashes or spaces, no special file chars
- **Invalid**: Leading/trailing spaces, double spaces, non-ASCII
- **Action**: Normalize to title case

---

## Stale MOC Definition

**Stale MOC**: A Map of Content that has ANY of:
1. One or more broken `[[wikilinks]]` (point to non-existent notes)
2. No update to its modification date in >30 days

**Detection**:
- Scan MOC content for `[[links]]` that don't resolve
- Check file modification timestamp: `stat <file> | grep Modify`
- If either condition met → flag for review

---

## Reference

- Detailed note structure: `zettelkasten-conventions.md`
- MOC management: `moc-management.md`
- Atomicity and note sizing: `zettelkasten-conventions.md` § Atomicity
