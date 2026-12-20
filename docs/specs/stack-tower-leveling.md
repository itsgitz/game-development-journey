# Spec: Stack Tower Levels and smartphone support

Status: Agreed
Game: `stack-tower/`
Terms: see [GLOSSARY.md](../../GLOSSARY.md) (Block, Drop, Perfect, Combo, Run, Level, Goal, Endless).

## Problem

Stack Tower has one endless Run. Speed grows with every Block, and the only aim is a higher score. Players have no short goals and no sense of progress. The game must also work well in a smartphone browser.

## Goals

- Add 10 Levels. Each Level has a Goal and its own difficulty.
- Keep the current game as Endless.
- Save Level progress in the browser.
- Make the game work well in phone and desktop browsers.
- Deploy to Vercel.

## Non-goals

- Star ratings or a best score per Level.
- A button to reset progress.
- New mechanics (obstacles, wind, power-ups).
- PWA (manifest, icons, offline play).
- VPS deploy.
- A build step, npm or a framework. The game stays in `stack-tower/index.html`.

## Behavior

### Menu

- The menu shows three buttons: **Levels**, **Endless** and **How to play**.
- **Endless** starts the current game, without changes.
- **Levels** opens the Level select screen.

### Level select

- A grid of 10 tiles, 2 columns × 5 rows. Each tile shows its Level number.
- Each tile has one of three states: **locked**, **open**, **cleared**.
- Level 1 is always open. Level N+1 opens when Level N is cleared.
- A locked tile cannot start a Level.
- The screen has a way back to the menu.

### Level Run

- Each Level starts a new tower from the base.
- The Level uses the values in its row of the Level table (below).
- Speed for each Block: `min(MAX_SPEED, startSpeed * speedGrowth^blocksStacked)`. `MAX_SPEED` stays 700 for all Levels.
- The first moving Block width is `startWidth`.
- A Drop is Perfect when the offset is less than `perfectTol`.
- The Perfect-streak width growth is capped at `startWidth`, not at `BASE_W`.
- The HUD shows `Level N` and `blocksStacked / goal`, for example `Level 3` and `7 / 15`.

### Level cleared

- The Level ends at the moment `blocksStacked` equals `goal`.
- The game saves progress, then shows a "Level cleared" panel with **Next** and **Levels**.
- After Level 10, the panel shows "All Levels cleared" and offers **Endless** in place of **Next**.

### Level failed

- When a Drop misses the tower, the game is over for that Level.
- The panel shows **Retry** (starts the same Level again) and **Levels**.
- A fail never removes progress.

### Endless

- Same as the current game: `START_SPEED` 220, `SPEED_GROWTH` 1.04, `BASE_W` 240, `PERFECT_TOL` 4.
- HUD shows the plain score. Game over panel stays as now.
- Best score stays in `localStorage` key `stackTowerBest`.

### How to play

- The menu shows **Levels**, **Endless** and **How to play**, in that order.
- **How to play** opens a panel with four lines (Drop, cut-off, Perfect and Combo growth, Levels vs Endless) and a **Back** button. It opens only from the button.

### Pause

- When the page becomes hidden during a Run (`visibilitychange`), the game pauses.
- When the player comes back, the game shows **Resume**. The Run continues only after the player taps **Resume**.
- Applies to Levels and Endless.

### Progress storage

- `localStorage` key `stackTowerLevel`: the highest Level number cleared (integer 0–10). 0 or missing means no Level cleared.
- Read and write in `try/catch`, the same as `stackTowerBest`. If storage fails, the game still runs; progress is lost on reload.
- Ignore values that are not an integer from 0 to 10; treat them as 0.

## Level table

Draft values. The owner tunes them by playtest. The table is one constant in `index.html`.

| Level | goal | startSpeed | speedGrowth | startWidth | perfectTol |
|------:|-----:|-----------:|------------:|-----------:|-----------:|
| 1 | 10 | 200 | 1.020 | 240 | 6 |
| 2 | 12 | 220 | 1.025 | 230 | 6 |
| 3 | 14 | 240 | 1.030 | 220 | 5 |
| 4 | 16 | 260 | 1.030 | 210 | 5 |
| 5 | 18 | 280 | 1.035 | 200 | 5 |
| 6 | 20 | 300 | 1.035 | 190 | 4 |
| 7 | 24 | 320 | 1.040 | 180 | 4 |
| 8 | 28 | 340 | 1.040 | 170 | 4 |
| 9 | 34 | 360 | 1.045 | 160 | 3 |
| 10 | 40 | 380 | 1.045 | 150 | 3 |

## Smartphone and browser support

Targets: iOS Safari and Android Chrome (last two major versions); desktop Chrome, Firefox and Safari.

Already in place (keep): viewport meta, `devicePixelRatio` canvas scaling, `ResizeObserver`, `pointerdown` input with `touch-action: none`, no text selection or long-press menu, `100dvh`, game column capped at 480 px and centered.

Add:

- `viewport-fit=cover` in the viewport meta.
- Padding with `env(safe-area-inset-*)` for the HUD and all overlays, so nothing is under a notch or home bar.
- `overscroll-behavior: none` on `body`, to stop pull-to-refresh.
- All buttons (`.big` and new buttons) and Level tiles at least 48 px tall.
- Layout is portrait-first. Landscape stays playable (centered column).
- A tap on an overlay button must not also count as a Drop.

## Deploy

- Vercel project with Git integration. Root Directory: `stack-tower`. No build command. No `vercel.json`.
- Pushes to `master` deploy to production. Each PR gets a preview URL.
- The owner does the Vercel dashboard setup once.
- Document these steps in `stack-tower/README.md`.

## Acceptance criteria

1. Menu shows **Levels**, **Endless** and **How to play**. **Endless** plays the same as before.
2. Level select shows 10 tiles with correct locked, open and cleared states.
3. On a new browser profile, only Level 1 is open.
4. Clearing Level N opens Level N+1, and the state survives a page reload.
5. Each Level uses its own `goal`, `startSpeed`, `speedGrowth`, `startWidth` and `perfectTol`.
6. The Level ends at the Goal and shows the cleared panel; Level 10 shows "All Levels cleared" with **Endless**.
7. A fail shows **Retry** and **Levels**; **Retry** restarts the same Level; progress stays.
8. HUD shows `Level N` and `x / goal` in Levels, and the plain score in Endless.
9. Hiding the tab during a Run pauses it; **Resume** continues it.
10. On a phone-sized viewport (for example 390×844), the game fills the screen, nothing sits under the notch area, pull-to-refresh does not trigger, and all buttons are at least 48 px tall.
11. `stackTowerBest` still works for Endless.
12. No new files are needed to run the game; it still opens from `stack-tower/index.html` with no build.

## Verification

- Manual playtest in desktop Chrome and in Chrome DevTools device mode (iPhone and Pixel presets).
- Playtest on one real phone if available.
- Check `localStorage` values in DevTools after clear, fail and reload.
