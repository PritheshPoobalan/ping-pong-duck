# Gameplay — Pripro Pong Game

## How to play

Open index.html in a modern browser. The page shows a loading screen, then a
security verification badge before the game UI is ready.

## Current state

The root game files are a scaffold, not a finished game:

- GameState in game.js tracks ball position and velocity, player and AI paddle
  position and size, scores and the current level (1 to 10).
- gameLoop runs once per animation frame, computes delta time and calls update
  and render.
- performSecurityCheck runs once at startup and checks framing, localStorage
  and developer tools.

The update, render and input sections are placeholder markers, so paddle
movement and ball physics are not implemented yet. See README.md for the list
of functions to implement to make the game playable.

## Scoring model (as scaffolded)

- scores.player and scores.ai track points for the player and the AI paddle.
- level starts at config.gameSettings.initialLevel (1).
- maxLevel caps the level at 10.
- aiDifficultyCurve (0.5) scales AI difficulty as the level rises.

## Controls

No controls are wired in the current scaffold. Add keyboard or touch listeners
in game.js and connect them to paddle movement inside update(deltaTime).
