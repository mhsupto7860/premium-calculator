# Security Policy

## Supported version

The latest version on the default branch is the primary version for security fixes. Older builds may not receive updates.

## Reporting a vulnerability

Please do not disclose suspected vulnerabilities in a public issue.

Use [GitHub private vulnerability reporting](https://github.com/mhsupto7860/premium-calculator/security/advisories/new) if it is enabled for this repository. Otherwise, contact the repository owner privately through GitHub and request a secure reporting channel.

Please include:
- A clear description of the suspected vulnerability.
- Steps to reproduce and the affected component or version.
- Potential impact and any suggested mitigation.

Avoid accessing, modifying, or deleting data that does not belong to you. Do not publicly disclose the issue until the owner has had a reasonable opportunity to investigate and address it.

## Secrets and signing credentials

Never commit Android keystores, passwords, access tokens, private keys, or production signing credentials. Use appropriately protected GitHub Actions secrets for CI signing workflows.
