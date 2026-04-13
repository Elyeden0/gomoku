# Gomoku — Design Specification

## Overview

A Gomoku game in Rust played on a configurable Goban (7x7 to 21x21, default 19x19). Two players place stones; first to align 5+ or capture 10 opponent stones wins. Features an AI opponent with 4 difficulty levels, visual themes, move analysis, and puzzle mode.

**GUI stack:** macroquad (board rendering) + egui via `egui-macroquad` (UI widgets).
**Architecture:** Cargo workspace with 4 library crates + 1 binary crate.

---

## 1. Core Game Engine (`gomoku-core`)

### Board Representation
- `Board` struct with a flat `Vec<Cell>` and configurable size (7x7 to 21x21).
- `Cell` enum: `Empty`, `Black`, `White`.
- Coordinate system: `(row, col)` tuple, 0-indexed.

### Game State
- Current player turn.
- Captures count per player (number of pairs captured).
- Move history: `Vec<Move>` for undo, replay, and analysis.
- Game status enum: `InProgress`, `WonByAlignment(Player)`, `WonByCapture(Player)`, `Draw`.

### Rules Engine
- `RuleSet` struct configured at game creation:
  - `board_size: u8` (7–21)
  - `captures_enabled: bool`
  - `double_three_enabled: bool`
  - `win_length: u8` (5)
  - `overline_allowed: bool` (always true per subject)
  - `opening: Opening` enum (`Standard`, `Swap`, `Swap2`)

#### Win Detection
- After each move, scan 4 directions (horizontal, vertical, 2 diagonals) from the placed stone.
- Count consecutive same-color stones in each direction. If any direction reaches 5+, trigger alignment win check.

#### Capture Detection
- After each move, check the 4 axes around the placed stone for the pattern: `[current, opponent, opponent, current]`.
- Each match removes the two opponent stones and increments capture count.
- If capture count reaches 5 pairs (10 stones), trigger capture win.

#### Endgame Capture Rule
- When 5-in-a-row is detected, check if the opponent can break the line by capturing a pair from it on their next move.
- If the aligning player has lost 4 pairs and the opponent can capture a 5th, the opponent wins by capture instead.
- If neither condition applies, alignment win stands.

#### Double-Three Validation
- Before placing a stone, simulate the placement and count free-three alignments it creates.
- A free-three: exactly 3 consecutive same-color stones with open ends on both sides, with room to extend to 5.
- If the move creates 2+ free-threes, it is forbidden (rejected by the engine).

#### Swap/Swap2 Opening
- **Swap:** Player 1 places first stone. Player 2 chooses to play as Black or White.
- **Swap2:** Player 1 places 2 black + 1 white stone. Player 2 chooses: play as White, play as Black, or place 1 additional black + 1 white stone (then Player 1 chooses color).
- Implemented as a state machine during the opening phase; after colors are assigned, normal play resumes.

### Presets
- **Standard:** 19x19, captures on, double-three on, standard opening.
- **Freestyle:** 19x19, captures off, double-three off, standard opening.
- **Custom:** User picks board size + individual toggles.

---

## 2. AI Engine (`gomoku-ai`)

### Core Algorithm
- **Minimax with alpha-beta pruning.**
- **Iterative deepening:** Search depth 1, 2, ... up to max depth for the difficulty level. Ensures a valid move is always available even if time is limited.
- **Move ordering:** Prioritize captures, direct threats (open fours), strong patterns (open threes), center proximity. Better ordering = more pruning = deeper search in the same time.

### Heuristic Evaluation Function
Scores a board position based on:
- **Alignment patterns:** Open fours, open threes, half-open threes/fours, broken patterns. Each has a weight.
- **Capture potential:** Pairs that can be captured on the next move.
- **Center control:** Stones closer to center score higher.
- **Threat count:** Positions requiring an immediate opponent response.
- Weights are tunable and will be refined through playtesting.

### 4 Difficulty Levels
| Level  | Max Depth | Mistake Rate                         |
|--------|-----------|--------------------------------------|
| Easy   | 2         | 40% chance: random from top 5 moves  |
| Medium | 5         | 15% chance: random from top 3 moves  |
| Hard   | 8         | No mistakes, simpler heuristic weights |
| Expert | 10+       | No mistakes, full heuristic, best move ordering |

"Mistake rate" means: with that probability, the AI picks randomly among the top N candidates instead of the absolute best move.

### Move Suggestion (Hotseat Mode)
- In Human vs Human mode, a "Suggest" button runs the AI search for the current player's color and highlights the recommended move on the board.

### Move Analysis (Bonus 4)
After each move, compare the played move's evaluation score to the best available move's score. The score difference determines the quality marker:

| Marker | Meaning     | Condition                                      |
|--------|-------------|------------------------------------------------|
| Star   | Best move   | Played the top-ranked move                     |
| `!!`   | Brilliant   | Played best move AND it leads to forced win within search depth |
| `!`    | Good        | Within small margin of best                    |
| `?!`   | Inaccuracy  | Moderate score loss vs best                    |
| `?`    | Mistake     | Significant score loss                         |
| `??`   | Blunder     | Missed forced win or allowed opponent forced win |

**Real-time mode (optional):** Analysis runs in background after each move, marker appears on the stone.
**Post-game review (always available):** Full re-analysis of every move with forward/back navigation, best move highlighted per turn.

---

## 3. GUI (`gomoku-gui`)

### Rendering Split
- **macroquad:** Board grid, stones, theme textures, analysis overlay markers, animations.
- **egui (via `egui-macroquad`):** Main menu, settings panel, theme picker, game info sidebar, puzzle selection, post-game review controls.

### Screens

#### Main Menu
New Game, Puzzle Mode, Settings, Quit.

