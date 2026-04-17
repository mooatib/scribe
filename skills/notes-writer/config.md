# Configuration

How to configure the notes-writer skill for your vault.

---

## Vault Path (Required)

The skill requires the path to your zettelkasten vault. Provide it via:

### Environment Variable (Recommended)

Set `$NOTES_WRITER_VAULT` in your shell:

```bash
export NOTES_WRITER_VAULT="/path/to/your/vault"
```

Add to `~/.bashrc`, `~/.zshrc`, or equivalent to make it persistent across sessions.

### Configuration File Override

If both exist, the config file takes precedence:

```yaml
vault_path: /alternative/path/to/vault
```

---

## Configuration File (Optional)

Create `~/.config/notes-writer/config.yaml` to customize:

- **Folder paths** — map role names (daily, tech, MOC, etc.) to actual folder paths in your vault
- **Tag taxonomy** — define your domain and type tags instead of using defaults
- **Other settings** — future extensions

### Schema

```yaml
# Optional: override vault path (env var if not set)
vault_path: /path/to/vault

# Map conceptual folder roles to actual paths (relative to vault_path)
# All paths are optional; missing folders are discovered or user is asked
folders:
  daily:       "Daily notes"        # Fleeting notes, daily log
  meetings:    "Meeting notes"      # Meeting captures
  tech:        "Tech notes"         # Permanent & literature notes
  moc:         "MOCs"               # Maps of Content (index)
  cheatsheets: "Cheatsheets"        # Reference notes
  projects:    "Projects"           # Project documentation
  todos:       "To-dos"             # Task lists

# Define your domain and type tags
# Domain tags = what area/product/topic (work, personal, project-x, etc.)
# Type tags = what kind of knowledge (architecture, debugging, decision, etc.)
tags:
  domains:     [work, personal]
  types:       [architecture, debugging, decision, setup, performance, process, api]
```

### Resolution Order

1. **Config file** — if `~/.config/notes-writer/config.yaml` exists, use it
2. **Environment variable** — if `$NOTES_WRITER_VAULT` is set, use it for vault path
3. **Discovery** — on first use, the skill scans your vault root for folders and asks for missing mappings
4. **Interactive** — if vault path is not found anywhere, the skill asks the user

### Folder Discovery

If a folder role is not configured and the folder doesn't exist:

- The skill lists folders in your vault root
- If exactly one folder matches the expected name (case-insensitive), it auto-maps
- If multiple or no matches, the skill asks the user to clarify

Example: If you have a folder named `Daily` and the skill looks for `daily` folder, it will auto-map to `Daily`.

### Evolving the Configuration

You can update `config.yaml` at any time:

- **Add new domain tags** as you capture notes about new areas
- **Change folder paths** if you reorganize your vault (update all notes' `moc:` fields or rerun vault-audit)
- **Rename type tags** (manual: update all notes using the old tag, or use vault-audit)

---

## Example Configurations

### Minimal (Flat Vault)

For a vault with all notes in one folder:

```yaml
vault_path: ~/notes
folders:
  moc: "."          # Root folder is the MOC folder
  tech: "."         # All notes in root
  daily: "."
```

### Organized (Default-like)

For a vault with separate folder structure:

```yaml
vault_path: ~/my-obsidian-vault
folders:
  daily:       "Daily notes"
  meetings:    "Meetings"
  tech:        "Technical"
  moc:         "Index"
  cheatsheets: "Reference"
  projects:    "Projects"
  todos:       "Tasks"
tags:
  domains:     [work, personal, hobby]
  types:       [architecture, debugging, decision, setup]
```

### Multi-Domain (Work + Personal)

Separate domain MOCs:

```yaml
vault_path: ~/vault
folders:
  daily:       "Daily"
  tech:        "Notes"
  moc:         "MOCs"
tags:
  domains:     [work, personal, infrastructure]
```

---

## Troubleshooting

**Issue**: "Vault path not found"
- **Fix**: Check that `$NOTES_WRITER_VAULT` is exported in your current shell session (`echo $NOTES_WRITER_VAULT`)
- **Fix**: Ensure `~/.config/notes-writer/config.yaml` exists if you're using a config file

**Issue**: "Folder not found" for a configured folder
- **Fix**: Verify the folder path in config.yaml is correct relative to `vault_path`
- **Fix**: Re-run the skill to trigger interactive discovery if the folder was created after initial setup

**Issue**: Missing domain or type tags in suggestions
- **Fix**: Add them to `tags.domains` or `tags.types` in config.yaml
- **Fix**: Or let the skill build tags organically as you create notes (tags are proposed when capturing)
