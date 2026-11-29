## Summary

Describe the change and the scientific or reproducibility question it addresses.

## Evidence boundary

- [ ] No participant-level OSF files, credentials, private paths, or sensitive metadata are included.
- [ ] No article PDF or article images are added.
- [ ] Reproduced results remain separate from exploratory extensions.
- [ ] Inferred definitions, mappings, sample restrictions, and limitations are documented.

## Validation

- [ ] `python -m compileall -q src scripts`
- [ ] `python -m pytest -q`
- [ ] `python scripts/run_all.py` and/or `python scripts/run_extensions.py` when the released data are available
- [ ] `results/verification_report.md` and affected figures were reviewed

## Documentation

- [ ] English and Chinese documentation are synchronized where applicable.
- [ ] Material AI assistance is disclosed.
