# AGENTS.md

Canonical instructions for every coding agent working in this repository (Codex, OpenCode, Claude Code, Gemini CLI, Antigravity, Cursor, Grok Build, Grok Bot, and others).
`CLAUDE.md`, `GEMINI.md`, `.cursor/rules/build-standard.mdc`, and `llms.txt` only point here. Edit this file, never the pointers.
This repository targets Build Standard for LLMs v1.2.0.

## Project

- Name: Art Provenance Vault (`art-provenance-vault`)
- Purpose: Tamper-evident provenance manifests, Merkle anchoring, and git-backed ledger PoC for AI-assisted artwork.
- Maintainer: Alexander Stephen Donahue (Independent Researcher, Spokane, WA, USA; ORCID `0009-0006-8168-9648`; `0_0@0thernes.art`)
- Manifest: [repo.yaml](repo.yaml)
- Version: [VERSION](VERSION) (`0.1.3`, matching [CHANGELOG.md](CHANGELOG.md) and [CITATION.cff](CITATION.cff))
- Stack: Python 3.10+ standard library (`hashlib`, `json`, `argparse`, `subprocess`, `logging`), git, JSON Schema draft 2020-12 (`schemas/manifest.schema.json`); dev/CI tools: `pytest`, `ruff`, `jsonschema`.
- Layout:
  - `src/`: PoC CLI (`provenance.py`), RFC 6962-style Merkle tree (`merkle.py`), structured NDJSON logger (`logging_config.py`)
  - `tests/`: `pytest` unit and tamper-localization tests (`test_merkle.py`, `test_provenance.py`, `conftest.py`)
  - `schemas/`: JSON Schema draft 2020-12 manifest contract (`manifest.schema.json`)
  - `vault/`: Ledger directory for committed artwork manifests (never commit bulk artwork binaries)
  - `docs/`: Architecture, IP strategy, authorship tiers, security notes, audit checklists, roadmap, ADRs
  - `Makefile`: Task runner (`setup`, `lint`, `test`, `schema-validate`, `audit`, `ci`)
- Status: PoC (active development)

## Commands

Every command must work from a clean clone:

- Compile check: `python -m py_compile src/provenance.py src/merkle.py src/logging_config.py`
- Lint (report-only): `ruff check src/` (uses `ruff.toml` with `target-version = "py310"`)
- Tests: `python -m pytest tests/ -v`
- Schema check: `python -c "import json; from jsonschema.validators import Draft202012Validator; Draft202012Validator.check_schema(json.load(open('schemas/manifest.schema.json', encoding='utf-8')))"`
- Task runner (Git Bash / POSIX): `make lint`, `make schema-validate`, `make test`, `make ci`

## Hard rules

- R1. Nothing may gate, block, or slow a commit or push. No branch protection, no required status checks, no commit or tag signing requirements, no git hooks (`pre-commit`, `pre-push`, `commit-msg`), no push protection, no merge queues, and no coverage, lint, SAST (such as CodeQL), or SBOM requirement that fails or blocks anything; those tools may only report.
- R2. Commit and push straight to `main`. No pull requests and no feature branches. Fixes for failing checks are follow-up commits to `main`.
- R3. CI is informational. CI reports results on every push. A red CI run is a finding to fix, never a barrier.
- R4. Banned tools and files. No Dependabot or Renovate auto-PRs, no PR templates, no CodeRabbit, no Copilot review or `.github/copilot-instructions.md`, no `FUNDING` file unless the owner asks.
- R5. One-person lean, not corporate. Prefer one file over a framework, one command over a checklist, plain text over portals.
- R6. Never fabricate. Every claim, number, badge, screenshot, and test result must come from a real run of the current code. Unverified means labeled unverified.
- R7. Classify every finding as exactly one of: `bug`, `error`, `issue`, `problem`, `concern`, `dilemma`, `conflict`, `gap`, `hole`, `blindspot`.
- R8. Precedence when rules collide: owner's explicit instruction, then these hard rules, then Build Standard v1.2.0 items, then ecosystem conventions.

## Key project docs

- [README.md](README.md): overview, five-pillar thesis, PoC scope, roadmap
- [CLAIMS.md](CLAIMS.md): verifiable claims mapped to commands, tests, and falsification criteria
- [LIMITATIONS.md](LIMITATIONS.md): PoC boundaries and literal-versus-metaphor distinctions
- [REPLICATION.md](REPLICATION.md): step-by-step clean-clone verification protocol
- [SECURITY.md](SECURITY.md): PoC threat model and vulnerability reporting

## Known traps

- `MANIFEST_VERSION` in `src/provenance.py` and `APV_VERSION` in `src/logging_config.py` are currently `"0.1.0"` (manifest schema version), distinct from repo release version `0.1.3` in `VERSION` and `CHANGELOG.md`.
- Do not replace `timezone.utc` with `datetime.UTC` unless minimum supported Python is bumped from 3.10 to 3.11; `ruff.toml` pins `target-version = "py310"` so `ruff check src/` stays clean.
- Do not modify `LICENSE` without explicit owner authorization; the copyright line is owner-controlled.
- Never commit sample artwork binaries (`sample.bin`, `*.png`, etc.) into git; git stores manifests only.
