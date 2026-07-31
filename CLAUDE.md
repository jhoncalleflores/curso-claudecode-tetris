# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vanilla JS/HTML5 Canvas/CSS Tetris. No dependencies, no build step, no bundler, no transpiler, no package.json.

Flat structure: `index.html`, `style.css`, `game.js`.

## Running

Open `index.html` directly in a browser, or serve statically: `python3 -m http.server 8000`, `npx serve .`, or `php -S localhost:8000`. No build/test/lint tooling exists in this repo.

## Gotchas

- Canvas dimensions in `index.html` are hardcoded (`300×600` board, `120×120` next-piece preview) to match `COLS`, `ROWS`, `BLOCK` constants in `game.js`. Changing those constants requires updating the canvas width/height attributes to match.
- Game state (`board`, `current`, `next`, `score`, etc.) lives in module-level globals in `game.js` — no classes, no modules/imports, plain `<script>` tag.

## Code style

- 2-space indentation (both `game.js` and `style.css`).
- Single quotes, semicolons, `const`/`let` only, arrow functions, `'use strict'`.
- UI text and code comments are in Spanish, matching `index.html`'s `lang="es"` and the Spanish README.
