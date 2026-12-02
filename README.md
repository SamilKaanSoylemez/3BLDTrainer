# Speedcubing Tools & Trainers

A collection of self-contained, zero-dependency, single-file HTML applications for speedcubing practice and algorithm learning. Every tool runs offline directly in any modern web browser with no build step, external scripts, or server backend required.

## Included Tools

### 1. Main Trainer — 3×3 & 3BLD Trainer

The core dual-mode training hub featuring a precision timer, scramble generator, interactive 3D/2D cube previews, step-by-step algorithm/memo animations, and a built-in Kociemba two-phase solver.

* **Dual Training Modes:**
  * **3×3 Speedsolving:** Single-phase timer with hold-to-start (`Space` or customizable key / full-screen touch pad on mobile), WCA-style or custom scrambles, and full CFOP algorithm library (Cross, 41 F2L cases, 2-Look & 57 1-Look OLL, 2-Look & 21 1-Look PLL).
  * **3×3 Blindfolded (3BLD):** Split timer (tracking Memorization and Execution phases separately, with a single-timer toggle), WCA 3BLD scrambles (with wide-move orientation rotations), Random, Only-Corner, and Only-Edge scramble generators.
* **3BLD Memo Engine & Customization:**
  * Automatic cycle tracing with interactive cycle-break overrides (click the first letter of any cycle to pick an alternate break-in sticker).
  * Customizable letter schemes (Speffz default + Turkish characters `Ç Ğ İ Ö Ş Ü`), custom buffer selection (OP `UR`/`LUB`, M2 `DF`, 3-Style `UF`/`UFR`, or any custom piece), and drag-and-drop / ranked cycle-break priority ordering.
  * Configurable cycle-break markers (`|`, parentheses, or none), bracketed edge flips / corner twists, pseudo-swap parity handling, and a custom letter-pair word matrix (`AB = word`) with import/export.
* **Algorithm Library & Memo Animation:**
  * Built-in libraries for Old Pochmann, M2 (including wide-move setups and IS Shortcuts), 3-Style commutators, and CFOP, plus full custom algorithm management (create, edit, set alternatives/mains, track status as *Neutral*, *Learning*, or *Finished*, and import/export Markdown tables).
  * **3D Cubie & 2D Net Animator:** Step through any algorithm or an entire 3BLD memo sequence move-by-move with adjustable playback speed (`0.25×`–`4×`), single-step pauses, and an integrated Kociemba solver that generates practice scrambles for any mid-solve state.
* **Statistics, History & Appearance:**
  * Tracks attempts, success rate, best single, session mean, Best Ao5, Best Ao12, and average memo time, with detailed solve/average cards exportable as text or PNG.
  * 11 built-in themes (Light, Dark, Midnight, Slate, Sepia, Forest, Ocean, Rose, AMOLED, Sunset, System), custom accent colors, fonts, corner radius, custom blurred background images, 3 save slots, and base64 settings import/export.

### 2. BLD Recall — Letter-Pair & Algorithm Flashcard Trainer

A dedicated flashcard and active-recall drill trainer built to build instant muscle memory for 3BLD letter-pair images and algorithm sets.

* **Three Drill Modes:**
  * **Pair → Word:** Shows a two-letter target pair (e.g., `AB`, along with its sticker transition such as `UB → UR`) and reveals your associated memory word/image and matching algorithm.
  * **Word → Pair:** Reverse recall—prompts you with a saved memory word and tests whether you can recall the exact two-letter pair and sticker positions.
  * **Algorithm Recall:** Prompts you with an algorithm name from your imported library (filterable by method or search query) and reveals the move sequence.
* **Smart Round Progression & Filtering:**
  * Tracks round progress so items marked "Got it" are removed from the active pool until every remaining item in the round is completed.
  * Filter drills by piece type (Edges, Corners, or Both), custom Edge/Corner buffers (automatically excluding buffer targets), or specific first letters (e.g., `ABCD`) to isolate weak sets.
  * Keyboard-driven workflow: `Space` / `Enter` to reveal and advance, `Y` / `→` for Got it, and `N` / `←` for Missed.
* **Analytics & Weak-Spot Tracking:**
  * Tracks total attempts, overall accuracy, current streak, best streak, session score, and highlights your Top 6 Most Missed pairs or algorithms.
* **Custom Letter Scheme & Library Management:**
  * Full Speffz-compatible letter scheme editor (`sch.e` / `sch.c`) with duplicate-letter collision warnings, plus quick pair-word and algorithm editors.
