# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JavaScript Tetris (HTML5 Canvas + CSS). No dependencies, no build step, no tests, no linter. The README and UI text are in Spanish; keep user-facing strings in Spanish.

## Running

Open `index.html` directly, or serve statically (e.g. `python -m http.server 8000`, then visit `http://localhost:8000`).

## Architecture

Three files: `index.html` (markup; canvas `#board` 300x600 = 10x20 cells at 30px, `#next-canvas` 120x120, HUD spans, `#overlay`), `style.css`, and `game.js` (all logic, loaded as a classic script with `'use strict'`).

`game.js` is a single global-state module (`board`, `current`, `next`, `score`, `lines`, `level`, `paused`, `gameOver`, etc., declared at the top and reset in `init()`). Key points that span the file:

- **Board/pieces**: `board` is a ROWS×COLS grid of 0 or a piece type index (1–8). That same index selects the color in `COLORS` and the shape matrix in `PIECES` (index 0 is `null` in both). Adding a piece means updating both arrays in sync (`randomPiece()` uses `PIECES.length`). Piece 8 is the 3x3 "tuerca" (hollow center, a plain empty cell).
- **Game loop**: `loop(ts)` runs via `requestAnimationFrame`, accumulates `dropAccum` against `dropInterval` for gravity, then calls `draw()`. Pause and game over stop it with `cancelAnimationFrame(animId)`; unpausing restarts it by calling `loop` directly after resetting `lastTime`.
- **Piece lifecycle**: `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. `spawn()` promotes `next`, generates a new one, and calls `endGame()` if the new piece collides immediately. `clearLines()` also updates level (`lines/10 + 1`) and `dropInterval` (`max(100, 1000 - (level-1)*90)`).
- **Input**: single `keydown` listener at the bottom uses `e.code` (Arrows, X, Space, P). Rotation is clockwise only, with horizontal wall kicks `[0,-1,1,-2,2]` in `tryRotate()`. Soft drop gives +1/cell, hard drop +2/cell; line clears use `LINE_SCORES[n] * level`.
- **Rendering**: `drawBlock(context, x, y, colorIndex, size, alpha)` is shared by the main board, ghost piece (alpha 0.2, from `ghostY()`), and the next-piece preview.
