# FoMT Android Port — DRAFT SCAFFOLD

**Status: DRAFT. Not a finished port. Not in the repo. Not pushed. Not a PR.**

This is the shape of the Android project for Ray's Harvest Moon: Friends of Mineral Town
native Android port (gbarecomp static recompilation), for review before anything goes
to a branch. The full reasoning, version pins, and ordered steps are in the companion
plan: [`../ANDROID_PLAN.md`](../ANDROID_PLAN.md).

## What is here

```
scaffold/
  README.md                      # this file
  android/
    build.gradle                 # root: AGP 8.10.1 (WL4 pattern, unchanged)
    settings.gradle              # rootProject.name = "HarvestMoonFoMT"
    gradle.properties            # memory caps (WL4 pattern, unchanged)
    gradle/wrapper/gradle-wrapper.properties   # Gradle 8.11.1
    app/build.gradle             # THE key file: ext.gbaGame map with FoMT values
    game_android.toml            # Android runtime variant of the game TOML
    README.md                    # build / run / validate instructions (FoMT)
    app/src/main/res/values/strings.xml        # app_name
    app/src/main/res/mipmap-{mdpi,hdpi,xhdpi,xxhdpi,xxxhdpi}/   # legacy icon PNGs (empty — see below)
    app/src/main/res/mipmap-anydpi-v26/ + values/ic_launcher_background.xml  # adaptive icon (empty — see below)
```

## What is deliberately NOT here

- **No `gradlew` / `gradlew.bat` / wrapper jar.** These are standard Gradle bootstrap
  files, identical in every Gradle project. Generate them once in `android/` with:
  `gradle wrapper --gradle-version 8.11.1` (needs a Gradle install), or copy them
  from any existing Gradle project. They are not FoMT-specific and are not reviewed here.
- **No app icon.** The `mipmap-*/` directories are empty placeholders. The icon must
  be **original art** (never the retail box art / Nintendo assets). Ray's call on the
  design — a simple harvest-moon / farm motif drawn fresh, or a text monogram.
  The manifest references it as `@mipmap/ic_launcher` (+ `@mipmap/ic_launcher`
  roundIcon). Provide the standard adaptive-icon set (WL4 pattern):
  `mipmap-anydpi-v26/ic_launcher.xml` + `values/ic_launcher_background.xml`,
  plus legacy PNGs at all densities (`mipmap-mdpi` 48×48, `mipmap-hdpi` 72×72,
  `mipmap-xhdpi` 96×96, `mipmap-xxhdpi` 144×144, `mipmap-xxxhdpi` 192×192).
  minSdk is 28, so adaptive icons always apply. The engine res dir never had an
  icon; the game res dir is the sole source.
- **No Java/Kotlin, no AndroidManifest.xml, no JNI code.** All of that is engine-owned
  (`gbarecomp/platform/android/`) and is applied from the submodule — see the plan §2.
  FoMT does not copy or fork the engine shell.
- **No ROM, no BIOS, no generated code, no `.sav`.** Never in the scaffold, never in
  the repo. The player supplies their own ROM + BIOS at first-run setup (SAF).
- **No `variants/fomt/game_android.toml`.** The plan resolves the LAYOUT.md dual
  listing to ONE file: `android/game_android.toml` (WL4 pattern). Do not maintain two.

## Decisions Ray still owes (before this lands on a branch)

1. **`applicationId`** — the scaffold uses `com.ray.fomt` as a placeholder.
   Ray's call (his own reverse-domain, e.g. `com.ray.fomt` or another).
2. **App icon** — original art direction (see above).
3. **`versionName`** — scaffold starts at `0.1.0`; Ray's call when the first
   release is cut.

## How this becomes a branch (after review)

1. Copy `scaffold/android/` → `<repo>/android/` on a feature branch
   (e.g. `android-port-scaffold`).
2. Generate the Gradle wrapper files in `<repo>/android/` (`gradle wrapper`).
3. Add the app icon into `app/src/main/res/mipmap-*/`.
4. Wire native saves: one line in `src/main.cpp`
   (`opts.launcher_native_save_managed_externally = true`) — see plan §6.
5. Extend `tools/regen.sh` to stamp `game_android.toml` + `app/build.gradle`
   (its own comment already flags this) — see plan §8 step 3.
6. Build debug, install, run the setup-screen smoke test — see `android/README.md`.
7. Open the PR with an **EMPTY body** (Ray's standing rule).

## Key values (all verified against the repo + WL4 template)

| Value | FoMT | Source |
|---|---|---|
| ROM SHA-1 | `a2fc3574f0a65a4fcf7682fb274b9d7eebdef963` | `src/fomt_rom_identity.h` |
| ROM size | 8,388,608 (8 MiB) | ROM is 8 MiB |
| BIOS SHA-1 | `300c20df6731a33952ded8c436f7f186d25d3492` | `variants/fomt/game.toml` |
| BIOS required | **true** (WL4: false) | PROBE.md §6.7 — LLE BIOS is the default path |
| Save | `saves/fomt_usa.sav`, 32,768 bytes | 2 slots × 0x3FEC + 0x28 = 0x8000 |
| Orientation | landscape-locked | WL4 pattern; GBA is landscape |
| NDK / CMake / AGP / Gradle | 27.1.12297006 / 3.22.1 / 8.10.1 / 8.11.1 | WL4-proven pins |
| ABIs | release `arm64-v8a`; debug adds `x86_64` | `gbarecomp-app.gradle` |
| minSdk / targetSdk / compileSdk | 28 / 35 / 35 | `gbarecomp-app.gradle` |
