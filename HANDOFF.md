# KnightFall Chess — Developer Handoff

A complete log of every feature, fix, architectural decision, and design change made to `chess.html` across all development iterations. Use this as the authoritative reference for understanding why things are built the way they are, picking up where development left off, or onboarding a new contributor.

---

## Iteration 1 — Initial Prototype

**Prompt:** Build an interactive browser-based chess website — single HTML file, Tailwind CSS, chess.js for logic, chessboard.js for UI, dark-mode design, move history sidebar, Reset and Undo buttons, valid move highlights.

**Delivered:**
- Single-file HTML app using Tailwind CDN, chess.js, and chessboard.js
- Dark-mode design with move history sidebar
- Reset and Undo buttons
- Valid move dots/rings highlighted in gold when a piece is selected or dragged

---

## Iteration 2 — CDN & Init Fixes

**Prompt:** Errors — `Chessboard is not defined` and Tailwind CDN warning.

**Changes:**
- Switched all CDN links from `unpkg.com` to `jsDelivr` (more reliable, better uptime)
- Moved all `<script>` tags to end of `<body>` so DOM is ready before JS runs
- Wrapped `initGame()` in `window.addEventListener('load', ...)` to guarantee scripts are fully executed before initialisation
- Tailwind CDN warning is cosmetic — documented as safe to ignore for prototypes

---

## Iteration 3 — Board Size Fix

**Prompt:** Chessboard is showing up as a very small square in the upper left corner.

**Root cause:** `chessboard.js` cannot infer size from CSS `width: 100%` or `aspect-ratio`. It needs an explicit pixel integer at construction time.

**Changes:**
- Added `getBoardSize()` helper that calls `getBoundingClientRect().width` on the wrapper element after paint
- Passed `width: getBoardSize()` directly into the `Chessboard()` config object
- Resize handler now destroys and recreates the board with the new measured pixel width (chessboard.js has no `setWidth()` method), preserving the current FEN position

---

## Iteration 4 — Piece Images Fix

**Prompt:** Images of pieces aren't showing up.

**Root cause:** `pieceTheme` URL pointing to `unpkg.com` was silently 404-ing or being blocked.

**Changes:**
- Removed all external image dependencies for pieces
- Embedded all 12 pieces (wK, wQ, wR, wB, wN, wP, bK, bQ, bR, bB, bN, bP) as inline SVG strings (Cburnett set, CC BY-SA 3.0)
- Added `svgToDataUri()` helper to convert SVG strings to `data:image/svg+xml` URIs
- Set `pieceTheme` to a function (`pieceThemeFn`) so chessboard.js calls it per piece instead of building a URL string

---

## Iteration 5 — Modern Piece & Board Theme

**Prompt:** Piece images are distorted (knight, queen, king). Use a modern theme for pieces and board.

**Root cause:** chessboard.js renders pieces as CSS `background-image` on `.piece-417db` divs — SVG data URIs get stretched when the viewBox doesn't match the cell size exactly.

**Changes — Complete Rewrite to Canvas renderer:**
- Dropped chessboard.js entirely; board is now drawn on an HTML5 `<canvas>` element
- All 12 pieces drawn procedurally using Canvas 2D API (`bezierCurveTo`, `roundRect`, `arc`) — clean geometric style, no external images, scales perfectly to any size
- Board theme: slate-blue (`#c8d4e8` light, `#3a4f6e` dark)
- Accent colour: electric cyan (`#00e5ff`) for selections, valid moves, highlights
- White pieces: near-white fill (`#EEEDF0`) with dark stroke; Black pieces: near-black fill (`#1a1d28`) with light stroke
- Drag-and-drop: separate overlay `<canvas>` for ghost piece during drag, `mousedown/move/up` and `touchstart/move/end` events
- Click-to-move: select piece → dots appear on valid squares → click destination
- Last-move highlight (amber tint), check highlight (red tint), coordinate labels
- Responsive: `resizeBoard()` measures container width

---

## Iteration 6 — Full Application Rebuild (Home Screen + Tournament Mode)

**Prompt:** Make it look like a professional gaming application. Add a home screen with mode selection. Add a tournament/multiplayer mode with fixtures, match rooms, and a leaderboard.

**Changes — Major architectural rebuild:**

### Home Screen
- Dark gaming aesthetic: Rajdhani display font, Inter body, JetBrains Mono for data
- Deep navy-black base (`#0a0c12`) with electric cyan (`#00e5ff`) accent and amber gold (`#ffb300`) for rankings
- "KnightFall Chess" brand with glowing logo icon
- Mode selection cards: **1v1 Duel** and **Tournament**

