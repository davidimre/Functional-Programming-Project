# 🚢 Battleship Game (Functional Programming)

### 🚀 Overview
A terminal-based implementation of the classic strategy game **Battleship**, written entirely in **Haskell**. This project demonstrates the power of functional programming by managing complex game states, user interactions, and grid logic using pure functions and immutable data structures.

The game pits a human player against the computer, requiring strategic guessing to sink the opponent's fleet before they sink yours.

### 🎮 Gameplay Features
* **Player vs. Computer:** Challenge an AI opponent that automatically generates its board layout.
* **Dynamic Grid Visualization:**
    * The board is rendered in the console after every turn.
    * Markers indicate **Hits (X)**, **Misses (O)**, and **Ships**.
* **Coordinate System:** Accepts standard algebraic notation (e.g., "A5", "C3") for targeting.
* **Input Validation:** The game loop safely handles invalid inputs (out of bounds or already hit cells) without crashing.
* **Win/Loss Detection:** Automatically detects when all ships are sunk and announces the winner.

### 🛠️ Technical Concepts
* **Language:** Haskell (GHC)
* **Functional Paradigms:**
    * **Recursion:** Primary mechanism for the game loop and list traversal (no `for`/`while` loops).
    * **IO Monad:** strictly separates pure logic (grid updates) from impure actions (user input/randomness).
    * **Pattern Matching:** Used extensively for processing game states and input parsing.
    * **Custom Data Types:** Defines structured types for the `Board`, `Ships`, and `Coordinates`.

### ⚙️ How to Run
1.  **Compile:**
    ```bash
    ghc --make Main.hs -o battleship
    ```
2.  **Play:**
    ```bash
    ./battleship
    ```