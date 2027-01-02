# Windows Studio preview

## Preview scope

Build Studio, Library, the local worker, Media and Native Film from the same Blood sources as the Mac alpha. Windows uses the pinned Native Film host for Studio’s 3D renderer and the project host for Media. FFmpeg encodes Windows movies. Work on **copies** of your projects and media. Keep the Mac export workflow for production delivery.

## Build from a fresh checkout

Use an x64 Visual Studio Developer PowerShell with the Windows SDK, LLVM including clang-cl and lld-link, Git, CMake, Ninja and tar available. Use a short NTFS path without spaces. Keep a separate checkout on each machine. Never copy .engine, .native-engine, .tools, .runtime, dist or generated package directories between platforms.

From the repository root, verify the compiler before running it. The [Windows job](../.github/workflows/windows.yml) follows the same sequence.

```powershell
New-Item -ItemType Directory -Force .tools/blood
curl.exe -q -fsSL --retry 3 --proto '=https' --proto-redir '=https' https://github.com/anomalyco/blood/releases/download/v0.0.23/blood-0.0.23-windows-x86_64.zip -o .tools/blood.zip
if ($LASTEXITCODE -or (Get-FileHash .tools/blood.zip).Hash -ne '5db3eb5c56217271f373b0000e5e6f8943a2eb22bf043af9d9da8aa95a2869dc') { throw 'Compiler verification failed' }
tar.exe -xmf .tools/blood.zip -C .tools/blood
if ($LASTEXITCODE) { throw 'Compiler extraction failed' }
$env:BLOOD_BIN = "$pwd\.tools\blood\bin\blood.exe"
$env:BLOOD_CC = (Get-Command clang.exe).Source
$env:Path = "$pwd\.tools\blood\bin;$env:Path"
Push-Location setup
try {
    blood build setup.main --release -o ..\.tools\setup.exe
    if ($LASTEXITCODE) { throw 'Setup build failed' }
} finally { Pop-Location }
.\.tools\setup.exe fetch
if ($LASTEXITCODE) { throw 'Dependency preparation failed' }
.\.tools\setup.exe preview
if ($LASTEXITCODE) { throw 'Editor build failed' }
.\Bloodline.exe --version
.\Bloodline.exe --screenshot empty "$env:TEMP\Bloodline-editor.png"
```

The fetch step uses pinned Blood, two Bloodshot revisions, the upstream Windows host setup, FFmpeg, wgpu and zlib. The offline preview build generates the Library index and builds the editor beside its dependencies. Leave those files together. Start the desktop with `.\Bloodline.exe`. Close the editor before rebuilding. The older full build and portable actions need additional inputs outside this source preview.

## Try a local edit

- **Studio** — Open a shipped example, seek, play and export a short MP4.
- **Media** — Drop a local MP4 into the editor. Trim it, save the cut, undo, reopen and export. Keep the referenced files available. Moving a cut between computers may require relinking its original media.
- **Native Film** — Start Studio from the x64 build shell. Inspect the FirstLight Blood source before choosing Build. Native films are unsandboxed programs. Only build and run code you trust. Verify the current settings before exporting. The preview supports CPU renders, PNG stills, EXR plates, MP4 and four-frame reviews with motion checks for consecutive frames. A 1080p60 range export is silent.

The Windows Native Film builder stages a Blood adapter for lens cards in a temporary copy of the pinned host. ExposureStudy uses the SDR software path. Its filtering and highlights can differ from the Mac Metal renderer.

The public Windows build omits private trace patches, the Mac sampler adapter, MetalRT pixel inspection, connected providers and cross-machine dispatch. Director helpers are included. For the packaged app, [install the Windows preview](Desktop-Windows.md). Only the source build below requires a local toolchain.

## Make a private ZIP

In a clean checkout after the preview build, run `.\.tools\setup.exe preview-zip` from the repository root. The command stages the committed artwork, credits, sample project and pinned Library references, rebuilds and verifies the catalog, and checks that the staged application launches. It refuses to overwrite an existing ZIP.

Extract `dist/Bloodline-Windows-x64-preview.zip` into a new writable folder and open `Bloodline/Bloodline.exe`. Keep the entire folder together. This copy includes Studio, the Library and Media. Return to the source build for Native Film. The ZIP contains separately licensed runtime dependencies and is for private testing. Keep it out of Git and public releases.

## Check the same revision on Mac and Windows

Push focused changes to a branch and compare `git rev-parse HEAD` on both machines. If a checkout contains edits, leave it alone and use a separate clean checkout. Run the [Mac source checks](../README.md#build-from-a-fresh-checkout) and [Windows checks](../.github/workflows/windows.yml) on that commit. The Windows job captures an editor image, asks Bloodshot for an independent still, decodes a short FirstLight range, checks a four-frame review, packages the private preview and runs the five native package suites. A real-device pass still needs file drops, audio seek, display scaling, project recovery and a complete export.