### 1v1 Duel Mode
- Player name entry screen
- Launches directly into the game screen with both players on the same device (`myRole = 'both'`)

### Tournament Mode (Round-Robin)
- Player count selector (3–8 players) with name entry fields
- **Round-robin scheduling** using the circle method — every player faces every other player exactly once
- **Fixture list** grouped by round with status badges (Pending / Live / Done)
- **Match room buttons** per fixture: "Open Match Room" / "Rejoin Match Room"
- **Leaderboard** — WCC-style standings table: Points, Wins, Draws, Losses, Played; sorted by Pts → W → Name
- Scoring: Win = 1 pt, Draw = 0.5 pt, Loss = 0 pt
- Tournament champion banner shown when all fixtures complete
- Tabs: Fixtures / Leaderboard

### Game Screen
- Professional header with player nameplates (glow on active turn)
- Captured pieces strip above/below board
- Move history sidebar with algebraic notation, current move highlighted in cyan
- Role badge in sidebar
- Tournament match score display (when in tournament mode)
- Undo, Flip, Draw, Reset buttons

---

## Iteration 7 — Tournament Rooms in New Tabs + Role Selection + Board Flip

**Prompt:** Match room buttons should open a new tab. New tab should ask whether you are Player 1, Player 2, or a Spectator. Players can only move their own pieces. Spectators cannot move pieces. Add a board flip button.

**Changes:**

### New-Tab Match Rooms
- `openMatchRoom()` calls `window.open(url, '_blank')` with fixture data encoded in the URL hash as JSON: `#room={"mode":"room","white":"...","black":"...","round":N,"fixtureId":N}`
- No server required — all state in the URL
- On load, `checkRoomHash()` detects the hash and calls `showRoleScreen()` instead of showing home

### Role Selection Screen
- Three role cards per room: **[White player name]**, **[Black player name]**, **Spectator**
- `myRole` variable: `'white'` | `'black'` | `'spectator'` | `'both'` (local duel)
- `canMovePiece()` enforces role: white can only move white pieces on white's turn, etc.
- Spectator banner shown across top of game when in spectator mode
- Black player's board auto-flipped (they see their pieces at bottom by default)

### Result Reporting Back to Hub
- When game ends in a room tab: `window.opener.postMessage({type:'match_result', fixtureId, result})` sends result to the hub tab
- Hub tab listens via `window.addEventListener('message', ...)` and updates leaderboard/fixture automatically

### Board Flip
- **⇅ Flip** button in sidebar toggles `boardFlipped` at any time during the game
- Rendering loop, coordinate labels (rank numbers, file letters), captured strips, and all click/drag coordinate calculations all respect `boardFlipped`
- Fully functional in both orientations

---

## Iteration 8 — Auto-Spectator for Late Room Joiners

**Prompt:** If Player 1 and Player 2 have already started the game, others joining should become viewers/spectators automatically without being asked.

**Changes:**

### localStorage Role Claiming
- Each fixture gets a `localStorage` key: `kf_room_<fixtureId>` storing `{white: bool, black: bool}`
- `getClaimed()` / `setClaimed()` / `clearClaim()` helpers manage the claim state

### Logic Flow
1. **First joiner** — no claims yet → full role selection screen shown
2. **Second joiner** — one slot claimed → role screen shown with taken card greyed out ("Already in game"), non-clickable
3. **Third+ joiners** — both slots claimed → `bothTaken === true` → `showRoleScreen()` calls `joinAs('spectator')` directly, skipping the selection screen entirely
4. **Tab close** — `beforeunload` event calls `clearClaim()` so the player can rejoin if they accidentally close their tab

---

## Iteration 9 — Board Size (Larger), Time Controls, Draw Offer

**Prompt:** Board is too small (like image 1). Make it fill the screen like chess.com (image 2). Add time controls before starting. Add draw offer system.

**Changes:**

### Larger Board
- `resizeBoard()` now calculates `SZ` from viewport height minus header height and player row heights, then cross-checks with available column width — the smaller value wins
- Board scales up to 820px, never below 260px
- `.board-col` padding reduced from 20px to 12px
- `side-col` widened to 280px

### Time Controls
- 12 presets across four categories:
  - **Bullet:** 1 min, 2+1
  - **Blitz:** 3 min, 3+2, 5 min, 5+3
  - **Rapid:** 10 min, 15+10
  - **Classical:** 30 min, 60 min, 90+30
  - **Untimed:** No clock
