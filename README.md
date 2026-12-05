# KoO Setup

Windows dependency manager for ComfyUI. Install a KoO product ZIP without manual
extraction: select ComfyUI, import the product, review the plan and press Install.
No mandatory activation, developer key, KoO login or licence server is required.

**[Download the Windows distribution](https://github.com/kooailab/KoO-Setup/releases/latest)**

Extract the Setup ZIP and run KoO Setup.exe, keeping _internal beside it. Choose
an existing ComfyUI installation in Environment. In My Products choose Install
Product / Import product, or drop your product ZIP onto Home. Restart ComfyUI
after installation and open the installed workflow.

- [Installation](INSTALLATION.md)
- [Troubleshooting](TROUBLESHOOTING.md)
- [Product format and updates](PRODUCTS.md)
- [Changelog](CHANGELOG.md)
- [Distribution terms](DISTRIBUTION_TERMS.md)

Setup installs declared custom nodes and Python requirements, downloads missing
models from their manifest repositories, reuses compatible existing files, and
records logs and backups. Supported servers allow interrupted downloads to resume.
Package checksums and safe extraction are retained. The local-file origin
confirmation is not activation: unsigned checksums verify integrity, not authorship.

Use Settings > Check for KoO Setup updates to review release notes and download a
SHA-256-verified Windows ZIP. New versions are installed beside the previous one;
settings stay in local app data and the old version remains available for rollback.

This is a clean distribution repository. It contains documentation and public
update metadata only. Application binaries are attached to Releases. Proprietary
development history, paid workflows, private node packs, model weights and
commercial product ZIPs are not published here. Commercial products are delivered
separately through authorized KoO Patreon offerings when available.

KoO Setup does not grant rights to third-party models. Territorial, commercial-use
and other dependency restrictions remain applicable. Product availability and
licensing are separate from the public installer. No universal generation-speed
or quality claim is made by this installer.

The Windows app is currently not Authenticode-signed. Compare the release ZIP's
SHA-256 with its checksum asset before launching. Third-party notices and licences
are included with the Windows distribution.
