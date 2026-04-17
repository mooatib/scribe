# notes-writer

A personal knowledge management system for Obsidian using zettelkasten principles. Includes a Claude Code skill for note capture and maintenance, plus a vault-audit agent for structured cleanup.

## Installation

### Claude Code

Symlink the skill and agent into your Claude Code discovery paths:

```bash
# Symlink skill (edits propagate from repo to Claude Code)
ln -s "$PWD/skills/notes-writer" ~/.claude/skills/notes-writer

# Symlink agent
ln -s "$PWD/agents/vault-audit.md" ~/.claude/agents/vault-audit.md
```

This allows edits to the repo files to immediately reflect in Claude Code without needing to copy or reinstall.

### Vault Path

The skill expects your Obsidian vault at `/home/dib/obsidian-vault/`. If your vault is elsewhere, edit:
- `skills/notes-writer/SKILL.md` (line 37: `**Base path**`)
- `skills/notes-writer/detection-rules.md` (scope section)
- `agents/vault-audit.md` (scope section)

## Repository Structure

```
notes-writer/
├── README.md              # Install instructions
├── skills/
│   └── notes-writer/
│       ├── SKILL.md       # Main skill definition & workflows
│       ├── zettelkasten-conventions.md
│       ├── templates.md
│       ├── moc-management.md
│       ├── periodic-review.md
│       ├── detection-rules.md  # Shared detection thresholds
│       └── examples/
└── agents/
    └── vault-audit.md     # Structured vault cleanup agent (dry-run + execute)
```

## Usage

### Capture Notes (Skill)

The skill activates after meaningful work to suggest capturing knowledge to your vault. Request a note capture at any time:

> "Worth documenting? I can write a tech note about X to your vault."

### Vault Audits (Agent)

Run a structured audit of your entire vault:

> "Audit my vault" or "Clean up my vault organization"

The agent operates in two modes:
1. **Dry-run** (default): Scans read-only and proposes a change plan
2. **Execute**: Applies approved changes from the dry-run

### Periodic Reviews (Skill)

Get a quick health check of vault hygiene:

> "Run a vault health check"

Checks for orphan notes, oversized notes, stale MOCs, and tag health without modifying anything.

## Key Concepts

### Zettelkasten Principles
- Notes are **atomic** (one idea per note)
- Notes are **linked** (every note connects to at least one other)
- Notes have **context** (filed in appropriate folder, tagged, linked to MOC)

### Note Types
- **Fleeting**: Daily logs and quick captures (append to daily files)
- **Literature**: Notes from external sources with citations
- **Permanent**: Stable, reusable knowledge with self-contained explanations
- **Meeting**: Structured captures from meetings with attendees and decisions
- **Cheatsheet**: Reference material and command lists
- **Setup Guide**: Step-by-step guides for tools and systems

### Detection Thresholds
All shared detection rules (orphan definitions, oversizing thresholds, frontmatter validation) are in `skills/notes-writer/detection-rules.md` to prevent drift between the skill and agent.

## Configuration

No configuration needed beyond the vault path. The system uses:
- **Vault base**: `/home/dib/obsidian-vault/`
- **Language**: English only
- **Note naming**: ISO 8601 dates (`YYYY-MM-DD`)

## Files

- `SKILL.md` — Main skill with capture, maintenance, and audit workflows
- `zettelkasten-conventions.md` — Complete definition of note types, structure, and conventions
- `templates.md` — Templates for all note types with examples
- `moc-management.md` — How to create and manage Maps of Content
- `periodic-review.md` — Weekly health check workflow (lightweight audit)
- `detection-rules.md` — Shared detection thresholds for both skill and agent
- `vault-audit.md` (in agents/) — Full vault restructuring agent with dry-run and execute modes
- `examples/` — Sample notes demonstrating conventions in practice
