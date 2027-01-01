# Windows Studio preview

## Preview scope

Build the Studio editor, Library, local worker and stock Bloodshot renderer from the same source revision as the Mac alpha. This path verifies the Windows editor and a CPU frame. It also builds the Media and Director helpers. It does not install the separate Media project renderer, custom trace patches, connected providers, cross-machine dispatch or production Native Film toolchain. Use a **copy** of your project and original media. Keep the Mac export workflow for delivery.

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

## Check the same revision on Mac and Windows

Push focused changes to a branch and compare `git rev-parse HEAD` on both machines. If a checkout contains edits, leave it alone and use a separate clean checkout. Run the [Mac source checks](../README.md#build-from-a-fresh-checkout) and [Windows checks](../.github/workflows/windows.yml) on that commit. The Windows job captures an editor image, asks Bloodshot for an independent still and runs the five native package suites. A real-device pass still needs file drops, audio seek, display scaling, project recovery and a complete export.
