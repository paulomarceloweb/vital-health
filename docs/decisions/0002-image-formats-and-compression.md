# 0002 — Convert uploads to AVIF/WebP and enforce image rules in code

- **Status:** Accepted
- **Date:** 2026-12-15

## Context

WordPress accepts JPEG/PNG uploads and, by default, generates its resized copies in the same format. Admins will upload large photos straight from phones and cameras. Images are the biggest risk to our 95+ Lighthouse target, especially in the hero slider (LCP element).

## Decision

`vital-core` will own media rules, without third-party plugins:

1. Filter `image_editor_output_format` to save generated sizes as **AVIF** when the server's image library supports it, falling back to **WebP**.
2. Filter `wp_editor_set_quality` to tune compression (starting point: AVIF 70, WebP 80) and measure.
3. Lower `big_image_size_threshold` so oversized originals are scaled on upload.
4. Register only the image sizes the design needs (e.g. hero desktop/mobile at 1x and 2x) and remove unused default sizes.
5. Plugins that depend on specific images (hero slider) validate **minimum dimensions** and require **alt text** before an item can be published.

## Consequences

- ✅ Admins upload any JPEG/PNG; the site serves modern, compressed formats automatically.
- ✅ No extra plugin to configure or update.
- ⚠️ AVIF encoding needs Imagick/GD built with AVIF support on the server; we detect it with `wp_image_editor_supports()` and fall back to WebP.
- ⚠️ Existing images need regenerating (`wp media regenerate`) after changes.
