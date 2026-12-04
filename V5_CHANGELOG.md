# RIHAN GLORY V5 — REALTIME GOD MODE

## V5 additions
- Added a compact live-operations HUD to dashboard, admin, live console, and login screens.
- Reads the existing `/api/stats` endpoint every 5 seconds while the page is visible.
- Displays online accounts, total accounts, active matches, total matches, weekly glory, and server uptime.
- Added connection status, last-sync time, manual sync, hide control, and an upgrade log.
- Extended browser-local memory with session count, per-page visits, last seen, and a capped recent activity list.
- Memory stores only UI labels and timestamps; it does not capture passwords, form values, account IDs, or game credentials.

## Preserved
- `app.py`, `br_engine.py`, `guest_generator.py`, protocol modules, server routes, API logic, match behavior, and existing controls are unchanged from V4.
- All original V4 interface enhancements remain in place.
- No game/service limits, anti-cheat controls, or rate limits are bypassed or modified.

## Realtime behavior
The HUD polls the existing server stats endpoint every 5 seconds when the browser tab is visible. It is near-real-time polling, not a WebSocket push stream. If the API is unavailable, the HUD shows OFFLINE and retries.

## Match limits
Match execution remains governed by the original app and game-service configuration. This UI-only release does not make match duration or service limits infinite.
