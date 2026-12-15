# Kaizian theme wallpapers

The wallpapers for [Kaizian](https://github.com/NobleDoodle/kaizian)'s built-in themes. Kaizian's image build downloads a tagged release and installs `<theme>/<name>` to `/usr/share/kaizian/themes/<theme>/backgrounds/<name>`.

Wallpapers cycle in name order, so a leading number sets their position: `everforest/1-misty-forest.webp` is Everforest's first. A theme with no wallpapers here gets a generated background from its palette.

Sources and licenses are in [CREDITS.md](CREDITS.md).

Started from [omacom/omarchy-themes-backgrounds](https://github.com/omacom/omarchy-themes-backgrounds) `v2026.12.01` (MIT; its history is kept here), without the wallpapers that carry Omarchy's logo or name and without the Anduril Bluechip theme.

## Image requirements

- **Maximum size:** 5120 px on the long edge (5K, such as `5120x2880` for 16:9): native on a 5K panel, and Qt6's WebP decoder expands full native pixels before scaling, so larger files spike shell memory and decode latency.
- **Format:** single-frame WebP (`.webp`): photographs lossy at q80 with sharp YUV, low-color illustrations and the gradient stills AGENTS.md lists lossless (or at their listed quality). A `.jpg` stays only where WebP at q80 would not be smaller. CI checks that every file matches its extension, decodes cleanly, has one frame, and stays within 5120 px.
- **Color and quality:** downscale photographs in linear RGB with Lanczos3, then encode with `cwebp -m 6 -sharp_yuv` (`-sharp_yuv` preserves saturated RGB edges on high-DPI displays). Preserve embedded RGB ICC profiles (such as Display P3 or sRGB) with `webpmux -set icc`. Keep lossless low-color (<= 256 colors) illustrations palette-preserved and lossless (`-lossless -z 9`).

## Preparing and checking backgrounds

Install ImageMagick and the WebP CLI tools (`webp` on Debian). Run `.github/scripts/prepare` on any new or updated image, then run `.github/scripts/check` before opening a pull request:

```bash
.github/scripts/prepare <theme>/<file>.webp
.github/scripts/check
```

CI runs `.github/scripts/check` on every pull request and push to `main`. Helper scripts live under `.github/scripts/` because Kaizian's build installs every `*/*` entry as a theme background.

## Releasing

Tag a release with the date, `vYYYY.MM.DD` (or `vYYYY.MM.DD.1` for a second one that day), then update `BG_VER` and `BG_SHA` in Kaizian's `chroot/desktop.sh`.
