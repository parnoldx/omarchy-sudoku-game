# Sudoku

A Sudoku game for Omarchy's Game Vibes: fill the grid, chase the clock, score high.
One page, `index.html`, built on Omarchy's `omarchy-make-game` template, so it follows
the desktop theme and plays from the keyboard.

Not to be confused with [omasudoku](https://github.com/parnoldx/omasudoku), which is a
native app. This one is a web game.

## Install

```bash
omarchy games vibes install https://github.com/parnoldx/omarchy-sudoku-game
```

Or choose _Install > Gaming > Game Vibes_ in the app launcher and paste the address.
It installs as `sudoku` and shows up in Game Vibes. _Update > Game Vibes Games_ fetches
new versions.

## Play

Arrows or `HJKL` move, `1` to `9` (or the left-hand `Z X C / A S D / Q W E` block) fill a
cell, `Backspace` clears it, `Shift` with a digit pencil-marks candidates.
`Space` or `Enter` starts and confirms, `U` undoes, `N` starts a new puzzle.
`Esc` or `P` pauses, `Q` on the pause screen goes back to Game Vibes, `?` shows help.

## Local copy

`index.html` loads three.js from `../three.min.js`, which Game Vibes keeps beside the games
in `~/Games/vibes`. A copy outside that folder needs the file one directory up.
