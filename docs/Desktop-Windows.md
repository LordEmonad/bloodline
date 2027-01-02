# Bloodline for Windows

The 0.9.4 desktop preview includes Studio, Media and the 4,832-entry Library. Use Windows 10 2004 or later or Windows 11 on an x64 PC. Use copies of your work and save backups of the source media.

1. Close Bloodline. Open **Bloodline-Setup.exe** from [the Windows preview release](https://github.com/LordEmonad/bloodline/releases/tag/windows-0.9.4-preview.1). This preview is unsigned. Only approve the installer if you trust its source. Respect any device or security block.
2. Choose **Install**. Stay online while setup downloads and verifies FFmpeg. A failed download stops installation.
3. Leave **Launch Bloodline** selected and choose **Finish**. Open the app later from the desktop or Start.

## Update

Quit Bloodline, back up your project folders and original media, and run the new installer in place. Setup keeps existing projects and exports, including an edited **Into the Quiet**. The default location is `%LOCALAPPDATA%\Programs\Bloodline`. A source checkout or extracted private preview is a separate workspace. Keep it until you have verified copies of any work there.

## Scope and dependencies

Local editing, playback and rendering work without a browser. Building Native Film programs requires the [source checkout](Windows.md). The installer omits private extensions, connected providers and cross-machine dispatch.

The installer includes Microsoft's x64 Visual C++ runtime alongside Bloodline, plus wgpu-native v29.0.1.1. The FFmpeg and ffprobe files come directly from [FFmpeg-Builds](https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/tag/autobuild-2026-12-25-12-42). Setup checks the SHA-256 of the complete archive before extraction. See [credits](../NOTICE.md).

## Rebuild the installer

Use the [Windows build guide](Windows.md) to make a new private ZIP from a clean checkout. In an x64 developer shell with Blood 0.0.23, Inno Setup 6.7.3 and Visual Studio's editbin on PATH, build `setup.desktop_package.main` from the setup directory. Run the resulting tool with four arguments in order, using full paths.

1. Inno Setup's ISCC.exe
2. The new private ZIP from this build
3. Microsoft's signed x64 VC145 redistributable vcruntime140.dll, version 14.52.37029
4. An empty output folder

Review changes to pinned dependencies before updating their hashes. Only the setup executable and checksums are release assets. Do not publish a working directory or a private ZIP.
