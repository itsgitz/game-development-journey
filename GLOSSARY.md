# Game Development Journey

A collection of small games, one folder per game. Terms are grouped by game; a term means the same thing everywhere in that game's code, docs and tickets.

## Stack Tower

**Block**:
One slab in the tower. The moving Block slides side to side until the player drops it.
_Avoid_: Tile, brick, slab

**Drop**:
The player's action of releasing the moving Block onto the tower.
_Avoid_: Tap, place, click

**Perfect**:
A Drop that lands within a small tolerance of the Block below, so nothing is cut off.
_Avoid_: Exact, flawless

**Combo**:
The count of consecutive Perfect Drops in the current Run.
_Avoid_: Streak, chain

**Run**:
One attempt, from the first Drop until the Level is cleared or the game is over.
_Avoid_: Game, round, session

**Level**:
One of a fixed, ordered set of stages, each with its own Goal and difficulty. Every Level starts a new tower.
_Avoid_: Stage, tier, difficulty

**Goal**:
The number of Blocks the player must stack in a Level to clear it.
_Avoid_: Target, objective, height

**Endless**:
The mode with no Levels and no Goal, where speed keeps rising until the game is over.
_Avoid_: Classic, free play, infinite mode
