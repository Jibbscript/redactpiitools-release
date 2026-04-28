# Release Content Policy

This repository exists only to host public GitHub Release assets for RedactPIITool Chrome.

## Git History Allowlist

Allowed tracked content:

- `README.md`
- `.gitignore`
- `.gitattributes`
- `.github/**` workflow and policy enforcement files
- `docs/**` public release-consumer documentation
- `metadata/**` public release policy and metadata

For unsigned macOS Apple Silicon Early Access releases, `docs/unsigned-native-host-install.md` is the canonical public install document. It is tracked documentation, not a GitHub Release asset.

Disallowed tracked content:

- ICUP source code or copied build scripts
- binaries, packages, source archives, or workspace dumps
- signing, notarization, credential, token, or key material
- private provenance such as ICUP commit SHAs or private repository release URLs
- build output directories such as `build/`, `dist/`, `release-bundle/`, or `release-out/`

## Release Tag Policy

Release tags must point only at sterile metadata-only commits in this repository. Public releases must be created with pre-existing verified tags. A publisher must fail rather than create a public tag implicitly.
