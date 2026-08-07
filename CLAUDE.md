# CLAUDE.md

Vanilla JS Tetris. No build, no deps, no package.json.

## Tuning constants (`game.js`)

`COLS`, `ROWS`, `BLOCK` (px/cell), `COLORS`, `LINE_SCORES`, `dropInterval`. If changing `COLS`/`ROWS`/`BLOCK`, also update `<canvas id="board">` width/height in `index.html` to match (`COLS×BLOCK`, `ROWS×BLOCK`).
