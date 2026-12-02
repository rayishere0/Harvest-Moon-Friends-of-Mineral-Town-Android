# App icon — placeholder

The `mipmap-*/` directories are intentionally empty. The icon must be
**original art** — never the retail box art or any Nintendo / Marvelous
assets.

Direction (Ray's call): a simple fresh harvest-moon / farm motif, or a
text monogram. The manifest references it as `@mipmap/ic_launcher`
(+ `@mipmap/ic_launcher` roundIcon). Provide the standard adaptive-icon
set (WL4 pattern):
- `mipmap-anydpi-v26/ic_launcher.xml` (adaptive icon: foreground + background)
  + `values/ic_launcher_background.xml`
- Legacy PNGs at all densities: `mipmap-mdpi` (48×48), `mipmap-hdpi` (72×72),
  `mipmap-xhdpi` (96×96), `mipmap-xxhdpi` (144×144), `mipmap-xxxhdpi` (192×192)

minSdk is 28, so adaptive icons always apply. The engine res dir
(`gbarecomp/platform/android/res`) never had an icon; the game res dir is
the sole source.

This file is a scaffold note, not part of the app — delete it when the
real icon lands.
