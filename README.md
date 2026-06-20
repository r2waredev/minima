# Minima

A Jekyll site built with [gojekyll](https://github.com/reidransom/gojekyll).

## Prerequisites

- [gojekyll](https://github.com/reidransom/gojekyll) — the static site generator this site is built with.

Install it:

```sh
go install github.com/reidransom/gojekyll@latest
```

## Quick Start

```sh
gojekyll serve
```

The site will be available at http://localhost:4000

## Common Tasks

```sh
gojekyll serve            # Start the dev server with live reload
gojekyll serve --drafts   # Serve including draft posts
gojekyll build            # Build the site into _site/
gojekyll clean            # Remove generated files
gojekyll --help           # List all available commands
```

### New post

Create a file in `_posts/` named `YYYY-MM-DD-title.md` with front matter:

```markdown
---
layout: post
title: "My Post Title"
date: 2026-05-28
---

Post content here.
```

## Project Structure

```
_config.yml    # Site configuration
_includes/     # Reusable HTML partials
_layouts/      # Page templates
_pages/        # Static pages
_posts/        # Blog posts
_sass/         # SCSS styles
assets/        # Static assets (CSS, JS, images)
_site/         # Generated site (git-ignored)
```

## Image Utilities

Optional tools for image optimization and favicon generation:

```sh
brew install imagemagick pngquant oxipng
```

Usage:

```sh
# Optimize a PNG
pngquant --quality=65-80 --speed 1 --output image.png image.png && oxipng -o 6 --strip safe --alpha image.png

# Resize to ~1200px on the long edge
magick image.jpg -resize 1440000@ image.jpg

# Trim surrounding whitespace
magick image.png -trim +repage image.png

# Generate a multi-size favicon from an SVG or 512x512 PNG
magick logo.svg -define icon:auto-resize=16,24,32,48,64,128 favicon.ico
```

## License

MIT
