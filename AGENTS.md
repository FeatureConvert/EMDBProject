# AGENTS.md (EMDBProject)

Instructions for AI coding agents (Codex, Claude Code, others). Read README.md first.

## What this is
A Claude Code project skill that automates EMDB (cryo-EM map) and EMPIAR (raw image data)
deposition to wwPDB using the official `onedep_lib` and `empiar-depositor` Python libraries
(no browser automation). Independent third-party tooling, not affiliated with wwPDB or EMBL-EBI.

## Layout
- `.claude/skills/emdb-deposition/`: the main skill (`SKILL.md`, `requirements.txt`, `scripts/`, `references/`).
  Scripts: `auth_setup.py`, `em_deposit.py`, `empiar_deposit.py`, `list_depositions.py`,
  `emdb_lookup.py`, shared helpers in `common.py`, manifest JSON Schema `manifest.schema.json`.
- `.claude/skills/emdb-deposition-v2-beta/`: question-driven variant of the same skill (same script names).
  Keep behaviour fixes consistent across both when they apply to both.
- `README.md`, `ROADMAP.md`, `CHANGELOG.md`, `HANDOFF.md` (current state, keep under 60 lines).

## Build, run, test
- Python only inside a project venv (never `pip install` globally):
  `python3 -m venv .venv && .venv/bin/pip install -r .claude/skills/emdb-deposition/requirements.txt`
- Tests (mock both libraries; no network, no credentials):
  `.venv/bin/python3 -m pytest .claude/skills/emdb-deposition/scripts/tests/ -q`
  and the same path with `emdb-deposition-v2-beta` for the beta skill.
- Run scripts as `.venv/bin/python3 .claude/skills/emdb-deposition/scripts/<script>.py ...`.
- Order for a deposition: prepare, preview, dry-run, then submit (submit needs real credentials).

## Conventions
- Every script routes errors through `common.run_cli()` / `JsonArgumentParser` and prints JSON.
- Add or update a test with every behaviour change; never loosen a test to make it pass.
- Manifests are validated locally (JSON Schema, ORCID checksum, email, MRC header) before any network call.

## Gotchas
- Real `submit`/transfer is never to be run by an agent without explicit human approval in chat.
- `depositions/` (per-deposition state with real sample metadata) is gitignored; never commit it.
- Composite-map cross-referencing is blocked upstream (`onedep_lib` has no API); see ROADMAP.md.

## Safety
- This is a PUBLIC repository: never add personal information, tokens, ORCID/email values or local paths.
- Never read or print `.env`, `.p8`, `.pem`, key or token files. Tokens must not appear in logs or output.
- No `git push --force`; no history rewriting. Do not edit a running job's script; change a copy.
- Before destructive git commands, run `git status --porcelain` and save uncommitted work.
- Add dependencies only with the maintainer's approval; pin versions.

## Long jobs
None in this repo. If you add one: save progress about every 10%, run it detached
(`nohup caffeinate -i <cmd> > <ignored dir>/<name>.log 2>&1 &`), and record command, PID and log in HANDOFF.md.

Here: no new long jobs for repository housekeeping; ignored cleanup logs: `.cleanup-logs/`.
