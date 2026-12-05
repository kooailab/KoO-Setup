# Changelog

## 2.0.4 (2026-12-05)

Verify existing model SHA-256 before reuse, including files changed after planning.
Mismatched files are left untouched and the product is reported incomplete.

## 2.0.3 (2026-12-05)

KoO Setup 2.0.3 — Windows distribution

- Import standalone product ZIPs with embedded manifests and per-file SHA-256.
- No mandatory developer/production key, activation, online KoO authentication
  or licence server for local product installation.
- Retain guarded dependency installs, safe ZIP extraction, downloads, model reuse,
  transaction logs, backup/repair and version detection.
- Reject duplicate ZIP destinations, unsafe paths and corrupted package content.
- Read included product terms before accepting the installation plan.
- Check GitHub Releases, display release notes and download verified Windows
  updates. Updates install beside the old version and preserve user settings.
- Product ZIPs passed on the command line open the product import flow.
- Include Python and PyYAML licence files alongside existing component notices.

No generation engine, model architecture, sampler or quality setting is changed.
Commercial products and AI weights are not included. Dependencies retain their
own licences, including any territorial restrictions. This Windows build is not
Authenticode-signed. SHA-256 checks verify integrity, not a publisher certificate.

Download KoO-Setup-2.0.3-win64.zip, verify its .sha256 asset, extract it, and launch
KoO Setup.exe. Keep _internal beside the executable.

## 2.0.2
Windows distribution prepared for Motion Control engine 2.0.3.
