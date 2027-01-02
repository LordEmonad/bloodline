# Mac performance capture and rendering

Run these examples from the checkout after building the Mac tools. Use your own trusted input files. The Bloodshot launcher may build additional tools the first time you call it.

## Motion capture

For a trusted skinned Y-up T-pose with unique Mixamo bone names and a matching Bloodshot landmark take, install Assimp and use a fresh output directory.

    mac/bs performance mocap "$PWD/take.json" --mannequin "$PWD/actor.fbx" -o "$PWD/solved"

## Inspect a capture

Use the resulting GLB for inspection. The optional Godot check requires the entire capture directory and a local Godot installation.

    mac/bs performance verify "$PWD/solved/capture.glb"
    mac/bs performance godot-check "$PWD/solved"

## External plates

The Blender adapter requires a separately installed Baku runtime. Use only trusted projects. Scene files can reference other files on disk. Import a frozen EXR sequence with its take manifest and keep the frame directories together.

## Renderer toolchain

Bloodline verifies the full Bloodshot executable before using it. The Mach-O build metadata includes the linker and SDK versions. For the current pin, use Xcode 26.3 (17C529, linker 1230.1) with the macOS 26.5 SDK. The SDK and Xcode can be selected for the build shell without changing system settings.

Blood 0.0.23 also needs **libLLVM 19.1.5** for the renderer. Its Apple Clang fallback produces a different executable even with the same SDK and linker. The manager requests the libLLVM release backend and targets Apple M1 for this one executable. The regular compiler discovery works when the matching Homebrew library is installed.

For a clean build, use the `stage_library` block in [the Mac workflow](../.github/workflows/mac.yml) from the repository root in a fresh build checkout. Use Bash with `set -euo pipefail`, jq, and a private temporary directory in `RUNNER_TEMP`. The workflow verifies three Homebrew arm64 Sequoia bottles, extracts only the compiler libraries, and adjusts their local references under `.tools/llvm-19.1.5`. These build dependencies are separate from the shipped editor. Homebrew formula revisions are [LLVM](https://github.com/Homebrew/homebrew-core/blob/53b20ed1138c465a8b48dbaaa4e61bcf0771b1a9/Formula/l/llvm.rb), [Z3](https://github.com/Homebrew/homebrew-core/blob/ba61ce3655e695e6f997742075672c243800ae5c/Formula/z/z3.rb) and [Zstandard](https://github.com/Homebrew/homebrew-core/blob/4a15025f0c6bc3967496785282c8de0b03febd68/Formula/z/zstd.rb).

The approved binary is 5,355,494 bytes. Its SHA-256 remains `9faefe198757bbd8e0ffdda0791007f80a39c83c05e2df13725a5599d29a8e6b`. A different digest stops preparation before installation. Keep the rejected build separate and investigate the compiler backend before changing any pin.

If Xcode 26.3 is installed as `/Applications/Xcode.app` and you have the 26.5 command line tools SDK, run the following in the shell you will use for the [build](../README.md#build-from-a-fresh-checkout). Adjust the paths for your installation.

```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
export SDKROOT=/Library/Developer/CommandLineTools/SDKs/MacOSX26.5.sdk
xcodebuild -version
plutil -extract Version raw -o - "$SDKROOT/SDKSettings.json"
```

If `prepare` reports `Bloodshot host pin`, inspect the rejected binary before retrying in a fresh checkout. Preserve its digest and build metadata with your report. Never substitute the new digest for the reviewed pin.

```sh
host=.engine/target/bloodline.next/bloodline
shasum -a 256 "$host"
xcrun vtool -show-build "$host"
```

### Compare with a previously working Mac

Before running a build, keep a private copy of the working checkout and its installed renderer. Run these read-only checks at the repository root. Keep the installed file separate from any rejected candidate in `bloodline.next`.

```sh
host=.engine/target/bloodline
git rev-parse HEAD
shasum -a 256 "$host"
stat -f '%z bytes' "$host"
xcrun vtool -show-build "$host"
xcrun dwarfdump --uuid "$host"
xcodebuild -version
xcrun --sdk macosx --show-sdk-path
.tools/blood/bin/blood --version
```

Share the text results privately, omitting personal paths. The installed file and its metadata describe the old build. The selected SDK and compiler describe the current shell and may have changed since that build. Keep the executable private. A mismatch still blocks installation.