- Default: 10 min Rapid
- Clickable grid shown on both Duel Setup and Tournament Setup screens; selections sync between both grids
- Time control embedded in match room URL so all tabs in a tournament room use the same clock
- **Countdown timers** displayed next to captured pieces strips (above and below board)
- Active player's timer glows cyan; ≤30 seconds remaining turns red with pulse animation
- **Increment** added to player's clock after each move
- **Time Out** modal declares winner when clock hits zero
- Clocks pause while reviewing history

### Draw Offer
- **½ Draw** button in sidebar
- **Same device (Duel):** clicking offer immediately shows draw banner to the opponent side; they can Accept (stops clocks, records draw) or Decline
- **Cross-tab (Tournament rooms):** offer written to `localStorage` key `kf_draw_<fixtureId>`; opponent's tab polls every 1.5 seconds and shows the banner on detection
- Making any move automatically cancels a pending offer
- Spectators have Draw button disabled
- Draw accepted via banner triggers `triggerDrawResult()` which records result and shows modal

---

## Iteration 10 — Move Navigation (Back/Forward) + Game-Over UX Fix

**Prompt:** Add back and forward buttons to review previous moves (like chess.com). After a win/checkmate, show an OK button to stay on the board instead of immediately prompting to leave. Allow reviewing moves after game over.

**Changes:**

### Move Navigation System
- Four navigation buttons added above the action buttons in the sidebar:
  - `⏮` First move
  - `◀` Previous move
  - `▶` Next move
  - `▶▶` Return to live (latest) position
- `reviewIdx` tracks current position in history (`-1` = live, `0..n` = reviewing)
- `allMoves[]` stores a snapshot of the full verbose move history when review starts
- `rebuildBoardToIdx(idx)` replays moves on a temporary `Chess()` instance and renders that snapshot — the real live game object is never modified
- Clocks pause automatically when entering review mode
- An amber **"Reviewing move history"** banner appears across the top of the game when not at the latest position
- Clicking any move in the history list jumps directly to that position
- Making a real move while reviewing exits review mode and resumes from live position
- Pressing `▶▶` (to end) resumes clocks if the game is still in progress

### Game-Over Modal UX
- **Primary button is now "OK — Review Game"** which closes the modal and lets the user stay on the board, browse moves, and view the final checkmate/position
- Secondary buttons: "Play Again", "Tournament Hub" (if in tournament), "Close Room" (if in room tab), "Home"
- Tournament result is recorded immediately when `handleGameOver()` fires — not when the user clicks away — so score is committed even if they stay to review

---

## Iteration 11 — Stockfish Game Review Screen

**Prompt:** Add a post-game review screen with best-move suggestions per move, like chess.com. Use the strongest freely available engine.

**Engine:** Stockfish 16 NNUE — loaded via jsDelivr CDN as a browser WebAssembly build. Runs fully client-side with no server. Configured with 128 MB hash and depth 18 analysis per position.

### Review Screen Layout
- Accessed via **📊 Analyse Game** button in the game-over modal (also appears after timeout/draw)
- Full board canvas on the left, analysis panel on the right (stacks vertically on mobile)
- Engine status dot: grey (loading) → amber pulse (analysing) → green (ready)

### Analysis Pipeline (`runFullAnalysis`)
1. Rebuilds every position in the game using a temporary `Chess()` instance
2. Queues all positions as Stockfish jobs via `sfAnalyse()` (serialised promise queue to avoid spamming the engine)
3. Stockfish evaluates each position at depth 18, returns centipawn score and best-move principal variation
4. Each move is classified by centipawn loss compared to Stockfish's recommended move:

| Centipawn Loss | Classification |
|---|---|
| 0 | ★ Best |
| 1–10 | !! Excellent |
| 11–25 | ! Good |
| 26–50 | ?! Inaccuracy |
| 51–100 | ? Mistake |
| 101+ | ?? Blunder |
| Moves 1–10 | 📖 Book |

### Features
- **Accuracy score** per player — uses the chess.com/Lichess exponential formula: `103.17 × e^(−0.04354 × avgCpLoss) − 3.17`
- **Classification summary pills** — colour-coded count of Best / Excellent / Good / Inaccuracy / Mistake / Blunder across the game
- **Eval bar** — horizontal bar showing White/Black advantage; updates on every move; displays centipawn value or "M♞" for forced mate
- **Best-move arrow** — cyan arrow drawn on the board showing Stockfish's recommended move for the current position
- **Best continuation line** — up to 5 moves of Stockfish's suggested continuation in SAN notation
- **Detail card** per move showing: move played, best move, centipawn loss, eval after move, classification badge
- **Move list with annotations** — every move shows its classification symbol inline (★ !! ! ?! ? ??)
- **Keyboard navigation** — ← → arrow keys step through moves; ↑ ↓ jump to start/end
- **Clickable move list** — clicking any move in the list jumps the board to that position
- Stockfish is preloaded on app boot so it's ready immediately when review opens

