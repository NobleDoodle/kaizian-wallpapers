# Instructions for agents

This repository holds the background stills for Kaizian's built-in themes. Every `<theme>/<file>` entry is installed by Kaizian's image build to `/usr/share/kaizian/themes/<theme>/backgrounds/<file>`.

## Rules

- Keep every still at or under **6144 px** on both width and height (6K cap).
- Do not add non-hidden top-level directories for tooling or docs. Kaizian's build installs every `*/*` path as a theme background, so repo helper scripts live under `.github/scripts/`.
- Never rename or change the extension of an existing background: themes and users' current-background links (`~/.local/state/kaizian/current/background`) name them.
- No wallpaper may carry Omarchy's or any other project's logo or name.
- Use `.github/scripts/prepare <file>` when adding or resizing stills larger than 6144 px. It downscales photographs in linear RGB with Lanczos3, encodes WebP with `-sharp_yuv -m 6` targeting >= 42 dB PSNR, preserves alpha channels and RGB ICC profiles with `webpmux`, and keeps lossless low-color (<= 256 colors) illustrations palette-preserved and lossless.
- Do not re-encode stills that are already at or under 6144 px. Replacing one with a `prepare` run from a larger original is not a re-encode, and is how a still gains resolution up to the cap. The one exception is rebuilding a damaged still from an earlier, better generation of it: with `.github/scripts/dither`, or losslessly from the original pixels when those survive.
- These stills are lossless or high-quality WebP on purpose, because lossy encoding bands their gradients: `vantablack/1-twisted-stairs`, `vantablack/2-layers-deep`, `vantablack/3-layers-stacked`, `white/3-white` (lossless, dithered), `lupine/01-cherry-blossom-bokeh` (q98, dithered), `ristretto/3-industrial-moon` (q95, dithered) and `catppuccin-latte/1-color-fade` (lossless, the original PNG's pixels). Never re-encode them to save space, and when one is replaced from a larger original, rebuild it with `.github/scripts/dither` at its listed encoding rather than with `prepare`.
- Run `.github/scripts/check` before committing. CI runs it on every pull request and push to `main`.
