# Security Policy

## Reporting a vulnerability

Report suspected security vulnerabilities privately through **GitHub Private
Vulnerability Reporting**, which is enabled for this repository: open the
repository's **Security** tab and choose **Report a vulnerability**.

Do not open a public issue, discussion, or pull request with exploit details,
and do not disclose details publicly until a coordinated disclosure date has
been agreed where practical.

Reports are acknowledged within **3 business days** and receive an initial
triage or status response within **7 business days**. Remediation and
disclosure are coordinated privately with the reporter. Resolution time
depends on severity and complexity, so no fixed patch deadline is promised.

## Supported versions

- The `main` branch is supported. This repository publishes no releases;
  consuming repositories read the configuration from `main` directly.

## Scope

renovate-config is the shared Renovate configuration that Misospace
repositories consume through `local>misospace/renovate-config`. It defines
dependency update behavior, package rules, label mapping, semantic commit
formatting, and automerge policy.

Reports that affect the security posture of consuming repositories are in
scope, for example:

- automerge rules that merge updates without the reviews or checks a
  consuming repository requires;
- package rules that weaken update handling for security-relevant
  dependencies;
- shared configuration errors that degrade every consuming repository at
  once.

## Not security vulnerabilities

These belong in normal GitHub issues instead:

- noisy or unwanted dependency update pull requests;
- feature requests;
- ordinary bugs with no security impact.
