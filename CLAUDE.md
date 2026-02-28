# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Frase (phrase-flash) is a single-file, no-build foreign language phrase memory trainer. The entire app lives in `index.html` — HTML, CSS (inline `<style>`), and JavaScript (inline `<script>`). There is no build step, package manager, bundler, or test framework.

To run locally, open `index.html` in a browser directly (or serve it with any static file server, e.g. `python3 -m http.server`).

## Architecture

Everything is in one file (`index.html`):

- **CSS** — custom properties (design tokens) defined in `:root`, all styling inline in `<style>`
- **`PHRASES` object** — hardcoded phrase data keyed by language (`es`, `de`), then by level (`beginner`, `intermediate`, `advanced`). Each entry has `phrase` (foreign language) and `en` (English translation).
- **`state` object** — single mutable game state with fields: `phase` (`idle` | `showing` | `typing` | `results`), `currentPhrase`, `rounds`, `streak`, `scores[]`, `timerInterval`, `usedIndices`
- **Rendering** — imperative DOM manipulation via `gameArea.innerHTML = ...` string templates. Each phase has its own render function: `renderIdle()`, `startRound()`, `showTypingPhase()`, `renderResults()`
- **Scoring** — `scorePhrase()` does word-by-word comparison after `normalizeText()` (strips punctuation, lowercases). `scoreMeaning()` uses keyword overlap with a generous multiplier. Combined score weights phrase recall 70% and meaning 30%.
- **URL params** — settings (`lang`, `level`, `seconds`) are synced to/from `?` query string via `readParams()` / `writeParams()`.

## Adding Content

To add phrases, extend the `PHRASES` object in the `<script>` section. Each phrase object must have `{ phrase: "...", en: "..." }`. To add a new language, add a new top-level key with `key`, `name`, `beginner`, `intermediate`, and `advanced` arrays, then add an `<option>` to the `#language` select.

## Game Flow

`idle` → `showing` (phrase visible, timer bar depletes) → `typing` (phrase hidden, inputs enabled) → `results` → back to `idle`/`showing`

Keyboard shortcuts: `Space` advances from idle/results; `Enter` submits from the typing phase.