* **Multi-Format Import & Export (`.txt`, `.md`, `.json`, `.csv`, `.xlsx`):**
  * Features a built-in, zero-dependency Excel (`.xlsx`) reader and writer—export or import your letter-pair grid as a 2D matrix spreadsheet (`A`–`X` rows × columns) or your algorithm library as a 4-column table (`Method | SubTitle | AlgName | Alg`), alongside pipe-delimited Markdown tables and BLDTrainer-compatible JSON.

### 3. LoopCube — Algorithm Order Calculator & 3D Visualizer

An interactive mathematical sandbox and 3D cube simulator that computes the exact cycle period (order) of any Rubik's Cube algorithm—how many repetitions it takes to return the cube to its solved state—and animates the execution in 3D.

* **Instant Algorithm Order Computation:**
  * Parses outer faces (`R L U D F B`), wide moves (`Rw`/`r`, etc.), slice turns (`M E S`), and cube rotations (`x y z`) up to 150 moves, calculating the exact repetition count (up to 20,000 iterations) in real time.
* **Interactive 3D Cube with Ghost Rear-View Mirrors:**
  * Full CSS 3D cubie renderer with drag-to-orbit camera controls and floating rear-face ghost stickers that automatically reveal hidden back/bottom faces as you rotate the cube.
  * Custom Top and Front color orientation selectors (automatically constraining adjacent faces) to match your personal solving color scheme.
* **Playback & Step Controls:**
  * Play/Pause, step Forward or Back move-by-move, Restart, adjust animation speed (`0.5×`, `1×`, `2×`, `4×`), and toggle between *Play: Once* (1 repetition), *Loop* (continuous), and *Full Cycle* (plays through the entire calculated period back to solved), with live move highlighting and repetition tracking.

### 4. 2-Sided LL Recognition Trainer — PLL & OLL 2-Sided Recognition Suite

A dedicated trainer and reference database for recognizing all 21 PLL and 57 OLL cases using only the Top (`U`), Front (`F`), and Right (`R`) faces—eliminating cube rotations and `U`-layer AUF peeks during Last Layer execution.

* **Interactive 2-Sided Recognition Database (PLL & OLL):**
  * **PLL 4-Angle Breakdown:** Displays every PLL across all 4 `y`-rotation angles with toggleable on-cube visual notation overlays (dots for headlights, `x`/`o` for adjacent/opposite middle stickers, solid bars for blocks, and curved pink/indigo/black relational arrows).
  * **Group Similars & Abbreviations Mode:** Group PLL views across families by visual pattern (`BBB`, `HOH`/`HXH`, `BBO`/`BBX`, `OBB`/`XBB`, `---`) to study look-alike cases side-by-side, switch between compact shorthand codes (`FL`, `FM`, `FR`, `RL`, `RM`, `RR`) and full descriptions, and toggle hidden back-face stickers on/off.
  * **OLL Shape Catalog:** Filter all 57 OLL cases across 13 shape groups (Dot, Cross, Line, Square, Lightning, Fish, Knight, Awkward, P/T/C/W/L-shapes) with edge/corner counts and corner-twist deduction tips.
* **Timed Multiple-Choice Recognition Quiz:**
  * Supports PLL, OLL, or Mixed modes with OLL shape group filters, 4 PLL Difficulty tiers (Default, Easy [headlights + bar/block], Intermediate, Hard [no bars, blocks, or headlights]), Smart Practice weighted scheduling toward weak/slow cases, Picture Answers, optional Hide Timer, and stackmat-style 0.5s hold-to-start (`Space` or touch) with `1`–`6` hotkeys.
  * **Wrong-Answer Diagnostic Comparison:** Reveals hidden back/left stickers, displays all 6 choices rotated to the closest matching angle, and explains the exact sticker relationship differentiating your guess from the target case.
  * Includes a per-case breakdown table tracking Best time, Average time, Accuracy, and individual case toggles.
* **2-Sided Match Game:**
  * Speed-matching puzzle pairing 3, 4, or 6 case cards (name + top-down thumbnail) with their corresponding 2-sided isometric views, playable at Same Angle or Rotated (`U`/`y` randomized) with mistake tracking and personal best records.

### 5. ZBLL Trainer — 472-Case ZBLL Reference, Learning Tracker & 3D Visualizer

A comprehensive browser-based ZBLL trainer and reference library covering all 472 ZBLL cases across 7 subsets (`U`, `L`, `T`, `H`, `Pi`, `S` [Sune], `AS` [Antisune]) with nearly 1,800 algorithms, organized by corner permutation recognition subgroups.

