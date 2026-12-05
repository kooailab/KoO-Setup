# Troubleshooting

Setup does not start: extract the entire Setup ZIP, retain _internal, and use a
writable location. Re-download from the official release if the checksum differs.
The application is unsigned by Windows; no certificate has been purchased.

Product rejected: use a complete official ZIP. A checksum mismatch, unsafe path,
duplicate entry or invalid manifest must not be bypassed. Re-download the package.

No product or missing nodes: select the correct ComfyUI environment, import the
product ZIP again and review Repair. Restart ComfyUI to register newly installed
nodes. Conflicting KoO folders or a modified public node may need review; backups
and logged differences identify them. Do not delete your working installation.

Python conflict: keep the complete log and review the blocked dependency. Setup
protects core packages; it does not force incompatible upgrades or downgrades.
Use a separate ComfyUI environment if other custom nodes need conflicting versions.

Download interrupted: retry or resume in Downloads. Range-capable servers resume;
other servers restart the file. SHA-256 is checked before use. A 401/403 from a
model publisher concerns that dependency's access terms, not KoO activation.

Model already exists: configure Local model libraries in Settings. Identical
files are reused after verification. Differing or incomplete files are not
silently replaced. Leave model hard links read-only.

Installation failed: open Settings > Open logs and the transaction report. File
changes are backed up and rolled back where possible. Python restoration is best
effort; review the reported changes before retrying. Reimport and choose Repair.

Update not available: verify internet access to GitHub. No public release yet,
rate limits, missing checksum assets or a newer-version mismatch are reported.
Download the official ZIP manually if needed. Old versions and settings remain.

Slow generation or memory errors: consult the product hardware guide. No universal
speed or GPU-memory guarantee is made. Do not alter generation settings merely to
work around an installation error. Model licences still apply to every mode.
