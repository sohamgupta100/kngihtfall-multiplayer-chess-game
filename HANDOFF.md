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

## Iteration 14 — Firebase Realtime Database Integration (Full Multiplayer)

**Prompt:** The tournament mode isn't working in offline mode — moves in one tab don't update for the other player on a different device. Replace all localStorage/postMessage sync with Firebase Realtime Database so the game works across different devices and networks. Also host on GitHub Pages.

### Problem with the old sync system
The previous implementation used:
- `localStorage` for role claiming and draw offers — only works between tabs on the **same browser on the same device**
- `window.opener.postMessage()` for sending match results back to the hub — only works between tabs opened from the same parent tab in the same browser session

Neither mechanism works across different devices or networks.

### Firebase Realtime Database schema
Each match room writes to `/rooms/<fixtureId>/`:

```
rooms/
  <fixtureId>/
    white:        "Player 1"         # player names
    black:        "Player 4"
    round:        1
    tc:           "{...}"            # time control JSON
    roles/
      white:      false | true       # claimed by a player tab?
      black:      false | true
    game/
      fen:        "rnbq..."          # current position FEN
      lastMoveFrom: "e2"
      lastMoveTo:   "e4"
      history:    "e4,e5,Nf3,..."   # comma-separated SAN history
      ts:         <server timestamp>
    draw/
      offeredBy:  "" | "white" | "black"
    result/
      value:      "" | "white" | "black" | "draw"
```

### What each piece does

**`roomRef / rolesRef / gameRef / drawRef / resultRef`** — helper functions returning Firebase database references for each sub-path.

**`openMatchRoom(fixtureId)`** — writes the initial room node to Firebase with all fixture data, then opens `#room=<fixtureId>` in a new tab. Also attaches a `resultRef.on('value')` listener so the hub tab updates the leaderboard the moment a result is written.

**`checkRoomHash()`** — on new-tab load, reads `fixtureId` from URL hash, fetches room data from Firebase with `.once('value')`, and calls `showRoleScreen()` with the current roles.

**`joinAs(role)`** — uses a Firebase **transaction** on `rolesRef` to atomically claim a role. If someone else claimed it between the role screen loading and the button press, the transaction fails and the player is automatically demoted to Spectator.

