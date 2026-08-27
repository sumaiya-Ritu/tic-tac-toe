# Tic-Tac-Toe

A two-player Tic-Tac-Toe game built with Node.js and Express. Players take turns on the same screen — no accounts, no setup, just open and play.

![Node.js](https://img.shields.io/badge/Node.js-v18+-green) ![Express](https://img.shields.io/badge/Express-4.x-blue) ![License](https://img.shields.io/badge/License-MIT-yellow)

## Features

- Two-player local multiplayer (same device)
- Scoreboard that tracks wins and draws across rounds
- Confetti animation on wins
- Winning cells highlighted with a glow effect
- Smooth pop-in animations for X and O
- Fully responsive — works on mobile too
- Dark theme UI

## Tech Stack

- **Backend:** Node.js + Express (serves the static frontend)
- **Frontend:** Vanilla HTML, CSS, and JavaScript (no frameworks, no dependencies)
- **Styling:** Custom CSS with gradients, animations, and transitions
- **Confetti:** Canvas-based particle system, no external library

## How It Was Built

This project was built as a beginner-friendly Node.js exercise. Here's the breakdown:

### Server (`server.js`)

The server is minimal — just Express serving static files from the `public/` folder. There's no backend game logic because everything runs in the browser. This keeps the project simple while still giving you a real Node.js project structure to learn from.

### Frontend (`public/index.html`)

Everything lives in a single HTML file:

- **Game State:** A simple array of 9 cells (`null`, `"X"`, or `"O"`) tracks the board. The current player alternates after each valid move.
- **Win Detection:** After every move, the game checks all 8 possible winning combinations (3 rows, 3 columns, 2 diagonals). If a match is found, the winning cells get highlighted and confetti fires.
- **Scoreboard:** Wins and draws are tracked in a JavaScript object and rendered to the DOM. Scores persist across rounds until you hit "Reset Scores."
- **Confetti System:** A lightweight canvas-based particle system. On a win, 120 particles launch from the center with random velocities, colors, and rotation. They fade out over time using `requestAnimationFrame`.
- **Styling:** Pure CSS with a dark theme, gradient accents, smooth hover effects, and keyframe animations for cell entries and win highlights.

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

### Play

1. Player X goes first — click any cell
2. Player O goes next — take turns on the same screen
3. First to get three in a row wins
4. Hit "New Round" to play again (scores carry over)
5. Hit "Reset Scores" to start fresh

## What I Learned

- Setting up a Node.js project from scratch with `package.json`
- Using Express to serve static files
- DOM manipulation with vanilla JavaScript
- CSS animations and transitions
- Canvas-based particle effects
- Git workflow and pushing to GitHub

## License

MIT — do whatever you want with it.
