<div align="center">

# 🐟 Fish

### A tiny fish. A quiet ocean. A story waiting underneath.

*A little interactive fish toy that slowly becomes a chaptered underwater story.*

![Version](https://img.shields.io/badge/version-3.2.0-4b9bd8?style=for-the-badge)
![Platform](https://img.shields.io/badge/platform-Android-3caa68?style=for-the-badge&logo=android&logoColor=white)
![Written in Rust](https://img.shields.io/badge/written%20in-Rust-ce6b45?style=for-the-badge&logo=rust&logoColor=white)
![Offline](https://img.shields.io/badge/works-offline-64748b?style=for-the-badge)

</div>

---

## 🌊 About

**Fish** begins as a small, tactile fish toy. Drag it, flick it, and explore the ocean. As you play, the fish leads you through a quiet story told with self-typing narration, animated paper panels, discoveries, and sound.

There are no accounts, ads, or network features in the app. The Android manifest requests **no permissions**.

## ✨ Features

- **Tactile fish movement** — drag, tap, and flick the fish around the scene.
- **A story hidden in the ocean** — throw the fish into an edge to begin.
- **Seven places to discover** — travel sideways through the ocean as the story opens new areas.
- **Six chapters** — story lines pair with animations and visual effects.
- **Animated paper panels** — maps and notes unfold as you discover places.
- **Characterful narration** — lines can appear wavy, shaky, or whispered.
- **Sound and atmosphere** — a small sound bank with variations and ambient audio.
- **Mosaic visual filter** — applies across the scene.
- **Offline by design** — no network permission is declared.

## 🎮 How to play

1. **Drag** the fish to move it.
2. **Tap or flick** to interact with it.
3. **Throw it firmly into an edge** to begin the story.
4. Once in the ocean, **pull or throw the fish sideways** to travel between places.
5. Explore each location as its map and story panels unfold.

The folded corner in the top-right opens the sound controls.

## 📱 Compatibility

| Detail | Value |
| --- | --- |
| App version | `3.2.0` |
| Android package | `dev.fishtap.app` |
| Minimum Android | Android 7.0 (API 24) |
| Target Android | API 33 |
| Architectures | `arm64-v8a`, `x86_64` |
| Rendering | OpenGL ES 2.0 |
| Android entry point | `NativeActivity` |
| Network / permissions | No permissions requested |

Sound output uses AAudio and requires Android 8.0 or newer.

## 📦 Downloads

Installable builds will be published in the repository's **Releases** section.

> Android may show a warning when installing an APK downloaded outside Google Play. Only install builds from a source you trust.

## 🛠️ Build from source

### Requirements

- Rust toolchain (Rust 1.80 or newer, with Android targets installed)
- Android NDK
- Android SDK build tools (`aapt`, `zipalign`, `apksigner`)
- Android platform `android.jar`
- Bash and the usual native build tools

### Run the tests

```bash
cargo test --test game
```

The off-screen renderer test requires Mesa:

```bash
FISH_DUMP=/tmp/f cargo test --features host-gl --test render_host
```

### Build the Android APK

```bash
tools/build_apk.sh
```

The script writes the APK to `dist/fish.apk`. Set `RUST_BIN`, `NDK_ROOT`, `NDK_SYSROOT`, `NDK_RESDIR`, and `ANDROID_JAR` when your local toolchain differs from the script's defaults.

To prepare optional sound assets from unpacked sound packs:

```bash
tools/prepare_assets.py <directory-containing-sound-folders>
```

## 🗂️ Project structure

| Path | What lives there |
| --- | --- |
| `src/story.rs` | Chapters, dialogue, triggers, and story beats |
| `src/game.rs` | Game flow, camera, narration, discoveries, input, and saving |
| `src/core.rs` | Fish physics, swimming cycle, and body deformation |
| `src/panel.rs` | Panel placement, unfolding, pinning, and dragging |
| `src/scene.rs` | GLES2 rendering, fish mesh, text, paper, and Mosaic layer |
| `src/world.rs` | Ocean locations and creatures |
| `src/audio.rs` | Sound bank, variants, and mixer |
| `src/aaudio.rs` | Android audio output |
| `src/orientation.rs` | Android orientation handling |
| `src/android.rs` | NativeActivity lifecycle and frame loop |
| `android/assets/` | Creature art, font atlas, and sound effects |
| `assets_src/` | Original source assets and font license |
| `tests/` | Game and rendering tests |
| `tools/` | Build and asset preparation scripts |

### Writing story content

Story content and animation pairings are defined in `src/story.rs`. The `BEATS` data is the main place to look when adding or editing story lines.

Some lines use a prefix to change their presentation:

- `~` — wavy
- `!` — shaking
- `_` — whispering

Some names have special replies defined in `src/names.rs`.

## 📜 Credits & licensing

- **Tiny5** font is included with its license in `assets_src/Tiny5-LICENSE.txt`.
- The font atlas is rendered from DejaVu Serif.
- Creature image assets are stored in `android/assets/creatures/`.
- Sound effects are included under `android/assets/sfx/`.

A project-wide license is not included in the supplied source archive. Until one is added by the project owner, do not assume the source code or non-font assets are available for unrestricted reuse. Individual asset licenses and attributions should be checked before redistribution.

---

<div align="center">

*Thanks for visiting this little corner of the ocean.*  
**Take it slow. There's plenty to discover.** 🫧

</div>
