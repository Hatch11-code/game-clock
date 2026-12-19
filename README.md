# game-clock

English · [日本語](README.ja.md)

A two-player game clock for shogi, chess, othello, and other board games.

**Live version:** https://hatch11-code.github.io/game-clock/

![game-clock screenshot](screenshot.png)

## Features

- Simple tap-to-switch turns
- Separate time settings for each player, with optional byoyomi and Fischer increment per move
- Rapid beeps (10 per second) in the last 5 seconds and an alarm at time-up, with a sound on/off toggle
- Switchable Japanese / English UI
- No installation needed — runs entirely in your browser

## Usage

Open the live version above, or download `index.html` and open it in a browser.

1. Choose main time, byoyomi and increment for each player in "Time settings" (default: 10 minutes each, no byoyomi).
2. Press "Start game".
3. After making your move, tap your side of the screen to hand the turn — and the clock — to your opponent.

Note: the increment only applies before byoyomi. Byoyomi starts when main time runs out and resets after every move.
