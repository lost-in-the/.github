# Contributing

Thank you for your interest in contributing to `lost-in-the` repositories. These are the organization-wide defaults; if a repository has its own `CONTRIBUTING.md`, that local guide takes precedence.

## Scope and prerequisites

Before writing code:

1. **Check local docs first.** Read the target repository's `README.md` and any local contributing instructions for build prerequisites, conventions, and test commands.
2. **Agree on scope before nontrivial work.** For nontrivial features, behavior changes, or architectural work, open an issue first and wait for maintainer agreement on scope before implementing.
3. **Ordinary fixes are welcome directly.** Ordinary bug fixes and small typo, wording, or documentation fixes below that threshold do not require prior discussion—open a focused pull request directly and mark prior approval as `Not required` (linking any related bug report if one exists).
4. **Never report security vulnerabilities publicly.** Follow [SECURITY.md](SECURITY.md) for any security-related issue.
5. **Follow community standards.** All participation is covered by [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Pull request guidelines

- **One problem per PR.** Keep each pull request focused on a single bug fix, documentation update, or approved feature.
- **No unrelated cleanup.** Do not mix drive-by refactors, reformatting, or unrelated edits into a functional change.
- **Explain verification honestly.** Every pull request must include the exact verification commands you ran, the observed results, your environment (OS, architecture, runtime/tool versions), and any limitations or untested areas.
- **Triage and review are human-driven.** Issue and pull request templates exist to make triage and review clearer; they do not imply that repository automation is installed or that approval is automatic.

## Smallest useful workflow

1. For nontrivial features, behavior changes, or architectural work, open a feature request or discussion and wait for maintainer scope agreement. Ordinary bug fixes and small typo, wording, or documentation fixes below that threshold can skip this step.
2. Create a branch from the repository's default branch and make the smallest change that solves the single problem.
3. Run the repository's relevant checks locally and capture the exact commands and results.
4. Open a pull request using the repository's pull request template and fill in every section accurately (linking maintainer agreement for nontrivial work, or writing `Not required` for ordinary fixes).

### Example verification block

```markdown
- **Commands:** `python3 -m unittest discover -s tests -v`
- **Results:** `Ran 12 tests in 0.4s — OK`
- **Environment:** `Ubuntu 24.04 x86_64, Python 3.12.4, Git 2.45.1`
- **Limitations:** `Not verified on macOS or Windows; no live GitHub Actions run performed locally.`
```

## Limitations

- Maintainer review capacity varies by repository and over time; opening an issue or pull request does not guarantee acceptance or a specific response schedule.
- Repository-specific rules, test suites, or branch policies may apply in addition to these defaults.
