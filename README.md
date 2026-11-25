# a-ping-pong-game

Pripro Pong Game is a browser-based ping pong (Pong) game built with HTML, CSS and
JavaScript. Play against an AI opponent with score tracking and level progression.
No build step or dependencies are required.

## Features

- Single-player pong against an AI opponent
- Score tracking and level progression (10 levels)
- Browser-based: no installation or build step required
- Keyboard controls (arrow keys or W and S)
- Extra games included as subdirectories
- Client-side security checks (framing and developer tools detection)
- Supabase integration for leaderboard and session state
- MIT licensed

## Controls

- Move your paddle: Up and Down arrow keys (or W and S)
- Pause or resume: P or Esc
- Start game: Spacebar
- The AI controls the opponent paddle automatically, and difficulty increases each level

## How to run

No installation or build step is required.

Option 1: open the game page directly in a web browser
# macOS: open index.html
# Linux: xdg-open index.html (or double-click index.html)

    open index.html

Option 2: serve the folder with a local static server (recommended)

    python3 -m http.server 8000

then visit http://localhost:8000

## Project structure

## Project structure

- index.html   - game page, loading screen, Supabase SDK, security meta tags
- game.js      - game logic, AI opponent, scores, security checks, Supabase client
- style.css    - game styles, layout, design tokens and animations
- Controls.txt - game controls
- CNAME - custom domain configuration (priprostudios.js.org)
- leaderboard.html - score leaderboard page
- LICENSE      - MIT license text
- README.md    - this file
- docs/GAMEPLAY.md - gameplay and controls guide

The repository also contains several archived project folders
(CSS-Minecraft-main, v86-master, DuckOS-main and others) that are not part of
the pong game and are left unchanged.

## Security

The game page includes a Content Security Policy that restricts scripts, styles,
fonts and connections to trusted origins. It also runs client-side checks that
detect whether the page is framed or whether developer tools are open, and updates
a security badge accordingly.

## Additional documentation

- docs/GAMEPLAY.md — how to play and the current scaffold state
- docs/PROJECT-STRUCTURE.md — repository layout and tracked file inventory

## License

MIT License. See LICENSE.

## Repository notes
This is a public repository. Commit messages and file content must not contain emojis. Existing content is preserved; documentation is appended rather than removed.
