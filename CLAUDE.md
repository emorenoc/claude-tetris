# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS Tetris (HTML5 Canvas). No dependencies, no `package.json`, no build, no tests, no linter. The git repo root is the `03-tetris/` folder itself, which holds `index.html`, `game.js` and `style.css`. README and UI text are in Spanish.

## Running

Open `index.html` directly, or serve statically (`python -m http.server 8000`, then http://localhost:8000). Verifying a change means loading the page in a browser; there is no automated check.

## Architecture

All logic lives in `game.js`, a single script with module-level mutable state (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, `dropInterval`, `animId`, ...). It is loaded at the end of `<body>` and looks up DOM elements by id at load, so ids in `index.html` (`board`, `next-canvas`, `score`, `lines`, `level`, `overlay`, `overlay-title`, `overlay-score`, `restart-btn`) must stay in sync with `game.js`.

- Piece selection is uniform `Math.random()` (no 7-bag). Controls are in the single `keydown` handler at the bottom of `game.js` (arrows, `X` rotate, `Space` hard drop, `P` pause).
- Board is a `ROWS × COLS` matrix; cells hold `0` or a piece type 1–7. That same index selects the entry in `COLORS` and `PIECES` (index 0 is `null` in both), so adding or reordering pieces means changing both arrays together.
- Pieces are square matrices holding their own type index as the cell value. Rotation is `rotateCW` (clockwise only) plus a simple horizontal kick list `[0,-1,1,-2,2]` in `tryRotate`. It is not SRS, and there is no vertical kick.
- Piece lifecycle: `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. `spawn()` promotes `next`, creates a new `next`, and calls `endGame()` if the new piece collides immediately.
- Game loop: `loop(ts)` runs on `requestAnimationFrame`, accumulates `dropAccum`, and gravity-drops once it reaches `dropInterval`. Pause and game over stop it with `cancelAnimationFrame(animId)`. Unpausing restarts it by calling `loop` directly after resetting `lastTime`. `init()` is also the restart handler.
- Scoring and speed are set in `clearLines()`: `LINE_SCORES[cleared] * level`, `level = floor(lines/10)+1`, `dropInterval = max(100, 1000 - (level-1)*90)`. Soft drop gives +1 per row and hard drop +2 per row.
- `draw()` renders grid, board, ghost (alpha 0.2 via `ghostY()`) and the current piece. `drawNext()` renders the preview into the separate 120×120 `next-canvas`, using a hardcoded 30px block.

## Gotchas

- Changing `COLS`, `ROWS` or `BLOCK` also requires updating the `width`/`height` attributes of `<canvas id="board">` in `index.html` (currently 300×600). They are not derived in JS.
- The pause and game-over states share the same overlay element; `togglePause` and `endGame` set its title text. Both are blocked from input through the `paused || gameOver` guard in the `keydown` handler.
