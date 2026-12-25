# Contributing to KnightFall Chess

Thanks for your interest in contributing! This is a single-file project, so the workflow is straightforward.

---

## Project structure

Everything lives in `chess.html`. The file is organised into clearly commented sections:

```
chess.html
│
├── <head>
│   ├── External scripts (chess.js, Stockfish CDN)
│   └── Google Fonts
│
├── <style>
│   ├── CSS variables / design tokens
│   ├── Screen layouts (home, setup, tournament, game, review)
│   └── Component styles (buttons, cards, badges, timers…)
│
├── <body>  (HTML screens — one div.screen per view)
│   ├── #screen-home
│   ├── #screen-duel-devices      (same device vs separate devices)
│   ├── #screen-duel-setup        (same-device names + time control)
│   ├── #screen-online-choice / -name / -wait / -join   (online duel lobby)
│   ├── #screen-tournament-setup
│   ├── #screen-tournament-hub
│   ├── #screen-role
│   ├── #screen-review
│   └── #screen-game
│
└── <script>
    ├── Screen navigation helpers
    ├── Glass piece drawing system (PIECES object)
    ├── Board state & canvas setup
    ├── Time controls & clock engine
    ├── Draw offer system
    ├── Move navigation (back/forward)
    ├── Board rendering (render, renderDrag)
    ├── Input handling (click + drag + touch)
    ├── Move execution (doMove)
    ├── 1v1 Duel mode (same device)
    ├── Online 1v1 Duel (room codes, host approval, Firebase lobby)
    ├── Game mode (friendly / competitive, canUndoNow)
    ├── Online duel: rematch, presence and forfeit
    ├── Tournament mode (round-robin, rooms, leaderboard)
    ├── Role selection (new-tab rooms)
    ├── Game launch & UI refresh
    ├── Game-over handling
    ├── Stockfish review engine
    └── Boot
```

---

## Development workflow

1. **Fork** the repository and clone it locally
2. Open `chess.html` directly in Chrome or Firefox (no build step)
3. Open DevTools (`F12`) — the Console tab shows any JS errors
4. Make your change, save, and hard-refresh (`Ctrl+Shift+R` / `Cmd+Shift+R`)
5. Test both game modes and the review screen

For Stockfish analysis to work when running locally from `file://`, you may need to serve the file via a local HTTP server (due to `SharedArrayBuffer` requirements):

```bash
# Using Node.js
npx serve .

# Using Python
python3 -m http.server 8080
```

Then open `http://localhost:8080/chess.html`.

---

## Guidelines

- **Keep it single-file.** The whole point of this project is zero-dependency, drop-in usage. Don't introduce a build system, npm packages, or separate JS/CSS files.
- **Comment your sections.** The script block uses `/* ─── SECTION NAME ─── */` delimiters — keep that convention.
- **Update HANDOFF.md.** Add a new iteration entry describing what you changed and why. This is how future contributors understand design decisions.
- **Pieces and licences.** The embedded piece SVGs (`PIECE_SVG`) carry their own licence (see the README's *Credits & licences*). Keep attribution if you change them.
- **Test on mobile.** The layout is responsive; check that touch drag-and-drop still works after your change.
- **Don't break tournament rooms.** The cross-tab `postMessage` + `localStorage` role-claim system is subtle — test with multiple browser tabs open.

---

## Reporting bugs

Open a GitHub Issue with:
- Browser name and version
- Steps to reproduce
- What you expected vs. what happened
- Console errors if any (paste from DevTools)

---

## Feature ideas welcome

Open an Issue labelled `enhancement` to discuss before building. Good areas for contribution:

- **AI opponent** — Stockfish is already loaded; a single-player mode against the engine is a natural next step
- **PGN import/export** — chess.js supports it natively
- **Board theme picker** — the `CLR` object is already a clean theme token system
- **Sound effects** — move, capture, check, game-over
- **Promotion dialog** — currently auto-promotes to queen
- **ELO / rating system** — persistent across sessions using `localStorage`
