# MirrorPulse Adapter template

Use this template to build an Adapter Worker for MirrorPulse. The example exposes a single in-memory storage root. Clone the repository, change the package identity and presentation, then replace the sample storage implementation.

## Build a package

Start in a short, empty directory. Use Git, PowerShell 7 and the exact SDK
from `global.json`. On Windows 11 ARM64 or x64, install GitHub CLI for the
[verification exercise](https://mirrorpulse.github.io/adapter/articles/getting-started.html).

```powershell
git clone -b develop https://github.com/mirrorpulse/adapter-template.git C:\Worker
Set-Location C:\Worker
pwsh ./eng/verify.ps1
pwsh ./Build-Adapter.ps1 -Version 1.0.0-preview.1
```


On Windows, double-click `Build-Adapter.cmd`. Use `./build-adapter.sh` on macOS or Linux to cross-build both Windows Worker targets. The launchers restore locked dependencies, build x64 and ARM64, create a `.mpadapter`, and sign and verify it with a disposable test key. Find the resulting path in the output under `artifacts/release`.

Run `pwsh ./Build-Adapter.ps1 -Version 1.0.0-preview.1` to choose a package version. Use the protected release workflow for publication. The development launcher also accepts `-ReleaseSignature` when the signing environment is already configured.

In `mirrorpulse/adapter-template`, merges to `main` verify the sample with a disposable signing key and skip publication. In your own repository, a classified merge to `main` starts the stable release process. Configure signing and release environments before merging.


## Next steps

Use [How to build an Adapter](https://github.com/mirrorpulse/adapter-sdk/blob/develop/README.md)
for the six-language walkthrough. Verify the public key fingerprint separately
before installation. Each test build has a new key. The memory example loses
changes on exit. Keep production data out of test deployments.

Target develop with the build result. [License](LICENSE) · [Support](https://github.com/mirrorpulse/adapter-template/issues) · [Private reports](https://github.com/mirrorpulse/MirrorPulse/security/advisories/new)
