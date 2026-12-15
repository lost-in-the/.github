# Security Policy

This document is the organization-wide default security policy for `lost-in-the` repositories. **If an individual repository has its own `SECURITY.md`, that local policy takes precedence.**

## Scope and prerequisites

- **Never open a public issue, pull request, or public discussion for a suspected security vulnerability.**
- Check the affected repository first for a local `SECURITY.md` and for GitHub Private Vulnerability Reporting under its **Security** tab.
- Redact secrets, tokens, and personal data that are not required to reproduce the issue.

## How to report a vulnerability

1. **Report in the affected repository first.** Go to the affected repository on GitHub, open the **Security** tab, and choose **Report a vulnerability** to submit a private security advisory.
2. **Organization fallback.** If the affected repository does not have private vulnerability reporting enabled, or if the issue spans multiple repositories, submit a private report at:
   <https://github.com/lost-in-the/.github/security/advisories/new>

## What to include

Providing a concise, reproducible report helps maintainers assess the issue quickly:

- Affected repository name and version, tag, or commit SHA.
- Environment details (OS, architecture, runtime/tool versions) if relevant.
- Smallest useful reproduction steps or proof of concept.
- Expected impact and any known mitigations or workarounds.
- Relevant redacted logs or error output.

### Smallest useful example

```text
Repository: lost-in-the/<repo-name> (commit a1b2c3d)
Issue: Input flag `--config` allows path traversal outside the working directory.
Steps: Run `tool --config ../../etc/hosts` and observe file contents printed in stderr.
Impact: Local file disclosure when invoked with untrusted arguments.
```

## Limitations

- This default policy does not promise fixed response times, remediation timelines, or supported-version windows; handling depends on maintainer availability and the scope of the affected repository.
- Submitting a report through GitHub Private Vulnerability Reporting supports private triage, not automated patching or guaranteed disclosure schedules.
