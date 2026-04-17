# Note Templates

Reference for all note templates used in the vault. Each template includes required frontmatter and section structure. Match the user's writing style: terse, factual, no filler.

---

## Daily Note

**Folder**: `100 Notes/110 Daily notes/`  
**Filename**: `YYYY-MM-DD.md`  
**Behavior**: Append if file exists, create if not. No frontmatter.

```markdown
- <what was done / decided / discovered>
  - <sub-detail if needed>
  - Created [[New Note Title]] — <one-line context>
- <another entry>
```

Use `###` topic headers only when logging work on 3+ distinct topics in one day:

```markdown
### <Topic A>
- <entry>

### <Topic B>
- <entry>
```

### Rules
- No boilerplate headers or metadata — just the facts
- Default to bare bullets; add `###` sections only when needed for clarity
- Link to any notes created or significantly modified today
- Keep entries to one or two lines — detail goes in dedicated notes, not here

---

## Tech Note (Literature / Permanent)

**Folder**: `100 Notes/130 Tech notes/` (or subdomain subfolder)  
**Filename**: `<Descriptive Title>.md`

```markdown
---
type: literature | permanent
created: YYYY-MM-DD
tags: [<domain-tag>, <type-tag>]
related: [Related Note]
moc: Parent MOC
---

# <Title>

## Context
<Why this exists. What problem it solves. One to three sentences.>

## Key Details
<Core content: commands, configs, architecture, analysis, findings.>
<Use code blocks, tables, bullet points as appropriate.>

## See Also
- [[Related Note A]] — <one-line relevance>
- [[Related Note B]] — <one-line relevance>
```

### Rules
- One concept per note — split if covering multiple distinct topics
- Context section should let future-you understand why this note matters without reading other notes
- Code blocks should be copy-pasteable
- "See Also" replaces a formal References section — keep it to wikilinks with brief context

---

## Meeting Note

**Folder**: `100 Notes/120 Meeting notes/`  
**Filename**: `YYYY-MM-DD <Type>.md`

```markdown
---
type: meeting
created: YYYY-MM-DD
tags: [<domain-tag>]
related: [Related Note]
moc: Meetings
---

**Type**: <Grooming | 1-1 | Q&A | Workshop | Review>
**Attendees**: <names or team>
**Topics**: <comma-separated>

### <Topic 1>
- <discussion point>
- <decision made>

### <Topic 2>
- <discussion point>

### Action Items
- [ ] <task> — <owner>
- [ ] <task> — <owner>

See also: [[Work To-dos]]

### Follow-ups
- [[Linked note or future meeting]]
```

### Rules
- Always include Action Items section even if empty
- Link to relevant tech notes discussed
- Link to [[Work To-dos]] when action items are present
- Type field uses meeting category, not a hashtag (migration from old convention)

---

## Decision Record

**Folder**: `100 Notes/130 Tech notes/` (or project subfolder)  
**Filename**: `<Topic> - Decision.md`

```markdown
---
type: permanent
created: YYYY-MM-DD
tags: [<domain-tag>, decision]
related: [Related Note]
moc: Parent MOC
---

# <Topic> — Decision

## Context
<What situation or problem prompted this decision?>

## Options Considered
1. **<Option A>** — <pros/cons in one line>
2. **<Option B>** — <pros/cons in one line>

## Decision
<What was chosen and why. Be specific.>

## Consequences
- <What changes as a result>
- <What trade-offs were accepted>

## See Also
- [[Related Note]] — <context>
```

---

## Setup Guide

**Folder**: `100 Notes/130 Tech notes/` (or project subfolder)  
**Filename**: `<Service> - Setup.md`

```markdown
---
type: setup
created: YYYY-MM-DD
tags: [<domain-tag>, setup]
related: [Related Note]
moc: Parent MOC
---

# <Service/Tool> — Setup

## Prerequisites
- <required tools, versions, access>

## Installation
<step-by-step commands>

## Configuration
<env vars, config files, settings>

## Verification
<how to confirm it's working>

## Troubleshooting
<common issues and fixes>

## See Also
- [[Related Note]] — <context>
```

---

## MOC (Map of Content)

**Folder**: `000 Index/`  
**Filename**: `<Domain>.md`

```markdown
---
type: moc
created: YYYY-MM-DD
tags: [<domain-tag>]
---

# <Domain> — Map of Content

<One-sentence description of what this MOC covers.>

## <Sub-topic A>
- [[Note 1]] — <one-line description>
- [[Note 2]] — <one-line description>

## <Sub-topic B>
- [[Note 3]] — <one-line description>

## Unsorted
- [[Note 4]] — <one-line description>
```

### Rules
- Group notes by sub-topic using `##` headers
- Each link gets a one-line description (not just the link)
- Keep an "Unsorted" section for newly added notes that don't fit a sub-topic yet
- When "Unsorted" grows beyond 5 entries, create a new sub-topic or redistribute

---

## Project Note

**Folder**: `800 Projects/<project>/`  
**Filename**: `<Topic>.md`

```markdown
---
type: project
created: YYYY-MM-DD
tags: [<domain-tag>, <type-tag>]
related: [Related Note]
moc: Projects
---

# <Title>

## Goal
<What this project/task aims to achieve.>

## Current State
<Where things stand. Updated as progress is made.>

## Key Decisions
- [[Decision Note]] — <summary>

## Notes
<Working notes, findings, blockers.>

## See Also
- [[Related Note]] — <context>
```

---

## Cheatsheet (Reference Note)

**Folder**: `300 Cheatsheets/`  
**Filename**: `<Tool>.md`

```markdown
---
type: reference
created: YYYY-MM-DD
tags: [tooling]
moc: Home
---

# <Tool> — Cheatsheet

## <Category>
| Command | Description |
|---------|-------------|
| `<cmd>` | <what it does> |

## <Another Category>
| Command | Description |
|---------|-------------|
| `<cmd>` | <what it does> |
```

### Rules
- Cheatsheets are living documents — append new entries as learned
- Use tables for command references
- No size limit — reference docs grow naturally
