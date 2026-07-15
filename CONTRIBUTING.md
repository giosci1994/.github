# Contributing

Thanks for taking the time to contribute! 💚
These are the default guidelines for [@giosci1994](https://github.com/giosci1994)'s
projects — a repository may add its own `CONTRIBUTING.md` with project-specific details.

## Before you start

- Use **Issues** for reproducible bugs and trackable feature requests (pick a template).
- For questions and ideas, a Discussion (where enabled) is the better place.
- Check existing issues/PRs first to avoid duplicates.

## Workflow

1. **Fork** the repository and create a branch:
   ```bash
   git checkout -b feat/short-description   # or fix/…
   ```
2. Make **small, focused** changes with clear commits.
3. Update documentation (README/CHANGELOG) when relevant.
4. Test your change locally before opening the PR.
5. Open a **Pull Request** describing *what* changed and *how to test it*.

## Commit style

Short, imperative messages with a type prefix:

- `feat:` new feature · `fix:` bug fix · `docs:` documentation
- `chore:` maintenance/refactor · `perf:` performance · `test:` tests

## Guidelines

- **Never commit secrets.** Use `.env` / environment variables and keep them git-ignored.
- Prefer small, iterative PRs over large ones.
- Document non-obvious decisions.
- Match the style of the existing code (formatter/linter if present).

## Security

Found a vulnerability? Please read [`SECURITY.md`](SECURITY.md) and report it
**privately** — do not open a public issue.
