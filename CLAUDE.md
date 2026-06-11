# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-file HTML app: a drag-and-drop tier list creator for FIFA World Cup 2026. No build step, no dependencies to install. Open `index.html` directly in any browser.

## Running the app

```
# Any of these work:
start index.html          # Windows default browser
python -m http.server     # Local dev server on :8000
npx serve .               # Alternative local server
```

## Architecture

Everything lives in `index.html` — styles, markup, and logic are inline. No bundler, no framework.

**External dependencies (CDN only):**
- `flagcdn.com/w80/{code}.png` — country flag images (ISO 3166-1 alpha-2 codes; subdivisions like `gb-eng`, `gb-sct` also supported)
- `html2canvas 1.4.1` — used only for the "Guardar imagen" export button

**State model:**
- `state` object maps each team `id` → tier key (`'S'|'A'|'B'|'C'|'D'|'F'|'pool'`)
- All rendering is done by a single `render()` call that rebuilds tier contents and the pool from scratch
- Drag source is tracked via the module-level `dragging` variable (set on `dragstart`, cleared on `dragend`)

**Key functions:**
- `makeCard(team)` — creates a draggable team card element
- `makeDropZone(el, target)` — wires `dragover/dragleave/drop` listeners to any container
- `render()` — full re-render of all tiers and the pool
- `buildTierList()` / `buildFilterBar()` — called once on init

**Teams data (`TEAMS` array):** 48 entries with `{ id, name, code, conf }`. `code` is the flagcdn ISO code. `conf` is the confederation string used by the filter chips.

## Modifying teams

To add, remove, or correct a team, edit the `TEAMS` array in the `<script>` block. The rest of the UI adapts automatically — no other changes needed.

## Save / export

`html2canvas` captures `#tierList` at 2× scale with `useCORS: true` (required because flag images come from a cross-origin CDN). The pool is intentionally excluded from the export.