---

## Iteration 12 — Walnut & Ash Wood Board Theme

**Prompt:** Change the chessboard theme to a Walnut & Ash / wooden theme.

**Color palette:**

| Element | Color | Hex |
|---|---|---|
| Light squares | Ash wood — warm blonde cream | `#E8D5B0` |
| Dark squares | Walnut — rich dark brown | `#7B4A2D` |
| Coordinate labels (on light) | Darker ash tone | `#8B6343` |
| Coordinate labels (on dark) | Light ash highlight | `#C8A87A` |
| Selection highlight | Warm gold wash | `rgba(210,160,40,0.38)` |
| Valid move dot | Deep gold | `rgba(210,160,40,0.82)` |
| Valid move ring (capture) | Gold ring | `rgba(210,160,40,0.70)` |
| Last-move highlight | Soft amber | `rgba(255,200,60,0.32)` |
| Check highlight | Deep red | `rgba(200,40,40,0.55)` |
| White piece fill | Warm ivory | `#F5F0E8` |
| White piece stroke | Dark walnut | `#3D1F0A` |
| White piece accent line | Walnut | `#7B4A2D` |
| Black piece fill | Very dark espresso | `#1A0E06` |
| Black piece stroke | Ash highlight | `#C8A87A` |
| Black piece accent line | Warm gold | `#D2A028` |

**Other changes:**
- Canvas box-shadow updated to a warm wood glow with a dark walnut 2px border ring
- Eval bar gradient changed from cyan to warm amber/gold to harmonise with the board
- Stockfish best-move arrow changed from cyan to gold for visibility against walnut squares
- All four color locations updated: main game CLR object, review board hardcoded colors, coordinate label fills, last-move tint

---

## Iteration 13 — Glass Piece Theme (Full v2)

**Prompt:** Design the glass theme for the chess pieces properly.

### Rendering pipeline (7 layers per piece, bottom → top)

| Layer | Technique | Purpose |
|---|---|---|
| 0 | Radial gradient ellipse | Ambient occlusion pool — grounds piece on square |
| 1 | 3-stop radial gradient fill | Glass body: bright core → mid glass → transparent edge |
| 2 | Wide semi-transparent stroke | Outer Fresnel rim — edge glow from oblique angles |
| 3 | Frosted central radial | Inner face thickness — gives illusion of glass depth |
| 4 | Thin bright inner stroke | Sharp inner rim highlight — crisp glass edge |
| 5 | Small upper-left ellipse | Primary specular — direct light source reflection |
| 6 | Soft lower-right ellipse | Caustic patch — light refracted through the glass body |

### Color palettes

**White glass — Icy crystal:**
- Core: `rgba(245,252,255,0.96)` — near-white with blue tint
- Mid: `rgba(180,225,250,0.60)` — aqua-blue glass
- Edge: `rgba(100,175,220,0.28)` — nearly transparent
- Specular: `rgba(255,255,255,0.98)` — brilliant white catch light
- Caustic: `rgba(160,220,255,0.30)` — soft blue refraction

**Black glass — Smoked obsidian:**
- Core: `rgba(30,25,90,0.97)` — deep indigo
- Mid: `rgba(55,40,130,0.80)` — violet subsurface
- Edge: `rgba(80,60,160,0.35)` — dark purple edge
- Rim: `rgba(160,175,255,0.85)` — blue-violet edge glow
- Caustic: `rgba(120,140,255,0.28)` — indigo refraction

### Piece-specific improvements

**Pawn** — Three-section build: platform base + waist trapezoid + neck + head ball. Each section individually glass-rendered with own gradient centre.

**Rook** — Three separate merlon towers (not a single crenellation bar). Engraved window slot on the tower body (dark ellipse + inner rim). Horizontal shelf line.

**Knight** — Fully redrawn horse profile with anatomically correct curves: jaw, forehead, poll, cheek, muzzle. Ear triangle. Three-strand mane (separate bezier strokes). Eye with socket hollow + iris + pupil + catch-light. Nostril ellipse. Bridle line detail.

**Bishop** — Mitred body shape (pointed like a real bishop's mitre). Equator band. Collar disk. Finial ball + pin tip.

**Queen** — Five crown orbs at different heights (centre tallest, outer two lowest) connected to collar by individual glass stems. Collar ring. Waist accent line.

**King** — Wider barrel body than queen. Crown band ring above collar. Full cross rendered as two intersecting rounded rectangles, each with own glass gradient. Extra specular on cross centre.

---

*Last updated: Iteration 13*
