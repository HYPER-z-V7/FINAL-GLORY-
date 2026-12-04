# RIHAN GLORY V4 — GOD MODE EDITION

## What changed
- Presentation-only V4 visual layer injected into `templates/dashboard.html`, `templates/admin.html`, `templates/index.html`, and `templates/login.html`.
- Premium black/gold palette accents, restrained glow, responsive HUD, scanline texture, scroll progress indicator, and motion accessibility.
- Browser-local Memory Core for page-visit counts, last-seen timestamp, recent non-sensitive action labels, and session scroll restoration.
- Memory JSON export and local-memory clear controls.

## Compatibility and preservation
- `app.py`, protocol buffer modules, BR engine, guest generator, requirements, routes, and server-side data logic are not modified.
- Existing HTML content and existing JavaScript behavior are retained; the V4 layer is additive.
- Memory is local to one browser profile and is not a replacement for server-side persistent database storage.

## Deployment
Deploy this ZIP using the existing Render configuration. Set a strong `ADMIN_PASSWORD`; change default portal credentials before public use.
