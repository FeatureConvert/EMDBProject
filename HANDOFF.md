# EMDB Deposition (EMDBProject): handoff

- Goal: Claude Skill that automates EMDB map and EMPIAR deposition to wwPDB with the official `onedep_lib` and `empiar-depositor` (no browser automation).
- Done: roadmap items 2 (other experiment types), 3 (read-only `emdb_lookup.py`), 4 (MRC header sniff), 5 (JSON Schema, ORCID/email checks) implemented; item 1 (composite maps) partial: `related_emdb` field and web-UI linking reminders; `emdb-deposition-v2-beta` question-driven skill added; `cmd_status` fix merged.
- Blocked upstream: automated cross-referencing of composite-map entries (onedep_lib has no such API). See ROADMAP.md.
- Next step: none scheduled. Held PR from Duet cloud work (PR 6) awaits Robert's review; consider rotating the EMPIAR token (it was printed once in a submit output).
- Failing check: none known.
- Key files: README.md, ROADMAP.md, CHANGELOG.md, `.claude/skills/emdb-deposition/scripts/`.
- Running jobs: none.

## Repository cleanup, 16 Dec 2026
Goal: one clean main branch with code available from GitHub.
Done: reconciled prepared instructions and preserved original branch tips in archive tags.
Reconciled gpt-prep instructions and ignore rules; application/skill Python code is unchanged. No deposition, credential or submission action was performed.
Recovery: docs/REPOSITORY_ARCHIVE_2026-12-16.md.
Validation: Both offline mocked suites passed: 198 tests each. Runtime source unchanged. Independent Opus housekeeping review completed; preservation findings checked against native Git refs.
Next: resume prior feature work only as authorized. Canonical branch and archive tags are pushed and verified by the cleanup finalizer.
Running jobs: none started by this cleanup. Ignored logs: .cleanup-logs/.
