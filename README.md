# ♟ KnightFall Chess

A fully-featured, browser-based chess platform built as a **single HTML file** — no build step, no server, no installation. Open `chess.html` in any modern browser and play.

![KnightFall Chess](https://img.shields.io/badge/built%20with-HTML%20%2B%20CSS%20%2B%20JS-blue?style=flat-square) ![Engine](https://img.shields.io/badge/engine-Stockfish%2016%20NNUE-green?style=flat-square) ![License](https://img.shields.io/badge/license-MIT-orange?style=flat-square)

---

## Features

### 🎮 Two Game Modes

**1v1 Duel** — you choose how many devices you will play on:
- **Same device:** two players share one screen. Choose a time control, then play. Full move history, undo, board flip, draw offer.
- **Separate devices (online room):** each player uses their own device.
  - *Create room* — enter your name and pick a time control, and you get a unique 8-digit room code. You wait on a lobby screen ("Waiting for an opponent to join...").
  - *Join / search room* — enter your name, then the room code. A wrong code shows "This room does not exist. The room code might be invalid".
  - When someone enters a valid code, the host sees "**<name>** is requesting to join the room" and can **Approve** (the game starts for both) or **Deny** (the host returns to the lobby and the joiner is told "Host denied entry to the room!" and asked for a code again).
  - Network problems while joining show "Error joining the room. Please try again!".
  - Colours are assigned randomly. Moves, clocks, draw offers and time-outs sync live. Undo and Reset are hidden in online games (they would only change one player's board).

**Tournament (Round-Robin)**
- 3–8 players
- Automatically generates a round-robin fixture schedule (every player faces every other exactly once)
- Each match opens in its own browser tab — players can join from different devices
- Role selection on joining: White player, Black player, or Spectator
- Auto-spectator: if both player slots are already claimed, late joiners become spectators automatically
- Live leaderboard (WCC-style): Points, Wins, Draws, Losses, Played — sorted by Pts → W → Name
- Results post back to the tournament hub tab automatically via `postMessage`

### ⏱ Time Controls
12 presets covering all classical formats:

| Category | Options |
|---|---|
| Bullet | 1 min · 2+1 |
| Blitz | 3 min · 3+2 · 5 min · 5+3 |
| Rapid | 10 min · 15+10 |
| Classical | 30 min · 60 min · 90+30 |
| Untimed | No clock |

Countdown timers shown next to each player's captured pieces. Active player glows cyan. Under 30 seconds turns red and pulses. Increment applied after each move. Time-out declares winner.

### 🤝 Draw Offer
- **Same device:** offer instantly shows accept/decline banner to the other side
- **Cross-tab tournament rooms:** offer written to `localStorage`, polled by the opponent's tab every 1.5 seconds
- Any move cancels a pending offer

### 📊 Stockfish Game Analysis
Post-game review powered by **Stockfish 16 NNUE** — the strongest freely available chess engine, running entirely in-browser via WebAssembly (no server needed).

- Every position analysed at **depth 18**
- Each move classified: ★ Best · !! Excellent · ! Good · ?! Inaccuracy · ? Mistake · ?? Blunder · 📖 Book
- **Accuracy scores** per player (exponential formula matching chess.com / Lichess)
- **Eval bar** showing advantage after every move
- **Best-move arrow** drawn on the board in gold
- **Continuation line** — up to 5 best moves suggested
- Full annotated move list; navigate with ← → keyboard or by clicking any move
- Classification summary pills (count of each category)

### ♟ Move Navigation
- ⏮ ◀ ▶ ⏭ buttons in sidebar to step through any game move-by-move
- Clicking any move in the history list jumps directly to that position
- Board is read-only while reviewing; clocks pause
- Amber banner shown while in review mode
- Returning to live position resumes the clock

### 🎨 Visual Design
- **Dark gaming aesthetic** — deep navy-black (`#0a0c12`) base, electric cyan accent, amber gold for rankings
- **Walnut & Ash board** — ash blonde light squares (`#E8D5B0`), rich walnut dark squares (`#7B4A2D`)
- **Glass chess pieces** — 7-layer canvas rendering:
  - Ambient occlusion shadow pool
  - 3-stop radial gradient body (bright core → mid glass → transparent edge)
  - Outer Fresnel rim glow
  - Frosted inner face overlay
  - Inner rim highlight
  - Primary specular catch-light (upper-left)
  - Caustic light patch (lower-right, light bending through glass)
- White glass: icy crystal — brilliant, near-white with aqua tint
- Black glass: smoked obsidian — deep indigo body, violet subsurface, blue-violet rim
- Fonts: Rajdhani (display) · Inter (body) · JetBrains Mono (data/moves)

### Other In-Game Features
- Click-to-move or drag-and-drop
- Valid move dots (empty squares) and rings (captures)
- Last-move highlight (amber)
- Check highlight (red king square)
- Captured pieces strip above and below board
- Board flip button (⇅) — works at any time, board fully functional in both orientations
- Undo button
- Reset button
- Responsive layout — stacks vertically on mobile

---

## Getting Started

### Play online (live)
The game is hosted on GitHub Pages:
```
https://sohamgupta100.github.io/kngihtfall-multiplayer-chess-game/chess.html
```

### Run locally
```bash
git clone https://github.com/sohamgupta100/kngihtfall-multiplayer-chess-game.git
cd kngihtfall-multiplayer-chess-game
# Open directly — Firebase works over file:// for the game itself
open chess.html
```

> **Stockfish note:** The game analysis feature requires `SharedArrayBuffer`. If your browser blocks it when opening from `file://`, serve locally instead: `npx serve .` then open `http://localhost:3000/chess.html`

---

## Tech Stack

| Library | Version | Purpose |
|---|---|---|
| [chess.js](https://github.com/jhlywa/chess.js) | 0.10.3 | Move validation, check/checkmate/draw detection, FEN/PGN |
| [Stockfish](https://stockfishchess.org/) | 16 NNUE | Post-game analysis engine (WebAssembly, runs in-browser) |
| [Firebase Realtime Database](https://firebase.google.com/products/realtime-database) | 10.12.0 | Real-time move sync, role claiming, draw offers, results across devices |
| HTML5 Canvas | Native | Board rendering, piece drawing, drag ghost, review arrows |
| [Rajdhani](https://fonts.google.com/specimen/Rajdhani) / [Inter](https://fonts.google.com/specimen/Inter) / [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) | via Google Fonts | Typography |

No framework. No bundler. No build step. Pure HTML + CSS + JavaScript.

---

## File Structure

```
knightfall-chess/
├── chess.html        ← The entire application (single file)
├── README.md         ← This file
├── HANDOFF.md        ← Full iteration-by-iteration developer handoff log
├── .gitignore        ← Standard web project ignores
└── LICENSE           ← MIT License
```

---

## Browser Compatibility

| Browser | Status |
|---|---|
| Chrome / Edge 90+ | ✅ Full support |
| Firefox 90+ | ✅ Full support |
| Safari 15.4+ | ✅ Full support (`roundRect` required) |
| Mobile Chrome / Safari | ✅ Touch support (tap + drag) |

> Stockfish 16 WASM requires `SharedArrayBuffer`. If your browser blocks it (some do when opening a local file), the analysis feature will show "Stockfish unavailable". Everything else still works. To enable it, serve the file via a local server: `npx serve .`

---

## How Tournament Mode Works

1. Go to **Tournament** on the home screen
2. Enter 3–8 player names and choose a time control
3. Click **Generate Tournament** — a full round-robin schedule is created
4. For each fixture, click **Open Match Room** — this opens a new browser tab
5. Each player opens the link on their own device/tab and selects their role
6. The game is played; when it ends, the result is automatically sent back to the hub tab via `window.postMessage`
7. The hub leaderboard and fixture list update in real time
8. When all matches are played, the champion is announced

> **Role claiming** uses `localStorage` keyed by fixture ID so claims persist across page refreshes. Closing a player tab releases the claim so they can rejoin.

---

## Scoring (WCC Standard)

| Result | Points |
|---|---|
| Win | 1 |
| Draw | 0.5 |
| Loss | 0 |

Tiebreaker order: Points → Wins → Name (alphabetical).

---

## Contributing

Pull requests welcome. Since everything is a single HTML file, the best way to work on it is:

1. Fork the repo
2. Open `chess.html` in a browser with DevTools
3. Make changes directly, test in browser
4. Submit a PR with a description of what changed and why

Please update `HANDOFF.md` with a new iteration entry for any significant change.

---

## License

MIT — see [LICENSE](LICENSE).

---

## Acknowledgements

- [chess.js](https://github.com/jhlywa/chess.js) by Jeff Hlywa — rock-solid chess logic library
- [Stockfish](https://stockfishchess.org/) — the world's strongest open-source chess engine
- Move classification formula inspired by [chess.com](https://www.chess.com) and [Lichess](https://lichess.org) accuracy systems
- Piece geometry inspired by classic Staunton designs, redrawn entirely in Canvas 2D
