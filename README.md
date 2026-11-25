# Pripro Pong Game

A browser-based ping pong game built with plain HTML, CSS and JavaScript.
Open index.html in any modern browser to play. There is no build step, no
installation and no backend to set up.

## What is in this repository

The root of the repository contains the pong game:

- index.html — game page: loading screen, security verification badge, script tags
- game.js — game state model (ball, player and AI paddles, scores, level),
  security check and the requestAnimationFrame loop
- style.css — design tokens, layout and animations for the game UI
- Controls.txt — control reference carried over from another project in this
  repository (it describes block-placement controls, not pong controls)
- CNAME — GitHub Pages custom domain (priprostudios.js.org)

The repository also hosts several independent, self-contained game projects as
subdirectories, including chilibowlflash-main (which contains pong.html and
pong.swf), v86-master, games-gh-pages, azuos-legacy-main, DuckOS-main,
html5-mobile-gameboy-master, icecapades-main, iso and v86-master.

## How to run

1. Clone the repository:

   git clone https://github.com/PritheshPoobalan/a-ping-pong-game.git
   cd a-ping-pong-game

2. Open the game page in a browser:

   open index.html        # macOS
   xdg-open index.html    # Linux
   start index.html       # Windows

The game runs entirely on the client side. For subprojects, open the index.html
file inside each folder directly.

## Extending the game

game.js contains intentional placeholder markers
([Rest of your beautiful game logic remains unchanged]) where the update,
render and input handling code would go. To make the game playable, implement:

- update(deltaTime): move the ball and paddles, handle collisions and scoring
- render(): draw the ball, paddles and scores to the screen
- input handling: map keys or touch to paddle movement
- running and lastTimestamp: the flag and timestamp used by gameLoop

style.css uses CSS custom properties (--primary, --accent, --dark and others)
so colors and motion can be changed in one place.

## Repository inventory (top level)

| Path | Type | Purpose |
|------|------|---------|
| index.html | file | Pong game page |
| game.js | file | Pong game script |
| style.css | file | Pong game styles |
| Controls.txt | file | Control reference from another project |
| CNAME | file | GitHub Pages domain configuration |
| leaderboard.html | file | Scoreboard page |
| CSS-Minecraft-main/ | dir | CSS-based Minecraft clone |
| DuckOS-main/ | dir | DuckOS web operating system |
| azuos-legacy-main/ | dir | Legacy operating system project |
| chilibowlflash-main/ | dir | Flash game collection (includes pong.html) |
| games-gh-pages/ | dir | HTML5 games collection |
| html5-mobile-gameboy-master/ | dir | Game Boy emulator |
| icecapades-main/ | dir | Icecapades project |
| iso/ | dir | ISO-related assets |
| v86-master/ | dir | x86 PC emulator in JavaScript |

## License and credits

No license file is present at the repository root. Individual subprojects may
include their own license files; check each folder before reusing its contents.
The original project is pripro101/a-ping-pong-game; this copy is maintained
under PritheshPoobalan/a-ping-pong-game.
