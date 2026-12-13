# Change Log

## [1.1.2] — Unreleased

### Changed

- Set the extension homepage to https://json-to-csharp.wodson.net.
- Align Node.js type definitions with the Node 22 extension bundle target.
- Retire the expired dependency exception; every dependency finding now blocks release.
- Preserve protected OIDC publishing and the complete build, lint, test, CodeQL, secret and VSIX gates.

Publication is pending website validation, protected Marketplace approval and public version confirmation.


## [1.1.1] — 2026-11-25

### Fixed

- Preserve filesystem provider URI and authority when writing C# classes from remote files.
- Stop Class conversion on permission or provider failures instead of assuming the destination is absent.
- Report Explorer read failures and require untitled JSON documents to be saved before conversion.
- Preserve existing Class output names, DTO formatting and overwrite confirmation.

### Security and validation

- Update ESLint to 10.15.0, typescript-eslint to 8.73.0 and the pinned Marketplace packager to vsce 4.1.1 using the reviewed Dependabot lockfile changes (#34, #35, #36).
- Add five bundled Class filesystem regression tests. Publication remains gated by build, tests, SCA, CodeQL, secret scans and protected OIDC publishing.
- Do not extend the existing development-only Moderate exception, which expires on 2026-11-30. The exception scope is limited to vsce and minimatch; it was not extended.

### Publication

- Published to Visual Studio Marketplace on 2026-11-25 using the protected OIDC workflow: [publication run](https://github.com/wodsonluiz/json-to-csharp/actions/runs/45645566010).
- Published source commit: `abecc64509d40e197df88bd30a7936b4752065c6`. GitHub release/tag must target this commit, rather than later documentation changes.

## [1.1.0] — 2026-10-31

### Added

- JSON to YAML conversion with preserved nesting, quoted strings and exact integer literals.
- C# 9 record generation with init properties, nullable types, nested records and collections.
- JSON to XML conversion with a documented typed mapping, escaped content and safe names.
- All new commands in the Command Palette and JSON editor/Explorer context menus, with overwrite confirmation.
- An English README with generated examples and a real 21-second VS Code demonstration.
- Conversion, bundled-command, XML round-trip and actual C# compilation tests.

### Changed

- Update Marketplace display name and description to reflect all four conversion formats.
- Preserve existing C# Class conversion behavior and extension identity.
- Publish only the tested VSIX through protected GitHub OIDC Trusted Publishing.

### Security

- Build, lint, 27 tests, CodeQL, source/history/package secret scanning, dependency policy and VSIX integrity/content checks gate publication.
- No High/Critical or production dependency findings at release preparation. The existing scoped minimatch development-only exception remains in force until 2026-11-30; see SECURITY.md.


- Add official publisher links and a support guide.
- Declare the existing MIT license, publisher website, and issue tracker in package metadata.

## Published releases

The extension was first published on March 1, 2026. Release versions and dates
are available in the [Marketplace version history](https://marketplace.visualstudio.com/items?itemName=wodson.json-to-csharp&ssr=false#version-history).
Implementation history is available in the [repository commits](https://github.com/wodsonluiz/json-to-csharp/commits/main/).
