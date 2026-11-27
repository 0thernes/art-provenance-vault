# Limitations

Honest limits of Art Provenance Vault (`0.1.3` PoC). Overclaiming costs more credibility than any limitation. (Build Standard B41.)

## Not implemented / not tested

- **Cryptographic manifest signatures (Ed25519):** Reserved in `schemas/manifest.schema.json` (`signature` field), not implemented in `src/provenance.py`. Creator identity currently comes from local `git config user.name` / `user.email`, which is self-asserted and trivially spoofable.
- **Invisible watermarking (Stages 1–4):** Specified at design level in `docs/ARCHITECTURE.md` and `docs/IP-STRATEGY.md`; zero watermark embedding or extraction code exists in `src/`.
- **C2PA binary serialization / import:** Manifest fields are conceptually aligned with C2PA assertions, but no JUMBF/C2PA binary exporter or validator is implemented.
- **On-chain / OpenTimestamps anchoring:** `src/provenance.py anchor` computes a local SHA-256 Merkle root over manifests; publishing that root to a public blockchain or OpenTimestamps calendar is manual/unimplemented.
- **Manifest-against-schema runtime validation:** `tests/` and CI validate that `schemas/manifest.schema.json` itself is a valid Draft 2020-12 schema, but `src/provenance.py` does not validate emitted manifests against `manifest.schema.json` at runtime (to stay stdlib-only).
- **Content-addressed external asset store:** Bulk artwork storage outside git is architectural only; the CLI hashes local file paths directly.

## Platforms

| OS | Status |
|---|---|
| Linux | Tested in GitHub Actions CI (`ubuntu-latest`, Python 3.12) |
| Windows | Tested locally on Windows 11 with Python 3.12 / 3.14 (`pytest` 44/44, `ruff`, `jsonschema`) |
| macOS | Untested in CI; stdlib Python + git should work but is unverified |

## Sample sizes and statistics

No statistical claims.

## Literal versus metaphor

| Term used | Literal meaning in current PoC code | Metaphor, roadmap, or legal boundary? |
|---|---|---|
| "Vault" | A git repository storing canonical JSON manifests under `vault/manifests/` | Does not encrypt, custody, or store artwork binaries |
| "Tamper-evident ledger" | Git commit hash chain + per-creator `chain.prev` SHA-256 linkage + local Merkle root | Tamper-evidence requires external clones or published roots; a sole owner can rewrite local git history |
| "Signed manifests" (in Vision / Architecture) | Target MVP design | **Not implemented in PoC**; manifests are currently unsigned |
| "Five-pillar IP-protection stack" | Design thesis across watermarking, anchoring, manifests, human layering, and git | Only git manifests, hashing, chain verification, and local Merkle root computation are implemented code; not legal advice and does not confer copyright |
| "Creator identity" | `git config user.name` and `user.email` | Self-asserted string in PoC, not a verified cryptographic identity |

## Known issues and owner-only items

- `LICENSE` currently references a legacy LLC name in its copyright line; modifying `LICENSE` is reserved for the repository owner.
- `MANIFEST_VERSION` (`src/provenance.py`) and `APV_VERSION` (`src/logging_config.py`) remain `"0.1.0"` while `VERSION` / `CHANGELOG.md` are `0.1.3`.

## Corrections to past claims

- **2026-11-27:** Corrected `README.md` license badge and license section, which previously stated MIT while `LICENSE` is a Noncommercial, Free-Forever license. Removed R4-banned `.coderabbit.yaml`, `.github/dependabot.yml`, `.github/PULL_REQUEST_TEMPLATE.md`, and R1-banned `.pre-commit-config.yaml`.