* **Subgroup-Structured Case Catalog & Filtering:**
  * Organizes each subset into its standard corner-recognition subgroups (`Solved / 2GLL`, `Diag`, and `Front/Back/Left/Right-Bar / Adj` variants) with subgroup headers, recognition notes, and live per-subgroup completion counts.
  * Filter by subset tab, subgroup tab, learning status (*Default*, *Learning*, *Learnt*), or instant search across case IDs, subgroup labels, and algorithm notation.
* **Algorithm Management & Setup Generator:**
  * Every case displays a dynamically generated top-down `U`-layer SVG diagram, a primary algorithm, and expandable Alternatives—allowing you to promote any alternative to Make main and track individual statuses (*Default*, *Learning*, *Learnt*).
  * **On-Demand Setup Sequences:** Toggle and copy the exact inverse setup scramble for any algorithm, dynamically adjusted to your chosen Top and Front cube orientation colors.
* **Interactive 3D Cube Visualizer:**
  * Plays any main or alternative algorithm on a custom 3D HTML5 Canvas cube with adjustable playback speed (`0.25×`–`4.00×`), step-by-step controls (Play/Pause, Previous, Next, Restart, or clickable move chips), keyboard shortcuts (`Space`, `←`, `→`, `Esc`), and toggleable translucent hidden back-face stickers.
* **Progress Tracking & JSON Backup:**
  * Displays a global progress bar (*Learnt* / *Learning* / *To go*), supports smart list sorting (*Learning algs at top*, *Learnt algs at bottom*), includes Dark/Light theme switching, and supports full JSON Export / Import and main-algorithm reset with prototype-safe `localStorage` validation.

### 6. F2L Trainer — 41-Case Multi-Slot F2L Reference, Learning Tracker & 3D Visualizer

An interactive, single-file First Two Layers (F2L) trainer covering all 41 standard F2L cases across 6 structural categories (Free, Disconnected, Connected, Corner in slot, Edge in slot, Pieces in slot), with full multi-slot support for Front Right (FR), Front Left (FL), Back Left (BL), and Back Right (BR) insertions (164 case-slot combinations and 600+ algorithms).

* **Multi-Slot & Category Filtering:**
  * Defaults to the 41 Front Right (FR) cases for focused learning, with a Show other slots toggle that expands the library to all 4 F2L slots (`FR`, `FL`, `BL`, `BR`) alongside a dedicated slot selector and per-case setup scramble notes.
  * Filter by structural category tab, individual F2L sub-case (`F2L 1`–`F2L 41`), learning status (*Default*, *Learning*, *Learnt*), or live text search across case numbers, slots, and algorithm notation.
* **Isometric 3D SVG Diagrams & Cube Color Masking:**
  * Renders an isometric 3D SVG preview for every case—complete with translucent floating back-face stickers—matching your selected Top and Front color orientation.
  * Greys out unrelated Last Layer pieces by default to keep focus on the F2L pair, with a Show all cube colors toggle to inspect full-cube sticker states.
* **Algorithm Management & Inverse Setup Generator:**
  * Displays a primary algorithm and expandable Alternatives per case/slot, allowing you to promote any alternative with Make main and track individual learning statuses.
  * Generates and copies the exact inverse setup scramble from solved for any algorithm.
* **Interactive 3D Cube Visualizer & JSON Backup:**
  * Animates any main or alternative algorithm on a 3D HTML5 Canvas cube with adjustable speed (`0.25×`–`4.00×`), step-by-step playback controls (Play/Pause, Previous, Next, Restart, clickable move chips), keyboard shortcuts (`Space`, `←`, `→`, `Esc`), and toggleable hidden back-face stickers.
  * Includes Dark/Light theme switching, smart list sorting (*Learning algs at top*, *Learnt algs at bottom*), and full JSON Export / Import and main-algorithm reset with `localStorage` validation.

### 7. PLL Trainer — 21-Case PLL Reference, Learning Tracker & 3D Visualizer

A standalone Permutation of the Last Layer (PLL) trainer covering all **21 standard PLL cases** across **3 permutation categories** (*Adj Swap*, *Opp Swap*, and *EPLL*) with **80+ algorithms**.

* **Category & Case Filtering:**
  * Filter by permutation category tab (*Adjacent Swap*, *Opposite Swap*, *Edges Only [EPLL]*), individual PLL case (`Aa` through `Z`), learning status (*Default*, *Learning*, *Learnt*), or instant search across case names and algorithm notation.
