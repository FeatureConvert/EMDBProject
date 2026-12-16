# EMDB Deposition (EMDBProject): handoff

Agent instructions for any AI tool are in AGENTS.md.

- Goal: Claude Skill that automates EMDB map and EMPIAR deposition to wwPDB with the official `onedep_lib` and `empiar-depositor` (no browser automation).
- Done: roadmap items 2 (other experiment types), 3 (read-only `emdb_lookup.py`), 4 (MRC header sniff), 5 (JSON Schema, ORCID/email checks) implemented; item 1 (composite maps) partial: `related_emdb` field and web-UI linking reminders; `emdb-deposition-v2-beta` question-driven skill added; `cmd_status` fix merged.
- Blocked upstream: automated cross-referencing of composite-map entries (onedep_lib has no such API). See ROADMAP.md.
- Next step: none scheduled. A held PR from cloud-agent work awaits maintainer review. Consider rotating the EMPIAR token if it was ever printed in a submit output.
- Failing check: none known.
- Key files: README.md, AGENTS.md, ROADMAP.md, CHANGELOG.md, `.claude/skills/emdb-deposition/scripts/`.
- Running jobs: none.
