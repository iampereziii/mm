See @AGENTS.md

## Claude-Specific

### Available Skills

- **`/arch-standards`** — enforce architectural patterns when adding commands, API modules, or reviewing structure
- **`magnolia-nodes-api-expert`** (auto-triggered) — expert knowledge for Magnolia CMS `website` workspace nodes and the Nodes REST API

### Behavioral Preferences

- Use plan mode for non-trivial refactors or new command additions
- For migration or schema logic changes, trace through the sequence diagram in `docs/code-level/sequence.mmd` before proposing edits
