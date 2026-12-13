<!-- ECLABS — emirclskn -->
# Security Policy

## Reporting a vulnerability

Please report suspected vulnerabilities privately to **github@eclabs.tr** with the subject `SECURITY`.
Do not open public issues for security problems. Include the affected product or URL, steps to reproduce and the impact
you observed. We acknowledge reports within 3 business days and keep you informed until the issue is resolved.

## Scope and expectations

- Test only against accounts and data you own. Do not access, modify or delete other users' data.
- Do not perform denial-of-service, social engineering or physical attacks.
- Give us reasonable time to fix an issue before any disclosure.

## Our practices

Production branches are protected by rulesets (pull request, code owner review, required checks, signed commits).
Secrets are never committed; CI runs a security gate on every change. Supported versions are the ones currently deployed.
