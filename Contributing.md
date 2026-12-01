# Contributing

Contributions to code quality, testing, and documentation are welcome.

## Guidelines
- Keep changes focused.
- Avoid unrelated refactoring.
- Add tests for behavior changes.
- Document meaningful changes.
- Never commit credentials or real financial data.

Before submitting:

```bash
git diff --check
python -m unittest discover -s tests -v
```
Include a summary, rationale, tests, limitations, and risks in pull requests.
