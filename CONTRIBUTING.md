# Contributing to Echo Music

Thanks for your interest in contributing. This guide applies to every
repository in the EchoMusicApp organisation. Each repository also has its
own setup instructions — check its README (and its own `CONTRIBUTING.md`,
where one exists) before you start.

## Before you start

- Search existing issues and pull requests first — your bug or idea may
  already be tracked.
- For support questions and general discussion, use the
  [Discord server](https://discord.gg/Xt5hgsJJuA) instead of opening an issue.
- For security vulnerabilities, never open a public issue. Follow the
  [security policy](SECURITY.md).

## Reporting bugs

Open an issue in the repository the bug belongs to (Android app, Desktop, or
an extension) using the bug report template. Include:

- What happened, and what you expected to happen
- Steps to reproduce it
- App version, device/OS and OS version
- Logs or screenshots where relevant — remove any personal information first

## Suggesting features

Open a feature request in the relevant repository. Explain the problem the
feature solves and who it helps, not just the solution you have in mind.

## Pull requests

1. Fork the repository and create a branch from `main`.
2. Keep the change focused — one fix or feature per pull request.
3. Follow the code style and checks of that repository (for example
   `./gradlew spotlessApply` for Android, `gofmt` + `go test ./...` for
   Desktop, the linter/test scripts in `package.json` for the extensions).
4. Add or update tests where the codebase supports them.
5. Describe what changed and why, and link related issues with
   `Fixes #<number>`. Include before/after screenshots for UI changes.
6. Make sure CI is green. A maintainer will review; please respond to review
   comments rather than opening a new pull request.

## Translations

Echo Music is translated by the community. Check the Android repository's
README for the current translation workflow before opening a pull request
that edits string resources directly.

## Code of conduct

By participating, you agree to follow our
[Code of Conduct](CODE_OF_CONDUCT.md).
