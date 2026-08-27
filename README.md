# Tic-Tac-Toe

A two-player Tic-Tac-Toe game built with Node.js and Express. Players enter their names, play a best-of-3 match, and the winner gets crowned with a bouncing panda champion screen.

![Node.js](https://img.shields.io/badge/Node.js-v18+-green) ![Express](https://img.shields.io/badge/Express-4.x-blue) ![License](https://img.shields.io/badge/License-MIT-yellow)

## Features

- Player name input — both players enter their names before the game starts
- Best-of-3 match format — first to 2 round wins takes the match
- Round tracker showing "Round X of 3"
- Scoreboard displaying each player's name, wins, and draws
- Confetti animation on round wins
- Champion overlay with a bouncing crowned panda SVG when the match winner is decided
- Winning cells highlighted with a glow effect
- Smooth pop-in animations for X and O
- Pure black background with gradient accents
- Fully responsive — works on mobile too

## Tech Stack

- **Backend:** Node.js + Express (serves the static frontend)
- **Frontend:** Vanilla HTML, CSS, and JavaScript (no frameworks, no dependencies)
- **Styling:** Custom CSS with gradients, animations, and transitions
- **Confetti:** Canvas-based particle system, no external library
- **Panda:** Inline SVG with CSS bounce animation

## How It Was Built

This project was built as a beginner-friendly Node.js exercise. Here's the breakdown:

### Server (`server.js`)

The server is minimal — just Express serving static files from the `public/` folder. There's no backend game logic because everything runs in the browser. This keeps the project simple while still giving you a real Node.js project structure to learn from.

### Frontend (`public/index.html`)

Everything lives in a single HTML file with three screens:

**1. Name Entry Screen** — Players type their names before starting. Hitting Enter on the first field jumps to the second; Enter on the second starts the game. Names default to "Player X" / "Player O" if left blank.

**2. Game Screen** — The main board with:
- **Game State:** A simple array of 9 cells (`null`, `"X"`, or `"O"`) tracks the board. The current player alternates after each valid move.
- **Best-of-3 Logic:** After each round win, the score is checked. If a player reaches 2 wins, the match ends and the champion overlay triggers. Draws don't count toward either player's win total.
- **Win Detection:** After every move, the game checks all 8 possible winning combinations (3 rows, 3 columns, 2 diagonals). If a match is found, the winning cells get highlighted and confetti fires.
- **Scoreboard:** Player names appear as labels. Wins and draws are tracked in a JavaScript object and rendered to the DOM.
- **Confetti System:** A lightweight canvas-based particle system. On a win, 120 particles launch from the center with random velocities, colors, and rotation. They fade out over time using `requestAnimationFrame`.

**3. Champion Overlay** — When someone wins 2 rounds, a full-screen overlay fades in showing:
- A crowned panda SVG with a bounce animation
- The winner's name in a gold gradient
- The final score (e.g., "Won 2–1 in 3 rounds")
- A "Play Again" button to restart the match
- Double confetti burst for extra celebration

### Project Structure

```
tic-tac-toe/
  package.json       # Project metadata and dependencies
  server.js          # Express server (serves static files)
  public/
    index.html       # The entire game (HTML + CSS + JS in one file)
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended)

### Installation

```bash
git clone https://github.com/sumaiya-Ritu/tic-tac-toe.git
cd tic-tac-toe
npm install
```

### Run

```bash
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

To stop the server, press `Ctrl + C` in the terminal.

### Play

1. Enter names for Player X and Player O
2. Player X goes first — click any cell
3. Player O goes next — take turns on the same screen
4. First to get three in a row wins the round
5. Hit "Next Round" to advance to the next round
6. First to win 2 rounds wins the match and gets the panda crown
7. Hit "Play Again" on the champion screen or "Restart Match" to start over

## What I Learned

- Setting up a Node.js project from scratch with `package.json`
- Using Express to serve static files
- DOM manipulation with vanilla JavaScript
- Managing multi-screen UI state (name entry, game, champion overlay)
- Implementing match/round logic with win conditions
- Creating inline SVG graphics (the crowned panda)
- CSS animations and transitions (bounce, pop, glow, fade)
- Canvas-based particle effects for confetti
- Git workflow and pushing to GitHub

## License

MIT — do whatever you want with it.
