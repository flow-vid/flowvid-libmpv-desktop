# FlowVid libmpv (Windows) — license notes

This fork builds **libmpv-2.dll for Windows under LGPLv2.1+** for use in the closed-source FlowVid PC app.

- **Build is LGPL**: `compile-lgpl-libmpv.patch` adds `-Dgpl=false` to the mpv meson setup and removes all
  GPL-only FFmpeg components: encoders **x264, x265, davs2**; protocols **libssh, libsrt, libdvdnav,
  libdvdread**; filters **librubberband, libzvbi**; **avisynth**. FFmpeg is statically linked under LGPLv3.
- **No decoder is removed** — H.264/HEVC/AV1/VP9 are FFmpeg-native (LGPL), libass is ISC, libplacebo
  (HDR/scaling/deband) stays. Playback + FlowVidPC's high-quality mpv profile are unaffected.
- **Compliance**: shipped as a dynamic `libmpv-2.dll` the user can replace; corresponding source =
  this repo (CI) + `flow-vid/flowvid-libmpv-windows-recipe` (recipe, version-pinned; see its `VERSIONS.md`).
- **Pins**: mpv `v0.42.0` and FFmpeg `n9.0.2` on both platforms. Windows: see the recipe's `VERSIONS.md` (the recipe
  is pinned at the wired `ref:` in the workflows). Linux: the `env:` block of `libmpv-linux.yml`.
- **Networking**: both builds use `-Dlibcurl=disabled`, so http(s) goes through FFmpeg as before.

Upstreams: CI automation forked from `zhongfly/mpv-winbuild`; recipe forked from
`shinchiro/mpv-winbuild-cmake`. mpv/FFmpeg are official upstream sources, compiled by us.
