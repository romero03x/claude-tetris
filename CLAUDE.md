# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Running

Vanilla JS + HTML5 Canvas Tetris with no dependencies, `package.json`, build step, linter or test suite. Verify changes by playing the game in a browser.

```powershell
start index.html                # open directly
python -m http.server 8000      # or serve at http://localhost:8000
```

## Language

User-facing text and `README.md` are in Spanish (`lang="es"`, "PAUSA", "Reiniciar"), while the HUD labels (SCORE, LINES, LEVEL, NEXT, CONTROLS) and code identifiers are in English. Follow the same split.

## Architecture

`game.js` is a classic script (not a module) that holds all the logic, loaded at the end of `<body>`. It looks up DOM elements by id at top level and calls `init()` immediately.

- **State** lives in module-level `let` variables. `init()` resets all of them and is also the restart handler, so any new state must be reset there.
- **Color index is the piece identity**: the numbers 1–7 inside `PIECES` matrices are the values `merge()` writes into `board` and the indexes into `COLORS`. `0` means empty. Adding or reordering pieces means updating `PIECES`, `COLORS` and the hardcoded `7` in `randomPiece()` together.
- **Piece lifecycle**: `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. `spawn()` is where game over is detected. `lockPiece()` is reached from the gravity tick in `loop()`, from `softDrop()` and from `hardDrop()`, so it can run either inside an animation frame or inside the keydown handler.
- **Animation frame**: `animId` is the single handle for the `requestAnimationFrame` chain. `togglePause()`, `endGame()` and `init()` cancel it. Cancelling from code called by `loop()` does not stop the chain, because `loop()` schedules the next frame after that code returns.
- **HUD** is not redrawn by the frame loop: call `updateHUD()` after changing `score`, `lines` or `level`. The next-piece preview is drawn only from `spawn()`.
- **Overlay**: pause and game over share `#overlay`; visibility is the `hidden` class.

## Coupled values

- `<canvas id="board">` `width`/`height` in `index.html` must equal `COLS × BLOCK` and `ROWS × BLOCK`.
- The `#next-canvas` size (120×120) assumes a 4×4 area of 30px cells (`NB` in `drawNext()`).
- The initial `dropInterval` (1000) is set in `init()`, and `clearLines()` separately hardcodes it in the level speed formula.
- Controls are listed in the keydown handler, the `index.html` panel and the README table.
