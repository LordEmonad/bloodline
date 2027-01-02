# Credits and scope

Bloodline is published by **The Emonad Foundation**. The [MIT license](LICENSE) covers the Foundation's original source code, including the editor, build tools, tests and original example programs. A contributor's upstream license and attribution stay with their work.

## Files in this checkout

- The [Lucide distribution](assets/lucide/LICENSE) supplies the icon font and codepoint map. Its ISC and MIT notices remain with the files.
- The Foundation's Bloodline identity graphics, thumbnails, timeline strips and sample waveform audio support the editor and its procedural starter scene. Identity artwork is drawn in [Blood](studio/identity.blood). The sample film is defined in [the renderer](film/bloodline.blood). The code license does not grant permission to represent a fork as an official Foundation product.
- The supplied [EMO mark](assets/film/emo-mark.svg) represents The Emonad Foundation. The Interface scene uses Bloodline and Bloodshot output. The five `game` texture atlases contain frames of **Into the Quiet** rendered by Bloodline. The Interface scene’s Media screen shows the same film. The six timeline sheets show the procedural lens sequence.
- The [README gallery](docs/images/) contains captures of Bloodline’s Media, Studio and Native Film workspaces, four stills rendered from [Butterfly](native/Butterfly/film.blood) and [Underwater](native/Underwater/film.blood), and a [social preview](docs/images/social.png) composed from Foundation artwork and rendered frames. The Media capture shows a separate edit of the model reel.
- Raw footage, gameplay captures, narration, instrument banks, private pairing software and personal project files are excluded. References in test data to development media describe fixtures. They do not supply the media.

## Separately obtained components

| Dependency | Use | License and notices |
| --- | --- | --- |
| [Blood compiler 0.0.23](https://github.com/anomalyco/blood/releases/tag/v0.0.23) and [source](https://github.com/anomalyco/blood/tree/f3fc22cb0beab5bef698feaf274a7d472deb61af) | Compiler, standard store and UI packages | MIT, Anomaly. See the extracted LICENSE, THIRD-PARTY-NOTICES.md and UNICODE-LICENSE.txt. |
| [Bloodshot editor host](https://github.com/anomalyco/bloodshot/tree/ff7732d4d40683674059ffa9d87e336167136947) | Studio film and media project tools | MIT, Anomaly. See LICENSE and THIRD-PARTY-NOTICES.md in the extracted tree. |
| [Bloodshot native host](https://github.com/anomalyco/bloodshot/tree/77da20a60cdfb62350a8d5d530d8c4bfa17f0304) | Native Film and the searchable library | MIT, Anomaly. See LICENSE and THIRD-PARTY-NOTICES.md in the extracted tree. |
| FFmpeg and ffprobe | Encoding, decoding and validation | Developer checkouts use a local installation. The [standalone preview](docs/mac-preview.md) supplies separate FFmpeg 9.0.2 GPL programs with x264, x265 and zimg. The DMG includes their corresponding sources and build instructions. See the Media directory inside the app's Notices folder for licenses. |
| Apple developer tools and frameworks | Platform integration, rendering and signing | Installed separately under Apple's terms. |

[Source pins](mac/manage/sources.blood) specify the downloads. [Staging](setup/mac_packages.blood) preserves absolute links across local Media revisions by changing a path serializer in the private editor host checkout. Generated catalogs, compiled hosts, and the modified checkout are outside the Git archive.

## Blood Sound

The sound browser uses synthesis code and acoustic data from [anomalyco/blood-sound at 3be3a7b](https://github.com/anomalyco/blood-sound/tree/3be3a7b7a160556f5261d4147f1c049e93038b68). See the [MIT license](studio/sounds/LICENSE) and [third-party credits](studio/sounds/THIRD-PARTY-NOTICES.md). The browser and model adapters are local changes.
