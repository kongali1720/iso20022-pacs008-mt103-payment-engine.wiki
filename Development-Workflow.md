# Development Workflow

1. Check repository status.
2. Create a focused branch.
3. Inspect relevant code.
4. Implement changes.
5. Add or update tests.
6. Run targeted tests.
7. Run full test suite.
8. Review diff.
9. Commit.
10. Push when ready.
11. Open pull request if needed.

Quality checks:

```bash
git diff --check
python -m unittest discover -s tests -v
```
