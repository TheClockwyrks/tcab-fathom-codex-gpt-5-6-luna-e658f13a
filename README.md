# Fathom

Fathom is a bioluminescent deep-sea maze chase. Explore the dark, eat plankton, manage your brightness, ping around corners, and survive three predators with different senses.

## Run

```sh
npm install
npm run dev
```

Create a static build with `npm run build`; the complete site is emitted to `dist/`. It can be served by any static file server, including from a nested path.

## Controls

Arrow keys or WASD move. Space emits sonar, Shift releases ink, Esc/P pauses, M toggles sound, and backtick toggles the diagnostic overlay. Menus use Up/Down and Enter.

The browser console exposes `window.__fathom`, including deterministic stepping, setup helpers, and JSON snapshots. See `specs/instrumentation.md` for the API contract.
