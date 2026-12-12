# Instructions for agents

This repository holds the background stills for Kaizian's built-in themes. Every `<theme>/<file>` entry is installed by Kaizian's image build to `/usr/share/kaizian/themes/<theme>/backgrounds/<file>`.

## Rules

- Keep every still at or under **5120 px** on both width and height (5K cap: native on a 5K panel; 3840 is visibly softer there only side by side at 2x).
- Do not add non-hidden top-level directories for tooling or docs. Kaizian's build installs every `*/*` path as a theme background, so repo helper scripts live under `.github/scripts/`.
- Rename or change the extension of an existing background only in a release that says so: users' current-background links (`~/.local/state/kaizian/current/background`) name the file, and a renamed one falls back to the theme's first background. Kaizian's code names none of them.
- No wallpaper may carry Omarchy's or any other project's logo or name.
- Use `.github/scripts/prepare <file>` for every new or resized still. It downscales photographs in linear RGB with Lanczos3 to the cap, encodes WebP at **q80** with `-sharp_yuv -m 6` (on detailed photographs, no visible difference from the source at 100%, or side by side at 2x; a 42 dB PSNR target instead made re-encoded stills as large as their sources), preserves alpha channels and RGB ICC profiles with `webpmux`, and keeps lossless low-color (<= 256 colors) illustrations palette-preserved and lossless.
- Re-encode a still already within the cap only with `PREPARE_REENCODE=1 .github/scripts/prepare <file>`, which keeps the result only when it is smaller (a lossy source re-encoded loses a generation, so it must earn its place). Replacing a still with a `prepare` run from a larger original is how a still gains resolution up to the cap. A damaged still is rebuilt from an earlier, better generation of it: with `.github/scripts/dither`, or losslessly from the original pixels when those survive.
- These stills are lossless or high-quality WebP on purpose, because lossy encoding bands their gradients: `vantablack/1-twisted-stairs`, `vantablack/2-layers-deep`, `vantablack/3-layers-stacked`, `white/3-white` (lossless, dithered), `lupine/01-cherry-blossom-bokeh` (q98, dithered), `ristretto/3-industrial-moon` (q95, dithered) and `catppuccin-latte/1-color-fade` (lossless, the original PNG's pixels). Never re-encode them to save space, and when one is replaced from a larger original, rebuild it with `.github/scripts/dither` at its listed encoding rather than with `prepare`.
- Run `.github/scripts/check` before committing. CI runs it on every pull request and push to `main`.