* **Isometric 3D SVG Diagrams & Last-Layer Color Masking:**
  * Displays an isometric 3D SVG preview for every PLL case with floating back-face stickers matching your selected **Top** and **Front** cube orientation.
  * Highlights Last Layer stickers while greying out the F2L layers by default for clear permutation recognition, with a **Show all cube colors** toggle to view the full cube.
* **Algorithm Management & Setup Generator:**
  * Presents a primary algorithm alongside expandable **Alternatives** for each case, letting you promote any alternative with **Make main** and track individual learning progress (*Default*, *Learning*, *Learnt*).
  * Includes a one-click **Setup** toggle and copy button displaying the exact setup sequence from solved for every case.
* **Interactive 3D Cube Visualizer & JSON Backup:**
  * Plays any main or alternative algorithm on a 3D HTML5 Canvas cube with adjustable playback speed (`0.25×`–`4.00×`), step-by-step controls (`Play/Pause`, `Previous`, `Next`, `Restart`, clickable move chips), keyboard shortcuts (`Space`, `←`, `→`, `Esc`), and toggleable translucent hidden back-face stickers.
  * Tracks global completion progress (*Learnt* / *Learning* / *To go*), supports smart list sorting (*Learning algs at top*, *Learnt algs at bottom*), Dark/Light themes, and full **JSON Export / Import** and main-algorithm reset with `localStorage` validation.

### 8. OLL Trainer — 57-Case OLL Reference, Learning Tracker & 3D Visualizer

A standalone Orientation of the Last Layer (OLL) trainer covering all **57 standard OLL cases** organized across **14 visual shape groups** (*Dot Case*, *Square Shapes*, *Lightning Shapes*, *Fish Shapes*, *Knight Move Shapes*, *OCLL*, *All Corners Oriented*, *Awkward Shapes*, *P Shapes*, *T Shapes*, *C Shapes*, *W Shapes*, *L Shapes*, and *Line Shapes*) with **220+ algorithms**.

* **Shape-Group & Case Filtering:**
  * Filter by any of the 14 shape-group tabs, individual OLL case (`OLL 1`–`OLL 57`), learning status (*Default*, *Learning*, *Learnt*), or live text search across case IDs, shape descriptions, and algorithm notation.
* **Isometric 3D SVG Diagrams & Top-Sticker Highlighting:**
  * Renders an isometric 3D SVG diagram with translucent rear-face stickers tailored to your chosen **Top** and **Front** color scheme.
  * Illuminates only the top-color stickers on the Last Layer while greying out all other stickers by default to isolate the OLL pattern, with a **Show all cube colors** toggle for full-cube visibility.
* **Algorithm Management & Setup Generator:**
  * Displays a primary algorithm and expandable **Alternatives** for every case, allowing you to promote any alternative with **Make main** and track individual statuses (*Default*, *Learning*, *Learnt*).
  * Provides an expandable, copyable **Setup** scramble from solved for every case.
* **Interactive 3D Cube Visualizer & JSON Backup:**
  * Animates any main or alternative algorithm on a 3D HTML5 Canvas cube with adjustable speed (`0.25×`–`4.00×`), step-by-step controls (`Play/Pause`, `Previous`, `Next`, `Restart`, clickable move chips), keyboard shortcuts (`Space`, `←`, `→`, `Esc`), and toggleable hidden back-face stickers.
  * Features a live global progress bar (*Learnt* / *Learning* / *To go*), smart list sorting (*Learning algs at top*, *Learnt algs at bottom*), Dark/Light theme switching, and full **JSON Export / Import** and main-algorithm reset with `localStorage` validation.

## Getting Started

1. Clone or download this repository:

   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```

2. Open any `.html` file directly in your browser (Chrome, Firefox, Edge, or Safari)—no installation, dependencies, or internet connection needed.

3. All progress, custom algorithms, and theme preferences are saved locally in your browser via `localStorage`, and each tool includes built-in **JSON Export / Import** for backup and transfer across devices.

## Architecture & Privacy

* **Single-File Standalone Design:** Each tool bundles all HTML, CSS, JavaScript, and algorithm datasets into a single `.html` file with strict Content Security Policy (`CSP`) headers (`default-src 'none'; connect-src 'none'`).
* **100% Local & Offline:** Zero network requests, analytics, or external CDNs—your training progress never leaves your device unless you export it.

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.