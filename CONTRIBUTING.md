# Contributing to Supto Calculator

Thank you for considering a contribution.

## Before you start

- Check existing issues and pull requests to avoid duplicate work.
- For a substantial change, open an issue first to discuss the proposed approach.
- Keep changes focused and explain the user-facing impact.
- Do not include secrets, personal data, signing keys, or generated build outputs.

## Development workflow

1. Fork the repository.
2. Create a descriptive branch, for example `fix/converter-rounding` or `docs/improve-setup-guide`.
3. Make and test your changes.
4. Keep commits small and use clear commit messages.
5. Open a pull request against `main` and describe the change, motivation, and tests performed.

## Quality expectations

- Preserve the existing visual design and responsive behavior unless the change explicitly updates them.
- Avoid adding unnecessary dependencies.
- Keep offline functionality intact for core calculator features.
- Validate calculator edge cases, unit conversions, and relevant Android behavior.
- Update documentation when commands, features, or supported requirements change.
- Never claim a test passed unless it was actually run.

## Reporting bugs

Include the device or browser, Android version where relevant, steps to reproduce, expected behavior, actual behavior, and screenshots when useful. Remove personal or sensitive information from reports.

## Pull request checklist

- [ ] The change has a clear purpose and scope.
- [ ] Relevant tests or manual checks were performed.
- [ ] Documentation has been updated if needed.
- [ ] No secrets or generated artifacts were committed.
- [ ] The pull request description explains the change and verification.
