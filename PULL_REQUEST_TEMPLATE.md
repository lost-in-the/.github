<!--
Scope and prerequisites:
- Nontrivial features, behavior changes, or architectural work require maintainer scope agreement before implementation. Link the approved issue or discussion below.
- Ordinary bug fixes and small typo, wording, or documentation fixes below that threshold do not require prior discussion.
- Keep one problem per pull request and avoid unrelated cleanup, formatting churn, or drive-by refactors.
- This template supports review and triage; it does not imply automated checks or automatic approval.
-->

## Summary

<!-- State the single problem this PR solves and what changed. -->

## Scope and prior approval

<!--
- For nontrivial features, behavior changes, or architectural work, link the issue or discussion where a maintainer agreed on scope (e.g., `Implements #123`).
- For ordinary bug fixes or small typo, wording, or documentation fixes below that threshold, write `Not required` and link any related issue if one exists (e.g., `Not required — Fixes #456` or `Not required — small doc/typo fix`).
-->

## Verification

<!--
List the exact commands you ran, the observed results, the environment, and any limitations or untested areas.

Smallest useful example:
- Commands: `python3 -m unittest discover -s tests -v`
- Results: `Ran 12 tests in 0.4s — OK`
- Environment: `Ubuntu 24.04 x86_64, Python 3.12.4, Git 2.45.1`
- Limitations: `Not tested on macOS or Windows; did not exercise live network calls.`
-->

- **Commands:**
- **Results:**
- **Environment:**
- **Limitations:**

## Checklist

- [ ] One problem per PR (no unrelated cleanup or formatting changes)
- [ ] Maintainer scope agreement obtained beforehand for nontrivial features, behavior changes, or architectural work (or marked `Not required` for an ordinary bug fix or small typo, wording, or documentation fix below that threshold)
- [ ] Verification commands, observed results, environment, and limitations are accurately recorded above
- [ ] No secrets, tokens, or personal data included in the diff or commit messages
