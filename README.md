# a-ping-pong-game

Pripro Pong Game is a browser-based ping pong (Pong) game built with HTML, CSS and JavaScript.
Play against an AI opponent with score tracking and level progression. No build step or
dependencies are required.

## Features
- Single-player pong against an AI opponent
- Score tracking and level progression
- Canvas-based game screen with a loading screen
- Client-side security checks (framing and devtools detection)
- Supabase integration for leaderboard and session state

## How to run
1. Clone this repository:

   git clone https://github.com/PritheshPoobalan/a-ping-pong-game.git
   cd a-ping-pong-game

2. Open index.html in a web browser, or serve the folder with any static server:

   python3 -m http.server 8000

   then visit http://localhost:8000

3. No npm install or build step is required.

## Repository contents
- index.html   - game page and loading screen
- game.js      - game logic, AI opponent, scores, Supabase client
- style.css    - game styles and layout
- Controls.txt - game controls
- leaderboard.html - score leaderboard page

The repository also contains several archived project folders
(CSS-Minecraft-main, v86-master, DuckOS-main and others) that are not part of
the pong game.

## License
MIT License. See LICENSE.
