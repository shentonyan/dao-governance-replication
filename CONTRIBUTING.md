# Contributing

Contributions that improve reproducibility, correct a documented discrepancy, or clarify the evidence boundary are welcome.

## Evidence rules

- Do not commit participant-level OSF files, credentials, private paths, or sensitive metadata. Download the released data separately and verify the SHA-256 values in [`data/README.md`](data/README.md).
- Do not add the article PDF or its figures. Keep only the measurements, transcribed values, and derived comparisons already documented in the repository.
- Treat `results/` as generated reference outputs. Change the source code first, then regenerate the affected artifacts and explain any numerical differences.
- Keep reproduced results separate from exploratory extensions. State inferred definitions, mappings, sample restrictions, and optional dependencies next to the claim they support.
- Never replace missing evidence with fabricated data. If a result cannot be reproduced, record the failed attempt and the reason.

## Local setup

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
python -m pip install -e ".[dev]"
```

Place the six OSF CSV files in `data/raw/` or set `DAO_DATA_DIR` to their directory. Without those files, the smoke tests use small synthetic fixtures and the article-comparison tests skip by design.

## Validation

Run the fast checks before opening a pull request:

```bash
python -m compileall -q src scripts
python -m pytest -q
```

For a full regeneration with the released data:

```bash
python scripts/run_all.py
python scripts/run_extensions.py
```

Review `results/verification_report.md` and any changed figures. Do not describe a numerical change as an improvement unless the evidence supports that conclusion.

## Pull requests

Include the command you ran, its relevant output, the affected claim or artifact, and any remaining limitation. Update both English and Chinese documentation when the change is user-facing. Disclose material AI assistance in the pull request and in any published documentation it produces.

## Reporting a discrepancy

Open an issue with the article table or figure, the repository file and command, the Python and dependency versions, the data checksums, and the expected versus observed value. For sensitive data concerns, do not paste participant-level records into a public issue.