#### Game Setup
- Rule preset selection (Standard / Freestyle / Custom).
- Board size slider (7–21) for Custom.
- Captures on/off, double-three on/off toggles for Custom.
- Opening rule: Standard / Swap / Swap2.
- Player mode: Human vs AI, Human vs Human (hotseat).
- AI difficulty level (Easy / Medium / Hard / Expert).

#### Game View
- Board with grid and stones (macroquad).
- Sidebar (egui): current turn indicator, capture counts per player, AI thinking timer, move history list (scrollable), move suggestion button (hotseat mode), move quality markers (if real-time analysis enabled).

#### Post-Game Review
- Board replay with forward/back/jump-to-move navigation.
- Move quality markers (star, !!, !, ?!, ?, ??) rendered on each stone.
- Best move highlight per turn (ghost stone showing what AI recommended).
- Toggle analysis overlay on/off.

#### Puzzle View
- Puzzle description and category label.
- Board showing the puzzle position.
- Player places their answer move.
- Immediate feedback: correct or incorrect.
- Hint button (optional reveal).
- Next puzzle / puzzle list navigation.

#### Settings
- Theme selection (visual preview).
- Default AI difficulty.
- Default rule preset.
- Real-time analysis toggle.

### 5+ Visual Themes
| Theme           | Description                                         |
|-----------------|-----------------------------------------------------|
| Classic Wood    | Warm brown board, black/white stones with gradients  |
| Dark Mode       | Dark grey board, muted stone colors                  |
| Minimalist      | Solid flat colors, no textures                       |
| High Contrast   | Strong black/white, thick grid lines (accessibility) |
| Retro Pixel Art | Pixelated board and stones                           |

Each theme is a struct containing color values + optional texture asset paths. Loaded at startup, switchable at runtime.

### Analysis Overlay
- Markers rendered next to or on top of stones.
- Color-coded: green (good), yellow (inaccuracy), red (blunder).
- Toggleable on/off during game and review.

---

## 4. Puzzles (`gomoku-puzzles`)

### Puzzle Format
Each puzzle contains:
- Board position (stone placements).
- Player to move.
- Expected solution: one or more correct moves.
- Metadata: difficulty (1–5), category, optional hint text.

Stored as `.ron` or `.json` files in the `puzzles/` directory, bundled at compile time via `include_bytes!` or loaded from disk.

### Puzzle Categories
- **Alignment:** Find the move that creates an unbreakable 5-in-a-row.
- **Capture:** Find the move that wins by reaching the 10th captured stone.
- **Defense:** Find the only move that prevents the opponent's win.
- **Combination:** Multi-step: capture to break a line, then align.

### Puzzle Flow
1. Player selects a puzzle from a list (filtered by category and difficulty).
2. Board displays the position; player places their answer.
3. Immediate feedback: correct (matches a solution move) or incorrect.
4. On incorrect: option to retry or reveal hint.
5. Track solved/unsolved status per puzzle.

### Puzzle Data
- ~30–50 hand-crafted puzzles across all categories and difficulty levels.
- Stored in repo under `puzzles/`, organized by category subdirectories.
- Adding new puzzles = adding a new file; no code changes needed.

---

## 5. Project Structure & Build

### Workspace Layout
```
gomoku/
├── Cargo.toml              (workspace root)
├── Makefile
├── puzzles/                 (puzzle data files)
│   ├── alignment/
│   ├── capture/
│   ├── defense/
│   └── combination/
├── assets/                  (textures, fonts per theme)
│   ├── classic/
│   ├── dark/
│   ├── minimalist/
│   ├── high-contrast/
│   └── retro/
├── crates/
│   ├── gomoku-core/         (board, rules, game state)
│   ├── gomoku-ai/           (minimax, heuristic, analysis)
│   ├── gomoku-gui/          (macroquad + egui rendering)
│   └── gomoku-puzzles/      (puzzle loader, validation)
└── src/
    └── main.rs              (binary entry point)
```

### Dependency Graph
```
gomoku (bin) → gomoku-gui
gomoku-gui   → gomoku-core, gomoku-ai, gomoku-puzzles
gomoku-ai    → gomoku-core
gomoku-puzzles → gomoku-core
```

### Makefile
```makefile
NAME = Gomoku

all: $(NAME)

$(NAME):
	cargo build --release
	cp target/release/gomoku ./$(NAME)

clean:
	cargo clean

fclean: clean
	rm -f $(NAME)

re: fclean all

.PHONY: all clean fclean re
```

### Key External Crates
- `macroquad` — 2D rendering.
- `egui` + `egui-macroquad` — UI widgets.
- `serde` + `ron` (or `serde_json`) — puzzle serialization.
- `rand` — AI mistake randomization at lower difficulty levels.

---

## 6. Crash Safety

Per the subject requirement: the program must never crash or quit unexpectedly.

- All fallible operations (file I/O for puzzles/assets, serialization) use `Result` with graceful error handling — display an error in the UI, never `unwrap()`/`panic!()`.
- Out-of-memory: puzzle set and assets are bounded and small. AI search depth is capped. No unbounded allocations.
- Invalid user input (click outside board, invalid moves) is silently rejected by the rules engine.

---

## Summary of Bonuses

| # | Bonus              | Description                                                |
|---|--------------------|------------------------------------------------------------|
| 1 | Rules Presets      | Board size 7–21, no-capture mode, Swap/Swap2 openings     |
| 2 | 4 AI Difficulties  | Depth 2/5/8/10+ with intentional mistakes at lower levels |
| 3 | Visual Themes      | 5+ themes: wood, dark, minimal, high-contrast, retro      |
| 4 | Move Analysis      | Chess.com-style quality markers, real-time + post-game    |
| 5 | Puzzle Mode        | ~30–50 pre-built puzzles across 4 categories              |
