---
name: image-web-optimize
description: >
  Optimize images for web using ImageMagick. Converts images to webp, constrains
  dimensions, and optionally applies style adjustments (e.g. black and white / grayscale).
  Use when the user wants to batch-convert or optimize images for the web, resize photos,
  or create web-ready variants of source images.
---

# Image Web Optimize

Batch-optimize images for web delivery using ImageMagick (`magick`).

## Default behavior

1. Find all source images (jpg, jpeg, png, tiff, bmp) in the specified input directory.
2. Create an output subdirectory called `web/` inside the input directory (or a user-specified output path).
3. For each image, run a single `magick` command that:
   - Resizes to fit within **1000×1000** (or a user-specified max dimension), preserving aspect ratio (`-resize 'WxH>'`).
   - Converts to **webp** at quality **80** (`-quality 80`).
4. Output files keep the original base name with a `.webp` extension.

## Optional style adjustments

Apply any of these flags in the `magick` pipeline when requested:

- **Black and white / grayscale**: Add `-colorspace Gray` before `-resize`.
- **Sepia tone**: Add `-sepia-tone 80%`.
- **Brightness/contrast**: Add `-brightness-contrast BxC` (e.g. `10x20`).
- **Blur**: Add `-blur 0xSIGMA` (e.g. `0x2`).
- **Sharpen**: Add `-sharpen 0xSIGMA`.

Multiple style adjustments may be combined in a single command.

## Command template

```bash
mkdir -p OUTPUT_DIR && \
for f in INPUT_DIR/*.{jpg,jpeg,png,tiff,bmp}; do
  [ -f "$f" ] || continue
  name="${f##*/}"; name="${name%.*}"
  magick "$f" [STYLE_FLAGS] -resize 'MAXxMAX>' -quality 80 "OUTPUT_DIR/${name}.webp"
done
```

## Parameters to confirm or infer

- **Input directory**: Where the source images live (required).
- **Output directory**: Defaults to `INPUT_DIR/web/`.
- **Max dimension**: Defaults to `1000x1000`.
- **Quality**: Defaults to `80` (range 1–100).
- **Style adjustments**: None by default. Apply only when requested.

## Notes

- Use `>` suffix on the resize geometry so images smaller than the max are not upscaled.
- Always verify output with `ls -lh` after conversion so the user can see file sizes.
- If the user asks for a format other than webp (e.g. avif, jpg), adjust accordingly.
