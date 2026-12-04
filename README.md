# RIHAN GLORY V4 — GOD MODE EDITION

Render deployment configuration is included in `render.yaml`.

For Bengali instructions, read [`RENDER_DEPLOY_BN.md`](RENDER_DEPLOY_BN.md).

Dependencies are pinned to match the bundled generated Protocol Buffer modules (`protobuf==7.35.1`). The unused `blackboxprotobuf` dependency has been removed to avoid resolver conflicts.

Keep credentials and tokens out of Git. Render Free filesystem is ephemeral; JSON data may be lost on restart/redeploy.

## RIHAN owner login
- Portal username: `RIHAN`
- Portal password: `RIHANX`
- Admin panel password: `RIHANX` (Render `ADMIN_PASSWORD` environment variable)

Change the default password after first login. The owner account is initialized automatically and old `rai` owner records are migrated to `rihan`.


## V4 visual and quality-of-life layer
- Adds a consistent black-and-gold GOD MODE visual overlay across the dashboard, admin, indexer, and login pages.
- Adds subtle scanline styling, scroll progress, responsive floating status HUD, and reduced-motion support.
- Adds a browser-local Memory Core that tracks page visits and non-sensitive button labels, plus JSON export and local-memory clearing.
- Remembers scroll position for the current browser session.
- Existing Python routes, game/indexing logic, API behavior, account flows, and existing page features are preserved.

### Memory scope
The V4 Memory Core is browser-local (`localStorage` / `sessionStorage`); it is not a cloud database and does not persist across browsers or devices. It does not store passwords, form values, tokens, or game account credentials. Existing server-side JSON storage remains unchanged. For durable multi-device memory, configure persistent server storage or a database separately.

### Security reminder
Change the default portal/admin password before public deployment. Set a strong `ADMIN_PASSWORD` environment variable in Render and avoid committing credentials or token files.


## V5 REALTIME GOD MODE
See `V5_CHANGELOG.md` for the live HUD, 5-second metrics polling, browser-local memory additions, and preserved backend behavior.
