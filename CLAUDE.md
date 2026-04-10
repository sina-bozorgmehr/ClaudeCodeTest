# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Version Control

After completing any meaningful unit of work — a feature, bug fix, or significant change — commit and push to GitHub before moving on. Never leave work uncommitted at the end of a session.

Commit message format: short imperative subject line (`Add scoring overlay`, `Fix run validation boundary`, `Refactor AI discard logic`). Push every commit immediately so the remote is always up to date.

## Project Overview

This is a single-file web implementation of the Phase 10 card game (`phase10.html`). No build system, no dependencies, no package manager — open the file directly in a browser to play.

## Architecture

Everything lives in `phase10.html` as one self-contained file with three sections:

**HTML** — Two top-level screens (`#setup`, `#game`) plus overlay elements (`#toast`, `#modal`, `#overlay`, `#log`). The game screen has a fixed header, a flex table area (pile column + laid-down area), and a fixed player area at the bottom.

**CSS** — Embedded `<style>` block. Cards use class-based color variants (`.r`, `.b`, `.y`, `.g`, `.wild`, `.skip-card`). Size variants: default (64×94px), `.sm` (48×70px), `.xs` (38×56px). Selected cards use `.sel` (lifted via `translateY`). Staged/disabled cards use `.staged`.

**JavaScript** — No framework. Two global state objects:
- `G` — authoritative game state: `deck`, `discard`, `players[]`, `cur` (current player index), `round`, `state` (`'draw'|'action'|'ai'|'round-over'|'game-over'`)
- `U` — UI state: `sel` (selected card objects), `stage` (two staging arrays for 2-group phases)

Each player object: `{ name, isAI, hand[], phase (1–10), score, laidDown, doneThisRound, skipped, roundScore }`

`laidDown` is `null` until the player lays down their phase, then `{ groups: [{type, cards[]}] }`.

## Key Functions

- `findArrangement(cards, phaseNum)` — tries all combinations to find a valid split of cards into phase groups; returns `[group1Cards, group2Cards]` or `null`
- `isValidSet/Run/Color(cards)` — group validators; wilds fill any role; run validity checks 1–12 boundary
- `canHit(card, group)` — whether a card can be added to an existing laid-down group
- `render()` — full re-render: calls `renderHeader`, `renderPiles`, `renderLaid`, `renderPlayerArea`
- `aiTurn()` → draws → `aiAction()` (lay down, hit, discard) → `nextTurn()`
- `endRound(winner)` — scores hands, advances phases, triggers overlay

## Game Rules Encoded

- 108 cards: 2× each number 1–12 in 4 colors + 8 wilds + 4 skips
- Scoring: wilds=25, skips=15, 10–12=10, 1–9=face value
- Runs must stay within values 1–12 (enforced in `isValidRun`)
- Skip cards cannot be drawn from the discard pile
- Players must lay down their own phase before hitting others' groups
- Phase advances only if the player both laid down AND went out in the same round
