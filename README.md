# 🐟 Fish

*A tiny fish, a big ocean, and a story you probably weren't expecting.*

Fish is a little Android fish toy. You can drag it around, flick it, and just mess with it for a bit. But there's more going on than it first lets on.

Throw the fish into the edge of the screen and see what happens. The ocean has places to explore, little creatures, notes, and a story that slowly comes together.

> Take your time. The fish isn't going anywhere.

---

## 🌊 What's in it?

- 🐠 **A fish you can play with**. Drag it, tap it, flick it around.
- 🗺️ **Seven places to explore** as you travel through the ocean.
- 📖 **Six chapters** with narration, little animations, and discoveries.
- 📝 **Paper panels** that unfold as you find new things.
- 💬 **A narrator with a little personality**. Some lines wobble, shake, or whisper.
- 🎧 **Sounds and atmosphere** to make the ocean feel a bit more alive.
- 🫧 **A mosaic visual effect** across the scene.
- 📵 **Works offline**. No accounts, ads, or network permission.

## 🎮 How to play

1. Drag the fish around.
2. Tap it or give it a flick.
3. Throw it firmly into one of the screen edges to start the story.
4. Once you're in the ocean, pull or throw the fish sideways to move between places.
5. Explore. Things will unfold as you go.

The folded corner in the top-right is where you'll find the sound controls.

## 📱 A few details

- **Version:** 3.2.0
- **Android package:** `dev.fishtap.app`
- **Minimum Android:** Android 7.0 (API 24)
- **Architectures:** `arm64-v8a`, `x86_64`
- **Graphics:** OpenGL ES 2.0
- **Permissions:** none requested

Sound output uses AAudio, which requires Android 8.0 or newer.

## 📦 Downloads

Check the [Releases page](https://github.com/mrorbitman/fish-game/releases) for installable builds.

Android might warn you when installing an APK from outside Google Play. That's a normal warning for sideloaded apps, but only install files from a source you trust.

## 🛠️ Building it

The project is written in Rust and uses Android's native tooling.

You'll need:

- Rust 1.80 or newer, with Android targets installed
- Android NDK
- Android SDK build tools (`aapt`, `zipalign`, `apksigner`)
- Android platform `android.jar`
- Bash and the usual native build tools

Run the game tests:

```bash
cargo test --test game
```

The renderer test needs Mesa:

```bash
FISH_DUMP=/tmp/f cargo test --features host-gl --test render_host
```

Build the APK:

```bash
tools/build_apk.sh
```

The APK will be written to `dist/fish.apk`. If your Android tools are installed somewhere unusual, the build script supports these environment variables: `RUST_BIN`, `NDK_ROOT`, `NDK_SYSROOT`, `NDK_RESDIR`, and `ANDROID_JAR`.

You can also prepare optional sound assets with:

```bash
tools/prepare_assets.py <directory-containing-sound-folders>
```

## 🗂️ Where stuff lives

| Folder / file | What's inside |
| --- | --- |
| `src/story.rs` | Chapters, dialogue, and story events |
| `src/game.rs` | Game flow, narration, input, and saving |
| `src/core.rs` | Fish movement and physics |
| `src/panel.rs` | Those unfolding paper panels |
| `src/scene.rs` | Rendering and visual effects |
| `src/world.rs` | Ocean locations and creatures |
| `src/audio.rs` | Sounds and audio mixing |
| `src/android.rs` | Android app entry point |
| `android/assets/` | Creature art, fonts, and sound effects |
| `assets_src/` | Original assets and font license |
| `tests/` | Tests |
| `tools/` | Build and asset scripts |

Want to change the story? Start with `src/story.rs`. The `BEATS` data is where most of the dialogue and animation pairings live.

A few dialogue prefixes change how a line appears:

- `~` makes it wavy
- `!` makes it shake
- `_` makes it whisper

Some names also have special replies in `src/names.rs`.

## 💛 Credits & licensing

- The **Tiny5** font and its license are in `assets_src/Tiny5-LICENSE.txt`.
- The font atlas is rendered from DejaVu Serif.
- Creature art lives in `android/assets/creatures/`.
- Sound effects live in `android/assets/sfx/`.

There isn't a project-wide license in the source archive yet, so don't assume the code or other assets are free to reuse or redistribute. Check individual asset licenses before using them elsewhere.

---

<div align="center">

**Thanks for stopping by. Give the fish a little flick for us.** 🐟

</div>
