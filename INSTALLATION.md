# Customer installation guide

Download the Windows KoO Setup ZIP from https://github.com/kooailab/KoO-Setup/releases/latest.
Extract that application ZIP to a writable folder and run KoO Setup.exe. Keep the
_internal folder beside the executable. No separate Python installation is needed
for Setup. Windows may show an unsigned-publisher warning; this build has no
Authenticode certificate. Check the SHA-256 asset before launching it.

Get your commercial product ZIP through the authorized KoO Patreon offering when
it is available. The public GitHub repository does not contain paid products.
Select your existing ComfyUI installation in Environment. Close ComfyUI before
installation. Choose My Products > Install Product / Import product or drag the
product ZIP onto Home. Product ZIPs need no manual extraction.

Read the included terms and dependency notices; confirm the package came from
KoO.Ai and review the installation plan. No licence key, developer key, KoO login
or licence server is required. SHA-256 checks do not prove publisher identity;
download only through the official channel. If a model licence excludes your
territory or intended use, do not accept it without separate authorization.

Press Install. Setup handles the product's declared nodes, guarded Python
dependencies, workflows and model downloads. Existing compatible dependencies
are reused. Add an existing model library in Settings to reuse it after hash
verification. Never skip a required model if you intend to run the workflow.

Restart ComfyUI after installation. Open the installed workflow under
user/default/workflows/<product>. For Motion Control choose Speed, Quality or
Custom in Job Settings. New workflow metadata may still identify engine 2.0.3
inside distribution revision 2.0.4; this is intentional.

For application updates choose Settings > Check for KoO Setup updates. Review
release notes, download and verify the Windows update, then open it when ready.
It installs beside the previous version and preserves settings in local app data.
The old version stays available for rollback. Finish installations first.

For Motion Control Quality on a memory-constrained desktop, choose the installed
Low RAM Mode launch profile. This disables host-memory pinning and retains the
shipped generation settings. Close other GPU-heavy apps if memory is constrained.
