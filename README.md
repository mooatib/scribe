# notes-writer

A personal knowledge management system for markdown-based zettelkasten vaults (Obsidian, Logseq, Foam, or plain markdown). Includes a Claude Code skill for note capture and maintenance, plus a vault-audit agent for structured cleanup.

## Installation

### 1. Set Vault Path

Export your vault location as an environment variable (required):

```bash
export NOTES_WRITER_VAULT="/path/to/your/vault"
```

Add this to your shell profile (`.bashrc`, `.zshrc`, etc.) to make it persistent.

### 2. Symlink Skill and Agent

Symlink the skill and agent into your Claude Code discovery paths:

```bash
# Symlink skill (edits propagate from repo to Claude Code)
ln -s "$PWD/skills/notes-writer" ~/.claude/skills/notes-writer

# Symlink agent
ln -s "$PWD/agents/vault-audit.md" ~/.claude/agents/vault-audit.md
```

This allows edits to the repo files to immediately reflect in Claude Code without needing to copy or reinstall.

### 3. (Optional) Configure Custom Layout

Create `~/.config/notes-writer/config.yaml` to customize folder paths and taxonomy. See `skills/notes-writer/config.md` for the full schema. If no config file exists, the skill will discover your vault structure on first use.

## Repository Structure

```
notes-writer/
├── README.md              # Install instructions
├── skills/
│   └── notes-writer/
│       ├── SKILL.md       # Main skill definition & workflows
│       └── config.md      # Configuration guide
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

## Key Concepts

### Zettelkasten Principles
- Notes are **atomic** (one idea per note)
- Notes are **linked** (every note connects to at least one other)
- Notes have **context** (filed in appropriate folder, tagged, linked to MOC)

### Note Types
Three types only:
- **log**: Append-only daily entries (`daily/YYYY-MM-DD.md`)
- **knowledge**: Atomic evergreen notes, one concept, ≤150 lines (`knowledge/<slug>.md`)
- **project**: Scoped to one active project or initiative (`projects/<slug>.md`)

### Capture Workflow
Three phases: **Analyze** (identify type, find existing notes) → **Propose** (show filename + content; surface link/MOC suggestions as optional) → **Write** (execute only what's approved). Never skips a phase.

### Graph Maintenance
Suggest-only. The skill surfaces MOC and cross-link candidates; the user decides what to connect. No auto-linking or auto-MOC creation.

### MANIFEST.md
A session-cheap index at vault root (`MANIFEST.md`). Read at session start to get folder roles, MOC index, and recent notes without re-scanning. Refreshed after captures and audit runs.

## Configuration

### Required: Vault Path

Set `$NOTES_WRITER_VAULT` to your vault's absolute path (see Installation step 1).

### Optional: Custom Folder Layout and Taxonomy

Create `~/.config/notes-writer/config.yaml` to override defaults:

```yaml
vault_path: /path/to/vault              # Overrides $NOTES_WRITER_VAULT if set
folders:
  daily:       "Daily notes"            # Path relative to vault_path — log notes
  knowledge:   "Knowledge"              # Atomic evergreen notes
  projects:    "Projects"               # Project-scoped notes
  moc:         "MOCs"                   # Maps of Content (user-managed)
tags:
  domains:     [work, personal]         # Your domain tags
  types:       [architecture, debugging, decision, setup]
```

All fields are optional. The skill auto-discovers missing folders or asks for clarification on first use.

## Files

- `SKILL.md` — Main skill: capture workflow, graph maintenance, detection thresholds, templates
- `config.md` — Configuration guide for vault path and custom taxonomy
- `vault-audit.md` (in agents/) — Full vault restructuring agent with dry-run and execute modes
