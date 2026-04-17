# MOC Management

How the skill creates, updates, and maintains Maps of Content in the vault.

---

## Initial MOC Structure

The `000 Index/` folder serves as the vault's navigation hub. These MOCs should exist:

| MOC File | Covers | Links to |
|----------|--------|----------|
| `Home.md` | Root index — entry point to the vault | All domain MOCs below |
| `Rumo.md` | Rumo recommendation platform | Tech notes, setup guides, decisions in `130 Tech notes/Rumo/` |
| `SpideoCentral.md` | Search platform | Notes in `130 Tech notes/SpideoCentral/` |
| `Infrastructure.md` | K8s, AWS, CI/CD, Terraform | Infrastructure-related tech notes |
| `Projects.md` | Active project tracking | Notes in `800 Projects/` |
| `Meetings.md` | Meeting log | Notes in `120 Meeting notes/` |

### Home MOC structure

```markdown
---
type: moc
created: YYYY-MM-DD
tags: []
---

# Home

Welcome to the vault. This is the root index.

## Domains
- [[Rumo]] — Content recommendation platform
- [[SpideoCentral]] — Search & scoring platform
- [[Infrastructure]] — Kubernetes, AWS, CI/CD

## Work
- [[Projects]] — Active project documentation
- [[Meetings]] — Meeting notes log

## Reference
- Browse `300 Cheatsheets/` for command references
- Browse `200 To-dos/` for task lists
```

---

## When to Create a New MOC

Create a new MOC when:
1. A **new domain** emerges (e.g., a new product, a new technology area)
2. A **sub-topic cluster** within an existing MOC grows beyond ~10 notes and deserves its own index
3. The user explicitly requests organization of a topic area

Do NOT create a MOC for:
- Fewer than 3 notes on a topic — use the parent MOC's "Unsorted" section instead
- Temporary or ephemeral groupings

---

## Update Workflow

### When creating a new note

1. **Identify the parent MOC** from the note's domain tag and folder location
2. **Read the MOC** to find the right sub-topic section
3. **Append the link** with a one-line description:
   ```markdown
   - [[New Note Title]] — <one-line description>
   ```
4. **If no sub-topic fits**, add to the "Unsorted" section
5. **Set the note's `moc:` frontmatter** to point back to this MOC

### When modifying an existing note

- If the note's title changes → update the link in its MOC
- If the note's topic shifts → move the link to the correct MOC/section
- If the note is deleted → remove the link from its MOC

### When splitting a large note

1. Create the new atomic notes
2. Add each to the appropriate MOC section
3. Remove the original monolithic note's link if it no longer exists
4. If the split produces 3+ notes on a sub-topic, consider creating a dedicated sub-section in the MOC

---

## MOC Maintenance Triggers

The skill should detect and suggest these maintenance actions:

### Orphan detection
- **Trigger**: When scanning the vault or after creating notes, check for notes with no `moc:` frontmatter or no inbound links from any MOC
- **Action**: Suggest adding the orphan to an appropriate MOC
- **Message**: `"Found [[Note Title]] with no MOC link — should I add it to [[Rumo]] under <sub-topic>?"`

### Unsorted overflow
- **Trigger**: A MOC's "Unsorted" section has more than 5 entries
- **Action**: Suggest creating a new sub-topic section or redistributing
- **Message**: `"[[Rumo]] MOC has 7 unsorted notes — want me to organize them into sub-topics?"`

### Stale link detection
- **Trigger**: A MOC links to a note that no longer exists
- **Action**: Flag for removal or point to the replacement
- **Message**: `"[[Infrastructure]] links to [[Deleted Note]] which doesn't exist — should I remove it?"`

### MOC growth
- **Trigger**: A MOC exceeds ~50 entries
- **Action**: Suggest splitting into sub-MOCs
- **Message**: `"[[Rumo]] has 52 entries — want me to split it into [[Rumo - API]], [[Rumo - Infrastructure]], etc.?"`

### Periodic review
All of the above maintenance checks are also run during the weekly periodic review (see `periodic-review.md`). The review provides a structured, scheduled sweep rather than relying solely on ad-hoc detection during sessions.

---

## Rules

1. **Every note gets a MOC link** — no orphans allowed. The `moc:` frontmatter field and a corresponding entry in the MOC file must both exist.
2. **MOC updates happen at note creation time** — don't defer. When writing a note, update the MOC in the same operation.
3. **Ask before creating new MOCs** — creating a new MOC changes vault navigation. Always propose and get approval.
4. **Keep descriptions current** — if a note's scope changes, update its one-liner in the MOC.
5. **Home MOC links to MOCs, not individual notes** — keep the root index high-level.
