# Changelog

Notable changes to GaviMask. Versions follow [Semantic Versioning](https://semver.org/).

## 1.0.1 (2026-12-29)

### Security
- Pull request scan: an added line that starts with `++ ` was mistaken for a file header and skipped. It is now scanned.
- Pull request scan: a Unicode line separator inside an added line hid the rest of that line. It is now scanned in full.
- Optional Gemini analyzer: the API key now goes in a request header instead of the address.

### Added
- Linter (Ruff) and static analysis (Bandit) in the CI.
- How to propose a change, and the rule that every change comes with a test.

## 1.0.0

First public version.
