# Tank Log 🐟

**Water tests, trends, water changes, and an honest "are you cycled yet?" — the aquarium journal that's free because it's forty lines of math, not a subscription.**

## Why
The incumbent (Aquarimate) is a comprehensive paid app whose own marketing says it replaces "pen and paper or spreadsheets" — which is what the free side of the hobby actually uses. And the single most repeated beginner moment on r/Aquariums is posting a hand-made spreadsheet chart asking "am I cycled yet?" That question is computable.

## Features
- Parameter log (ammonia, nitrite, nitrate, pH, temp, GH, KH) with per-tank-type watch levels (freshwater / planted / reef)
- **Cycle tracker**: watches your ammonia → nitrite → nitrate story and states plainly whether the tank looks cycled, which phase you're stuck in ("the nitrite stage feels eternal; it ends"), or whether no cycle is visible
- SVG trend chart with water-change markers; latest-readings panel with over-threshold flags
- localStorage, JSON export/import, demo (a classic 28-day fishless cycle arc), erase-all

Ranges follow common hobbyist guidance; research your species. Not a substitute for watching your actual fish.

## Contribute
MIT, single-file, no dependencies, no network. Ideas: multi-tank support, dosing calculators, reef-specific parameters (alk/Ca/Mg), CSV import from test-kit spreadsheets.
