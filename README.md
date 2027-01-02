<p align="center"><img src="assets/bloodline.png" width="48" alt=""></p>

<h1 align="center">Bloodline</h1>

<p align="center"><strong>Light a scene, animate it and cut it into your film.</strong><br>
Written in <strong>Blood</strong> by The Emonad Foundation · Local rendering with <a href="https://github.com/anomalyco/bloodshot">Bloodshot</a></p>

<p align="center">
  <a href="docs/Windows.md"><img src="docs/build-windows.svg" width="268" alt="Build for Windows x64 (source preview)"></a>
  <a href="#build-from-a-fresh-checkout"><img src="docs/build-mac.svg" width="268" alt="Build for Mac with Apple silicon (source alpha)"></a>
</p>

<p align="center">
  <a href="docs/Windows.md#preview-scope">Windows limits</a> &nbsp;·&nbsp;
  <a href="#example-films">Example films</a> &nbsp;·&nbsp;
  <a href="#make-a-first-cut">Make a first cut</a> &nbsp;·&nbsp;
  <a href="LICENSE">MIT license</a>
</p>

Both buttons open source build guides. There are no public installers for this version.

> [!WARNING]
> **Bloodline is in early development.** Expect bugs and possible changes to the project format. Work on copies, keep separate backups of your projects and original media, and check the full export before delivery.

[![Bloodline Media with a clockwork butterfly at frame 583, three picture clips and the selected Bloodsynth audio track](docs/images/editor.jpg)](docs/images/editor.jpg)

