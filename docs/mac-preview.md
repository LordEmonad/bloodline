# Bloodline Mac preview

This disk image targets Apple silicon and macOS 15 or later. Allow 2 GB free plus room for your films and renders. Keep a backup of any work you care about.

## Install in Finder

1. Quit the previous preview. Open the DMG and drag **Bloodline** to **Applications**. If you have a different Bloodline installation, keep both or place the preview in a separate folder.
2. Eject the disk image and open the copied app. This preview has an ad hoc signature. macOS can block it because it lacks Developer ID signing and Apple notarization. Verify the source and checksum before deciding whether to proceed. [Apple explains the warning and available options](https://support.apple.com/guide/mac-help/open-a-mac-app-from-an-unknown-developer-mh40616/mac).
3. The first launch prepares the local workspace. Open Studio to edit a sample or Media to import footage. No Terminal, Homebrew or account is required for local editing and export. Building new Blood programs in Native Film also requires Apple developer tools.

In Finder, use **Go → Go to Folder** to locate your projects and exports.

```text
~/Library/Application Support/org.emonad.bloodline/Preview.noindex/Bloodline
```

The preview has its own identity, `org.emonad.bloodline.preview`. It leaves other Bloodline installations and source checkouts alone. Quit before replacing the app. On a new runtime, the helper locks the workspace, verifies the new files and replaces only its managed directories. Projects, exports, modules, native films, examples and editor state stay in place. Previous managed directories remain under the adjacent `Update-*` folder. Avoid editing managed files. Changes invalidate the runtime check.

This build supports local workflows. PC pairing and private production services are offline. External capture tools, private banks and online provider clients are separate.

## Build the disk image

Start with a **clean** archived source tree. Use the [Mac build instructions](../README.md#build-from-a-fresh-checkout) through `prepare`, `build` and `check`. Never stage from a personal workspace. The standalone mode keeps the approved renderer digest and validates its code signature without re-signing it. The original `bundle` command remains for private sibling layouts.

Stage the following inputs at `../MediaKit.noindex` alongside the clean Bloodline checkout. These are release inputs outside Git.

- `bin/ffmpeg` and `bin/ffprobe` must be signed arm64 programs with only system dylibs. Use the build instructions and pkg-config templates from **Media Sources** on the preview disk.
- `Sources/` contains the contents of **Media Sources**. It must include Build.txt, x264.pc, x265.pc, zimg.pc and the four source archives below.
- `Notices/` contains the license and credit files from `Bloodline.app/Contents/Resources/Notices/Media`. Copy the disk's Read Me.txt to the root of the staging folder. Review notices and versions on every update.

| Source | SHA-256 |
| --- | --- |
| [ffmpeg-9.0.2.tar.xz](https://ffmpeg.org/releases/ffmpeg-9.0.2.tar.xz) | `8c3850283eb25fa026482078a04051e0be17347b09ef81a0849bec15a96e002e` |
| [x264-r3222.tar.gz](https://code.videolan.org/videolan/x264/-/commit/b35605ace3ddf7c1a5d67a2eb553f034aef41d55) | `4587350d982daabde96848d7bddcb7a3c7d624b5445dcf36ceb4cf3d89f84afe` |
| [x265_4.3.tar.gz](https://github.com/Multicorewareinc/x265/releases/download/4.3/x265_4.3.tar.gz) | `83c53e4c8bbb8f1e33ed59e10a7d621d1d7801ca853910c3eb41f038b8ffb121` |
| [release-3.0.6.tar.gz](https://github.com/sekrit-twc/zimg/archive/refs/tags/release-3.0.6.tar.gz) | `be89390f13a5c9b2388ce0f44a5e89364a20c1c57ce46d382b1fcc3967057577` |

The x264 archive uses the linked revision and the prefix `x264-r3222/`. Keep the corresponding sources with the GPL programs on every redistributed image. Bloodline runs these programs as separate processes.

```sh
./mac/manage-tools standalone
codesign --verify --deep --strict ../Image.noindex/Bloodline.app
hdiutil create -volname 'Bloodline Preview' -fs HFS+ -format UDZO -srcfolder ../Image.noindex ../Bloodline.dmg
hdiutil verify ../Bloodline.dmg
(cd .. && shasum -a 256 Bloodline.dmg > Bloodline.dmg.sha256)
```

Inspect the image and payload for local paths, secrets, caches, unexpected executables and unlicensed media. Use a disposable home with only system tools on PATH. Mount the DMG read-only, copy the app out, eject, verify the signature and launch. Repeat with a prior preview and compare the hashes of a saved edit, exported movie, user film and preferences. Run the [editor regression](regression.md) on a separate fresh extraction of the sealed Runtime.zip. Keep the test data and standalone renderer private.
