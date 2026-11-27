# Replication protocol

How anyone can reproduce the verified checks of Art Provenance Vault (`0.1.3`) on a clean clone. (Build Standard B43, B44.)

## Requirements

- Hardware: Any standard CPU, < 256 MB RAM.
- OS: Linux or Windows (macOS untested).
- Toolchain: Python 3.10+ (tested on 3.12 and 3.14), `git >= 2.28`, plus dev tools `pytest`, `ruff`, and `jsonschema`.

## Steps

```bash
git clone https://github.com/0thernes/art-provenance-vault.git
cd art-provenance-vault
python -m pip install pytest ruff jsonschema
python -m py_compile src/provenance.py src/merkle.py src/logging_config.py
ruff check src/
python -c "import json; from jsonschema.validators import Draft202012Validator; Draft202012Validator.check_schema(json.load(open('schemas/manifest.schema.json', encoding='utf-8'))); print('schema OK')"
python -m pytest tests/ -v
```

Optional CLI smoke test (in a disposable clone or after removing generated artifacts):

```bash
printf 'apv smoke asset' > sample.bin
python src/provenance.py register sample.bin --license CC0-1.0 --method human
python src/provenance.py verify sample.bin
python src/provenance.py anchor
python src/provenance.py verify-chain
rm -f sample.bin
```

## Expected results

| Check | Expected outcome | Tolerance | Typical runtime |
|---|---|---|---|
| `py_compile` on `src/*.py` | Exit 0, no syntax errors | Exact | < 1 s |
| `ruff check src/` | Exit 0, 0 lint errors | Exact | < 1 s |
| `manifest.schema.json` check | Prints `schema OK`, exit 0 | Exact | < 1 s |
| `pytest tests/ -v` | 44 passed, 0 failed | Exact | < 2 s |

## Reporting

Open an issue using the repository issue forms in `.github/ISSUE_TEMPLATE/`, include your OS, Python version, and full command output, and classify the finding (`bug`, `error`, `problem`, etc.).

## Replication log

| Date | Who (person or independent agent) | Machine and OS | Version | Outcome | Link |
|---|---|---|---|---|---|
| 2026-11-27 | Automated hardening audit agent | Windows x64, Python 3.12 / 3.14, pytest 9.2.0, ruff 0.17.6 | 0.1.3 | Pass: 44/44 pytest, `py_compile` OK, `manifest.schema.json` OK, `ruff check src/` OK | `tests/test_merkle.py`, `tests/test_provenance.py` |
