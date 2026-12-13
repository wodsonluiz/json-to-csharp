# Publishing JSON to C#

## Version 1.1.2

This version is prepared, not yet published. The official homepage is https://json-to-csharp.wodson.net. Confirm that website is publicly available with a valid HTTPS certificate before publication. Keep publisher ID `wodson`, verified domain `wodson.net`, its TXT record and the existing Trusted Publishing policy unchanged.

1. Merge the release PR only after all required checks pass.
2. Open Actions → Marketplace Trusted Publishing → Run workflow on protected `main`, operation `publish`, exact version `1.1.2`.
3. Wait for build, lint, tests, complete dependency audit, CodeQL, history/source/VSIX secret scans and package checks. There are no active dependency exceptions.
4. An authorized human must approve the protected `marketplace` environment for this run. Never bypass this approval.
5. The workflow checks current protected main, version and VSIX checksum before `vsce publish --oidc --packagePath extension.vsix`. No PAT fallback is allowed.
6. Confirm version 1.1.2 in the public Marketplace and compare its manifest/bundle with the tested artifact. Record source SHA, artifact checksum and workflow URL.
7. Only after publication is confirmed, create `v1.1.2` and the English GitHub Release at that exact SHA. Do not move an existing tag.

## Compatibility

The extension bundle targets Node 22. Its types are pinned to 22.20.5, recovered with the original lockfile integrity metadata. Build/publish use Node 24.18.0. VSCE remains pinned to 4.1.2-5; all CI and OIDC checks must pass before release.

## Verified Publisher

The dedicated subdomain is the product website, not the Verified domain. Microsoft's eligibility rules exclude subdomains. Retain `wodson.net` and its validated TXT. The root must meet Microsoft's HTTPS/HEAD-200 and domain-age requirements. Update only permitted website fields; do not rename the publisher or change federation policy. Prepare reconsideration only after website availability and publication are evidenced.

Official guidance: https://code.visualstudio.com/api/working-with-extensions/publishing-extension#verify-a-publisher

## Prior publication

Version 1.1.1 was published from `abecc64509d40e197df88bd30a7936b4752065c6` through https://github.com/wodsonluiz/json-to-csharp/actions/runs/45645566010. This historical evidence does not prove publication of 1.1.2.
