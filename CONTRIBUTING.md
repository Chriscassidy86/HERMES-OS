# Contributing to HERMES-OS

Thank you for considering a contribution. HERMES-OS is an experimental,
explainable, paper-first quantitative research platform. Contributions should
improve correctness, reproducibility, safety, usability, or documentation.

## Before opening a pull request

1. Search existing issues and pull requests to avoid duplicate work.
2. For substantial changes, open an issue first and describe the problem,
   proposed approach, alternatives, and safety impact.
3. Keep changes focused. Avoid unrelated refactors in behavior-changing PRs.
4. Never include API keys, credentials, account identifiers, private market
   data, personal data, database files, logs, or local environment files.

## Development workflow

- Fork the repository and create a focused feature branch.
- Follow the repository's existing module boundaries and naming conventions.
- Add or update tests for every behavior change.
- Update documentation and examples when behavior or operator steps change.
- Keep deterministic fixture tests independent of network access.
- Preserve the PAPER-only boundary. Do not add live order execution, exchange
  credentials, withdrawal paths, or code that bypasses Risk Manager.
- Do not claim profitability from fixtures, synthetic data, backtests, or
  short paper samples.

## Local validation

The core project currently uses Python's standard library. From the repository
root, run:

```bash
python -m unittest discover -s tests -v
python -m compileall -q agents backtests core data_providers database models paper_trading reports services
python scripts/check_format.py
git diff --check
```

All checks should pass before requesting review. If a check cannot be run,
state why and include the exact command and result in the pull request.

## Pull request checklist

- [ ] The change solves a clearly described problem.
- [ ] Tests cover the changed behavior and relevant failure cases.
- [ ] Existing tests and format checks pass.
- [ ] Documentation and examples are updated where needed.
- [ ] No secrets, private data, generated databases, or unrelated files are included.
- [ ] PAPER-only and fail-closed safety boundaries are preserved.
- [ ] Limitations, assumptions, and validation results are stated honestly.

## Review expectations

Maintainers may request changes, additional tests, or a narrower scope.
Substantive contributions are welcome; activity volume alone is not a goal.
By submitting a contribution, you agree that it is offered under the
repository's Apache License 2.0, subject to that license's terms.
