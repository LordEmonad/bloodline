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

Bloodline verifies the full Bloodshot executable before using it. The Mach-O build metadata includes the linker and SDK versions. For the current pin, use Xcode 26.3 (17C529, linker 1230.1) with the macOS 26.5 SDK. Both can be selected for the build shell without changing system settings.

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
