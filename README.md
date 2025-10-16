# Final Project: Board Game

## Overview

Build a **local game server + two CLI clients** for playing **Checkers** over HTTP on the same machine/network. The **Flask API** is the game’s source of truth; the **two command-line programs** (using **`requests`**) connect to it so two humans can play each other in real time.

> **Deliverables:** a runnable Flask API, a runnable CLI client, and a short README.  
> **Extra Credit (+20 pts):** implement **Chess**.

---

## Learning Goals

- **Imperative programming:** interactive loops, command handling, and state updates (client + server).
- **Modular programming:** separate concerns across files/modules of your own design.
- **Error handling:** reject illegal moves, handle invalid requests, and handle issues gracefully.
- **OOP concepts:** objects, classes, inheritance, abstract classes, attributes, and properties.
- **APIs basics:** HTTP requests/responses (local only), JSON payloads.
- **Visualization:** clear, creative terminal rendering of the board.

---

## Functional Requirements

### ✅ End-to-End Experience

- Run a local **Flask** server that owns game state and rule enforcement.
- Run **two separate CLI clients** that:
  - Connect to the local server.
  - Let different users **create/join** a shared game and alternate turns.
  - Render the board, prompt for input, and display errors/results cleanly.

### ✅ Checkers Game Rules
- Follow the rules described in: (https://en.wikipedia.org/wiki/Checkers)[https://en.wikipedia.org/wiki/Checkers]

### ✅ CLI Visualization
- Be readable in plain terminals; color and decorative borders are welcome but optional.
- Consider extras like captured-piece counts, last-move highlights, etc.

### ✅ Persistence & Stats
- Persist completed games locally (e.g., JSON or TXT).
- Provide a way to view **aggregate stats** (totals, wins/losses per player, average length, etc.).

---

## Technical Requirements

- **Language/Libraries:** Python with **Flask** and **requests** libraries.
- **Local only:** everything runs on `localhost` (http://127.0.0.1); no cloud services.
- **OOP (required):** demonstrate classes/objects, inheritance, abstract classes, and properties in a meaningful way.
- **Networking:** define clear JSON request/response formats and document them in your README.
- **Input notation:** choose and document your move notation (e.g., `b6-a5` or numeric 1–32); support multi-jumps.

---

## Error Handling

- Reject malformed moves, out-of-turn submissions, illegal multi-jumps, and moves after game end.
- Gracefully handle:
  - Network issues
  - Invalid JSON
  - Corrupted local files
  - Unexpected client input

---

## Git Requirements
- ✅ Use Git from the beginning.  
- ✅ Commit after each major milestone (e.g., API routes, game logic, CLI client, error handling).  
- ✅ Use **meaningful commit messages** that reflect actual changes or additions (avoid "misc" or "fix").

---

## README and Usability (Required)

A `README.md` must be included and should cover:

- What the project is and how it works  
- How to install and run the Flask server  
- How to run each CLI client (can be the same file with args or two scripts)  
- Description of your **API contract** (endpoints, input/output JSON)  
- Description of your **move notation**  
- How to view saved stats  
- Any known limitations or missing features  
- *(Optional)* Screenshot, demo, or sample CLI interaction

⚠️ **Important:** Projects missing clear run instructions or setup steps in the README will lose points.

---

## Evaluation Criteria (100 pts)

| Criterion                                                         | Points |
|-------------------------------------------------------------------|--------|
| **Complete checkers gameplay** (rules, turns, win/draw/resign)    | 20     |
| **Imperative control flow** (clients + server loops)              | 10     |
| **Modular design** (clear separation of concerns you devised)     | 10     |
| **OOP usage** (ABCs, inheritance, properties, encapsulation)      | 25     |
| **API quality** (coherent JSON contracts, docs, idempotency)      | 10     |
| **Error handling & robustness** (I/O, HTTP, validation)           | 10     |
| **Persistence & stats** (save games, show summaries)              | 10     |
| **README Documentation** (save games, show summaries)             | 5      |
| **Total**                                                         | **100** |

**Extra Credit (+20 pts): Chess**
- Add **Chess** as a second game mode using the same overall client/server approach.
- Support legal move generation, check/checkmate/stalemate, castling, en passant, and promotion (document any omissions).
- Provide a chess board rendering in the CLI with distinct piece symbols.

---

## Bonus Ideas (within rubric caps)

- Spectator mode to watch a live game.
- Show Optional move hints.
- Undo move.
- Export finished games statistics (In JSON).

---

## Constraints

- Terminal-only UI (no GUI frameworks).
- No third-party services; run fully offline except for local HTTP.

---

## Deliverables

- ✅ **Flask server:** with documented endpoints and game logic.  
- ✅ **Two CLI clients:** that can connect to and play against each other.  
- ✅ **README.md:** with setup, usage, move format, API docs, and data notes.  
- ✅ **Saved data files** (e.g., `games.json`, `stats.json`) for persistence.

---

## Example CLI Output

```
========================================
           BOARD GAME — CHECKERS
========================================
Player name: jose
Server URL (default http://127.0.0.1:5000): 
Create [C] or Join [J]? c
Game created. You are DARK.

Waiting for opponent to join...

Turn: DARK (jose)
    a   b   c   d   e   f   g   h
 8  .   ○   .   ○   .   ○   .   ○
 7  ○   .   ○   .   ○   .   ○   .
 6  .   ○   .   ○   .   ○   .   ○
 5  .   .   .   .   .   .   .   .
 4  .   .   .   .   .   .   .   .
 3  ●   .   ●   .   ●   .   ●   .
 2  .   ●   .   ●   .   ●   .   ●
 1  ●   .   ●   .   ●   .   ●   .
    a   b   c   d   e   f   g   h

Enter move (e.g., b6-a5 or b6-d4-f2), [R]efresh, or [X] Resign:
> b6-a5
Error: capture available from c3 → e5. You must capture.
> c3-e5-g7
Move accepted. Opponent’s turn.
```
