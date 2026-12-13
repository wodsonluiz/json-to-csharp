# Security policy

Report vulnerabilities through GitHub private vulnerability reporting for this repository. Do not include credentials or sensitive JSON in public issues.

## Local conversion and privacy

Conversion runs inside VS Code. The extension has no account requirement, added telemetry, or remote conversion service. Review generated code before using it.

## Dependency policy

There are no active dependency exceptions. `.github/security/audit-exceptions.json` is `null`: every audit finding blocks the current release, including High/Critical. The expired November 30, 2026 minimatch exception is retired rather than extended. Registry errors and incomplete reports fail closed. Historical fixtures test exception validation without activating an exception.

The bundle targets Node 22 and uses Node 22 type definitions. CI and publishing use Node 24.18.0. VSCE remains pinned to the existing 4.1.2-5 version; validation of that prerelease tool is required before publication.

## Release controls

Protected main requires a PR and the current Quality gate. Publication uses only `.github/workflows/publish.yml`, repository `wodsonluiz/json-to-csharp`, and the protected `marketplace` environment. Its required human approval must not be bypassed. The publisher ID remains `wodson`.

Compilation, lint, conversion and filesystem tests, full dependency audit, CodeQL security-extended, history/source/packaged secret scanning, VSIX identity/content checks and SHA-256 validation gate publication. Scanner failures block release. Only the protected publication job receives `id-token: write`; no PAT fallback is used. Actions remain pinned. Never print credentials or OIDC tokens.

The independent PR review waiver documented in repository history does not waive any automated gate or the human Marketplace environment approval. Do not weaken protections to publish.

Create a version tag and GitHub Release only after confirming the Marketplace publication, targeting the exact published commit. A prepared manifest is not publication evidence.

See [publishing](docs/publishing.md) and [historical security evidence](docs/devsecops-finalization.md).