**Media** · The butterfly reel at 60 fps. Three picture clips share a [Bloodsynth](#scoring-the-trailer-with-bloodsynth) track. Selecting the track opens its gain control on the right.

| Studio | Native Film |
| :--- | :--- |
| [![Studio showing a suspended crystal, three lights and the shot timeline](docs/images/stage.png)](docs/images/stage.png) | [![Native Film with the FirstLight source, five local films and build controls](docs/images/native.png)](docs/images/native.png) |
| Adjust the lights in the inspector, set keyframes and preview the shot. | Inspect a film’s Blood source, build it and verify the take before rendering. |

## Add a sound at the playhead

Bloodline 0.9.4 adds **717 sounds and presets** from [Blood Sound](https://github.com/anomalyco/blood-sound). In **Media**, open a video, move to a frame and click **Sounds** next to **Director**. Choose Models, Drums or Foley, then pick a family. Use the arrows to browse longer lists.

Set the duration, pitch, intensity and room or tape setting. Click **Preview** to listen and **Add at frame** to place the clip. Undo and redo work on these edits. Keep the 48 kHz stereo WAVs in `exports/Blood Sound` with the cut when moving a project.

[Browse the 717 choices](docs/Blood-Sound.csv) by family and page. The Rack slot and score key columns link the same sounds to [Bloodsynth](https://github.com/LordEmonad/bloodsynth). No separate synth installation is needed.

## Example films

Both films ship as editable Blood programs. Open **Native Film** and choose a film to inspect its source.

**Before you build**, review the code, including any AI-generated changes. Native films run on your Mac with your account’s permissions. [Only build films you trust.](SECURITY.md#trust-boundary)

Select **Build film…**, then **Verify**. Use **Render still** to check a frame, or **Render MP4** and **Open in Media** to start cutting.

### [Butterfly](native/Butterfly/film.blood) · 20 seconds

Four camera angles show the same five seconds of flight. The close-up reveals a turning dial between the wings. The program checks the gap between the dial and all 48 vanes at 2,401 points in the motion.

<p>
  <a href="docs/images/butterfly.jpg"><img src="docs/images/butterfly.jpg" width="49%" alt="Clockwork butterfly with outstretched enamel wings"></a>
  <a href="docs/images/mechanism.jpg"><img src="docs/images/mechanism.jpg" width="49%" alt="Close-up of the rotating dial between the wing roots"></a>
</p>

### [Underwater](native/Underwater/film.blood) · 8 seconds

A wave travels down the koi’s body to its tail. Four seconds in, the camera cuts to a jellyfish whose glowing tentacles trail each pulse of the bell.

<p>
  <a href="docs/images/koi.jpg"><img src="docs/images/koi.jpg" width="49%" alt="Porcelain koi with overlapping red, pearl and gold scales"></a>
  <a href="docs/images/medusa.jpg"><img src="docs/images/medusa.jpg" width="49%" alt="Bioluminescent jellyfish with a scalloped dome and trailing filaments"></a>
</p>

<details>
<summary>Render the four gallery frames</summary>

After building both films in Bloodline, run these commands from the checkout. They sample the films at 60 fps and write 4K PNGs to a new directory. The gallery uses 1080p copies.

```sh
(
set -eu
out="$(mktemp -d "${TMPDIR:-/tmp}/bloodline-stills.XXXXXXXX")"
printf 'Stills go to %s\n' "$out"
cd .native-engine
../native/Butterfly/film --fps 60 --size 3840x2160 --scale 1 --stills "$out/Butterfly" --at f142,f580
../native/Underwater/film --fps 60 --size 3840x2160 --scale 1 --stills "$out/Underwater" --at f114,f337
)
```

</details>

## Scoring the trailer with Bloodsynth

We scored the Bloodline trailer in [Bloodsynth](https://github.com/LordEmonad/bloodsynth), The Emonad Foundation’s sound design studio written in Blood. We timed the cues to picture, exported six stereo WAVs and mixed them in Bloodshot with the clicks of the butterfly’s mechanism and the rush of water around the jellyfish.

To score your own cut, export a WAV from Bloodsynth. In Bloodline, open **Media**, move the playhead to the first frame of the cue and choose **Add audio**. Select the WAV, then adjust the new track’s gain.

For films written in Blood, [Bloodshot’s shared audio workflow](https://github.com/LordEmonad/bloodsynth/blob/main/docs/Shared-audio.md) also lets you turn events such as collisions into editable Bloodsynth cues using a compatible build.

## Mac source alpha

The Mac alpha targets Apple silicon. Bloodline's own application, helpers, tests and build tools are written in Blood. The build also uses the Blood toolchain, two pinned Bloodshot checkouts, the upstream variable-speed C helper, Apple frameworks and FFmpeg. See [credits and scope](NOTICE.md).

The supported path is local editing, preview, project recovery, Native Film and export. No AI account or second computer is needed. The Director's online providers require a separately installed compatible OpenCode client at `mac/runtime/bin/opencode` and your own credentials. This checkout omits PC pairing, development-only capture and plate services, private sound banks and production footage. The offline coordinator rehearsal requires the private Premiere cut and its exact media manifest. The [Windows Studio preview](docs/Windows.md) has a smaller feature set.

**Have the Mac preview DMG?** [Install with Finder](docs/mac-preview.md). The app includes its media tools. This preview uses an ad hoc signature and has no Apple notarization. The Homebrew and Git steps below apply to building from source.

## Build from a fresh checkout

Use an Apple silicon Mac with Xcode and the command line tools, Git and Homebrew. Development verification used macOS 26.5.2, Xcode 26.3 (17C529), the macOS 26.5 SDK and FFmpeg 9. The renderer checksum depends on the linker and SDK versions. [Check your toolchain](docs/mac-tools.md#renderer-toolchain) before building. Install `brew install ffmpeg-full` if needed. Several media tools use `/opt/homebrew/opt/ffmpeg-full/bin` directly. Allow several GB for tools, compiler caches and exports.

Clone into a new directory named **Bloodline** beneath a directory ending in **.noindex**. This keeps development bundles separate from installed apps.

```sh
git clone https://github.com/LordEmonad/bloodline.git "$HOME/Developer/bloodline.noindex/Bloodline"
cd "$HOME/Developer/bloodline.noindex/Bloodline"
```

Run this block once from the checkout. It downloads the compiler, checks the archive before extraction, builds the supervisor and fetches [three pinned source archives](mac/manage/sources.blood). It builds the hosts, indexes the library, builds the editor and runs the offline suite.

```sh
(
set -eu
mkdir -p .tools/blood/bin
curl -q --proto '=https' --proto-redir '=https' -fsSL --retry 3 -o .tools/compiler.tar.gz https://github.com/anomalyco/blood/releases/download/v0.0.23/blood-0.0.23-macos-arm64.tar.gz
printf '%s\n' 'f211878a859e2c230a952092a10b07979783afc18d68ab321f4ea927c3e34355  .tools/compiler.tar.gz' | /usr/bin/shasum -a 256 -c -
tar -xzf .tools/compiler.tar.gz -C .tools/blood/bin
export BLOOD_BIN="$PWD/.tools/blood/bin/blood"
export BLOOD_STD_STORE="$PWD/.tools/blood/bin/std-store"
(cd mac/manage && "$BLOOD_BIN" build manage.main -o ../manage-tools)
./mac/manage-tools fetch
./mac/manage-tools prepare
./mac/manage-tools build
./mac/manage-tools check
)
```

After the initial setup, run `./mac/manage-tools build` for application changes and `./mac/manage-tools check` for the offline suite. Run `prepare` again when changing staging or the renderer. A renderer change requires reviewing the pinned host digest. On a digest mismatch, preserve the log and use a clean checkout to investigate.

## Make a first cut

1. Start `./Bloodline`. A fresh workspace opens **Into the Quiet**, a three-shot cut. A [reference copy](examples/Into%20the%20Quiet/project.blood) is included.
2. Scrub the timeline, change the light on a shot and undo the edit. Verify the saved revision before exporting. Your working cut lives under `projects/` and deliveries go to `exports/`.
3. In **Native Film**, inspect [First Light](native/FirstLight/film.blood), build it and verify the 96-frame film. Try the sweep and glow controls.

For a local development bundle, run `./mac/manage-tools bundle` once. Keep `Bloodline.app` next to its matching `Bloodline` checkout. It is ad hoc signed, uses the adjacent runtime and refuses to replace an existing bundle. Do not move the bundle alone.

## Recover an earlier save

Quit the editor. If the cut has a valid `project.previous`, restore it into an unused name.

```sh
./Bloodline --recover-project "Into the Quiet" "Recovered cut"
```

The original folder remains untouched. A failed write can leave a reserved folder with a hidden temporary file. Keep that folder for inspection and retry with another name. Back up projects, source media and exports independently of Git.

See the [regression guide](docs/regression.md), [Mac tools](docs/mac-tools.md), [contribution guide](CONTRIBUTING.md) and [security reporting instructions](SECURITY.md).

## License

[MIT](LICENSE) © 2026 The Emonad Foundation. See [third-party notices and asset scope](NOTICE.md).
