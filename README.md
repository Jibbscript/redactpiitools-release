# RedactPIITool Public Releases

This repository is the public artifact distribution surface for RedactPIITool Chrome.

Public GitHub Relases contain installation artifacts and metadata, never source code.

## Public Release Assets

Each public release may attach only:

- `PrivacyGuard-vX.Y.Z.zip`
- `PrivacyGuard-native-host-X.Y.Z-macos-arm64.pkg` or `PrivacyGuard-native-host-X.Y.Z-macos-arm64-unsigned.pkg`
- `bundle-manifest.json`
- `SHA256SUMS.txt`

## macOS Early Access Install

Unsigned macOS Apple Silicon native-host releases use Finder and Installer.app. If macOS blocks the package, follow the Privacy & Security exception flow in the canonical guide:

- [Unsigned Native Host Install Guide](docs/unsigned-native-host-install.md)

## Repository Policy

Tracked files in this repository are limited to public metadata and policy files. Do not commit product source code, build outputs, packaged binaries, signing materials, private provenance, workspace dumps, or source-bearing archives.