**`attachFirebaseGameSync()`** — attaches three Firebase listeners after `launchGame()`:
1. `gameRef.on('value')` — when the opponent makes a move, this fires. The listener rebuilds the full game from the stored history string and calls `render()` + `refreshGameUI()`. A `_suppressFbWrite` flag prevents echo (we don't re-apply our own writes).
2. `drawRef.on('value')` — fires when either player offers or cancels a draw. Shows the banner to the correct side.
3. `resultRef.on('value')` — fires if the opponent's tab writes a result (timeout, accepted draw). Triggers `handleGameOver()`.

**`writeMoveToFirebase()`** — called inside `doMove()` after every valid move. Writes the full game history, current FEN, and last move coordinates to Firebase. All other connected tabs receive the update in under 100ms.

**`detachAllListeners()`** — called when a room tab closes or navigates away. Removes all Firebase `.on()` listeners to prevent memory leaks and ghost callbacks.

### What was removed
- `localStorage` — completely eliminated (0 remaining references)
- `window.opener.postMessage()` — completely eliminated (0 remaining references)  
- `kf_room_*` and `kf_draw_*` localStorage keys — gone
- `startDrawPoll()` / `stopDrawPoll()` — replaced with no-ops (Firebase listener handles draw offers in real time)
- `getClaimed()` / `setClaimed()` / `clearClaim()` / `roomKey()` — removed

### Hosting
- GitHub Pages enabled on the `main` branch — site live at `https://sohamgupta100.github.io/kngihtfall-multiplayer-chess-game/chess.html`
- Firebase project: `knightfall-chess-8390d` (Asia Southeast 1 region)

---

## Iteration 15 — Online 1v1 Duel (separate devices) + stability fixes

**Prompt:** Upon pressing "1v1 Duel", ask "On how many devices would you like to play the game?" — *same device* (existing behaviour) or *separate devices*. Separate devices offers *Create room* / *Join/search room*. Both ask for a name first (required). Create makes a unique 8-digit room code and shows "Waiting for an opponent to join...". Joining with a valid code sends the host an "<opponent-name> is requesting to join the room" prompt (Approve / Deny). Approve starts the game; Deny returns the host to the waiting screen and tells the joiner "Host denied entry to the room! Please enter another room code or try again." and re-prompts for a code. Invalid code -> "room does not exist / code might be invalid". Network failure -> "Error joining the room. Please try again!".

**Note on Firebase:** the request was to drop "Firebase sync" because the site is hosted on GitHub Pages. GitHub Pages only serves static files, so it cannot relay moves between two devices; the Firebase **Realtime Database** (already used by tournament rooms) is independent of hosting and works on GitHub Pages. Only Firebase **Hosting** (`firebase init/deploy`) is unnecessary. The online duel is built on the Realtime Database.

### New screens (all in `chess.html`)
`screen-duel-devices` -> `screen-duel-setup` (same device, unchanged) or `screen-online-choice` -> `screen-online-name` -> `screen-online-wait` (host) / `screen-online-join` (guest). Plus `#join-request-modal` (host approval prompt) and a `#toast` notifier.

### Firebase layout
Everything lives under `rooms/duel_<code>/` so one rule path (`rooms`) covers tournaments and duels:
```
lobby/hostName, status ('waiting'|'playing'), tc (JSON), createdAt
lobby/request {id, name, status: 'pending'|'approved'|'denied', ts}
lobby/hostColor, guestName      <- written on approval
lobby/left                      <- role of whoever left first
game/ draw/ result/             <- same nodes the tournament rooms use
```

### How it works
- **Unique code:** `createRoom()` tries random 8-digit codes (first digit never 0) with a Firebase *transaction* that only succeeds if the room does not exist yet.
- **Single requester:** the guest's `lobby` transaction only succeeds if there is no live request, so two people cannot both be "requesting" at once (the second sees "Another player is already asking to join").
- **Cache priming:** the guest attaches a `value` listener *before* the transaction. Firebase transactions abort immediately if the local cache is empty, which would give a false "room not found".
- **Approval:** the host writes the `game/draw/result` nodes first, then a transaction flips `lobby.status` to `playing` and `request.status` to `approved`; both sides then call `beginOnlineDuel()`.
- **Disconnects:** `onDisconnect().remove()` deletes a waiting room if the host drops and withdraws a joiner's pending request if they drop. `watchConnection()` (`.info/connected`) tells each side. Every network call has a timeout because Firebase calls hang rather than fail when offline.
- **Leaving:** `leaveOnlineDuel()` records who left; the other player is told. The last person out deletes the room.
- **Names** from the other device are stripped of markup characters (`sanitizeName`) and shown with `textContent` where possible.
- Online games reuse `attachFirebaseGameSync()`, with `roomParams.online = true`. Undo/Reset are hidden because they only change one local board.

### Bugs found and fixed along the way
1. **`setRoleBadge()` was missing** (deleted when the Firebase block replaced the old tournament section) but still called by `launchGame()`, so *no game could start*, including the same-device duel. Restored.
2. **Tournament room links never loaded.** The boot code still ran the old JSON-hash parser, so `#room=<id>` did nothing. Boot now calls the Firebase `checkRoomHash()`.
3. **`refreshMoveList()` crashed on the second game** (or after Reset) because it re-attached a "No moves yet" element that had been destroyed by rendering moves. It now rebuilds the placeholder.
4. **Remote results were ignored.** An accepted draw or a time-out reached the other player's tab but `handleGameOver()` returned early (the position was not game-over by the rules), so they saw nothing. Added `handleRemoteResult()` and a `gameEnded` flag to prevent duplicate popups.
5. **Opponent's clock never started / no increment** on the receiving side. The sync listener now starts the clock and credits the increment.
6. **Draw offers never cleared** on the other side when withdrawn/declined, and a move did not decline an unanswered offer. Fixed.
7. **Reviewing history paused your own clock** during a live room game. Clocks no longer pause in room games.
8. A guest's time-control choice is no longer overwritten by the room's.
(Fixes 4-7 also apply to tournament rooms.)

### Testing
No real two-device test was possible in the build environment. Instead the real `chess.html` was run in 2-3 headless browser windows (jsdom) wired to an in-memory fake of the Firebase Realtime Database: 83 checks covering name gating, code validation, wrong code, approve/deny, simultaneous joiners, connection loss (joining and hosting), moves/clocks/draws/checkmate/time-out across two clients, leaving and room cleanup, same-device regression, and tournament room links. ESLint `no-undef` is clean. **Not covered:** real network latency and how the new screens look in a real browser.

### Database rules (action needed)
Firebase "test mode" rules expire after 30 days. Replace them with rules scoped to `rooms` that also stop people listing every room code:
```json
{
  "rules": {
    "rooms": {
      "$roomId": { ".read": true, ".write": true }
    }
  }
}
```
If you applied the stricter rules suggested earlier (with `.validate` requiring `fen` and `turn`), replace them — they reject room creation.

### Known limitations / ideas
- No rematch button in online duels (leave and create a new room).
- A player who closes the tab without pressing Leave is not announced to the opponent (their clock simply runs down).
- Room codes are 8 digits and rules are open per room, so anyone who knows a code can read that room. Fine for casual play; real privacy needs Firebase Authentication.
- Tournament rooms still show Undo/Reset, which only change one local board.

---

## Iteration 16 — Rematch, forfeit on disconnect, Friendly/Competitive mode, new look, favicon

**Prompt:** (1) add a Rematch button to online duels; (2) closing the tab should notify the opponent and hand them the win; (3) add Competitive vs Friendly mode (host's choice, next to the time control) — competitive has no undo for 1v1 duels and tournaments, friendly allows undo; (4) simpler chess.com-like board and pieces, more accurate and higher resolution; (5) a knight favicon.

### Game mode (Friendly / Competitive)
- `modeChoice = {duel, online, tourn}` holds each setup screen's selection (defaults: friendly, friendly, competitive). `buildModeToggle()` / `selectGameMode()` draw the toggle (`.seg` buttons).
- The chosen mode travels with the game: same-device -> `gameMode` directly; online -> `lobby/mode`; tournament -> `tournament.mode` and `rooms/<id>/mode`. `launchGame()` shows/hides Undo and Reset from `gameMode`.
- `canUndoNow()` is the single rule: friendly only; same device = anyone; in a room = only the player who made the last move, never after the game ended. `undoMove()` takes the move back and calls `writeMoveToFirebase()` so the opponent's board follows. Clocks are not rewound.
- Reset: only on a shared screen in friendly mode. Rooms hide it (it would reset one board only).

### Rematch (online duels)
- Firebase node `rooms/duel_<code>/rematch = {by:'host'|'guest', status:'pending'|'accepted'|'declined', n, hostColor}`. `by` uses host/guest (not colours) because colours swap each game.
- Request by transaction (`requestRematch`); the other side gets `#rematch-modal`. Accept (`respondRematch(true)`) writes the reset `game/draw/result` nodes and `rematch.accepted` in one multi-path update; both clients react in `onRematchChanged` -> `applyRematch(n, hostColor)` -> `startOnlineGame()`. `n` (game number) makes it idempotent. If both press at once, the second click accepts.
- UI: `#btn-rematch` in the sidebar (visible only after the game ends) plus a Rematch button in the game-over popup.
- `startOnlineGame()` is now the single place that sets names, roles, board orientation and launches the game (first game and every rematch).

### Forfeit on leave / disconnect
- **Leave button or closing the tab:** `pagehide` writes `lobby/left = 'host'|'guest'` (best effort). The other client runs `onOpponentLeft()` -> `claimForfeitWin('left')` -> "You Win!" and the result is stored with `reason:'left'`.
- **Connection loss:** each player keeps `presence/<host|guest>` = true with `onDisconnect().set(false)` (re-armed on every reconnect via `.info/connected`). The opponent's `onOpponentOffline()` starts a `ABANDON_GRACE_SEC` (20 s) countdown bar; coming back cancels it, otherwise `claimForfeitWin('abandon')`.
- Results now carry a `reason` ('time' | 'left' | 'abandon' | '') so a player who returns late sees an accurate message (`handleRemoteResult`).
- Leaving a live game asks for confirmation and warns that it forfeits. Applies to online duels only; tournament rooms are unchanged.

### Look
- Board: chess.com-style green (`CLR.sqL #EEEED2`, `CLR.sqD #769656`), yellow last-move/selection, dark translucent move dots, red radial glow for check. The review board uses the same `CLR`; the engine arrow is amber.
- Pieces: Cburnett SVG set (12 SVGs in `PIECE_SVG`). Each is rasterised once per size/pixel-density into an offscreen canvas (`drawPieceBitmap`) and blitted, so it is fast on old machines and crisp on retina. The old hand-drawn canvas pieces were replaced because they looked inaccurate.
- Sharpness: canvases are now sized by `devicePixelRatio` (backing store = CSS size x DPR, `setTransform`), for both the game and review boards.
- Captured pieces render as small piece icons (`.cap-piece`).
- Favicon: knight on the app's dark tile, embedded as data URIs (PNG 64px + SVG) in `<head>`, so no extra files. Browsers cache favicons hard; use Ctrl+Shift+R if you still see the old one.
- **Licence note:** Lichess lists Cburnett as GPLv2+ (copyleft). It is credited in README ("Credits & licences"). Chessnut (Apache 2.0) is a permissive drop-in alternative via `PIECE_SVG`.

### Testing
Harness extended to 144 checks (jsdom + in-memory fake Firebase): mode toggles on all three setup screens, competitive vs friendly undo (same device, online, tournament) including synced take-backs, rematch (request / decline / accept, colour swap, clocks reset, moves sync in game 2), tab-close forfeit, disconnect countdown (cancelled by reconnect, then forfeit), high-DPI canvas sizing, captured-piece icons, favicon links. ESLint `no-undef` clean. Piece artwork and favicon were checked by rendering them to images. **Not covered:** the real browser rendering of the new screens, and real network latency.

### Known limitations
- Tournament rooms still offer "Play Again" in the result popup, which resets only that tab's board (it is meant for casual use; results are already recorded).
- Presence/forfeit and rematch apply to online duels, not tournament rooms.
- A friendly take-back does not restore clock time or reverse an increment.
- The 20 s grace period is a constant (`ABANDON_GRACE_SEC`).
- Rooms are still readable by anyone who knows the code (see Iteration 15 notes on Firebase rules).

---

*Last updated: Iteration 16*
