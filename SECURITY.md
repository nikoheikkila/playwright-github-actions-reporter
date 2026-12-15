# Security Policy

## Supported Versions

Only the latest release line receives security fixes. Fixes ship as a new patch or minor release of the current major
version; older majors are not patched.

| Version | Supported          |
| ------- | ------------------ |
| 2.x     | :white_check_mark: |
| < 2.0   | :x:                |

Upgrade to the latest `2.x` release before reporting, in case the issue is already fixed.

## Reporting a Vulnerability

**Do not open a public issue, pull request or discussion for a security problem.**

Report it privately through GitHub's
[private vulnerability reporting](https://github.com/nikoheikkila/playwright-github-actions-reporter/security/advisories/new)
(the **Report a vulnerability** button on the repository's **Security** tab).

Please include:

- the affected version of `@nikoheikkila/playwright-github-actions-reporter` and of `@playwright/test`
- a description of the issue and its impact
- steps to reproduce, ideally a minimal Playwright test or config that triggers it
- any known workaround or suggested fix

Remove real tokens, secrets and environment values from configs, logs and step summaries before you attach them.

## What to Expect

This is a project maintained by one person in their spare time, so the timelines below are goals, not guarantees.

- **Acknowledgement** within 5 working days.
- **Initial assessment** (accepted, needs more information, or declined, with reasons) within 14 days.
- **Fix and release** as soon as practical once a report is accepted, usually within 90 days. You will be kept
  informed of progress.
- **Disclosure**: once a fix is released, a GitHub Security Advisory is published and, where applicable, a CVE is
  requested. You will be credited in the advisory unless you ask not to be.

Please allow reasonable time for a fix to be released before you disclose the issue publicly.

## Scope

In scope are vulnerabilities in the code published to npm from this repository, for example:

- test-controlled text (titles, tags, step titles, error messages, snippets) that escapes the HTML escaping and injects
  markup into the GitHub Actions step summary
- leaking secrets, environment variables or absolute local paths into the summary, annotations or uploaded artifacts
- uploading files outside the attachments Playwright reported, or path traversal while staging artifact uploads
- problems in the release pipeline that could let someone publish a tampered package

Out of scope:

- vulnerabilities in Playwright, `@actions/core`, `@actions/artifact` or GitHub Actions itself; report those upstream
- issues that require an attacker to already control your Playwright config, test code or workflow file
- content your own tests deliberately write into attachments or error messages, such as secrets or large output (text
  that gets past the escaping is still in scope)
- findings from automated scanners without a demonstrated impact

## Supply Chain

- Releases are published from GitHub Actions with
  [npm provenance](https://docs.npmjs.com/generating-provenance-statements), so you can verify that a package was built
  from this repository.
- Dependencies are kept current by Renovate. New npm versions must be at least 14 days old before they are adopted
  (security fixes may be adopted sooner), and GitHub Actions are pinned to commit digests.
