# ❌⭕ Tic-Tac-Toe (.NET Console Edition)

![.NET](https://img.shields.io/badge/.NET-8.0-512BD4) ![License](https://img.shields.io/badge/License-MIT-green)

A lightweight, text-based implementation of the classic Tic-Tac-Toe game. This project was created to demonstrate C# syntax, array manipulation, and basic game state logic.



## 🎮 How to Play

1. The game is played on a 3x3 grid.
2. **Player 1** is `X` and **Player 2** is `O`.
3. Players take turns choosing a cell (numbered 1-9).
4. The first player to align 3 symbols horizontally, vertically, or diagonally wins!
5. If the grid fills up with no winner, it's a Draw.

## ✨ Features

* **Clean Console Interface:** Easy-to-read grid rendering.
* **Input Validation:** Prevents players from choosing occupied cells or invalid numbers.
* **Win Detection:** Automatically detects all 8 winning conditions.
* **Replayability:** Option to restart the game immediately after finishing.

## 🚀 Getting Started

### Prerequisites
* [.NET SDK](https://dotnet.microsoft.com/download) installed.

### Installation & Run

1.  **Clone the repo:**
    ```bash
    git clone [https://github.com/your-username/tic-tac-toe-simple.git](https://github.com/your-username/tic-tac-toe-simple.git)
    ```
2.  **Navigate to the folder:**
    ```bash
    cd tic-tac-toe-simple
    ```
3.  **Run the game:**
    ```bash
    dotnet run
    ```

## 📝 Code Highlights

This project focuses on the fundamentals of C# programming:
* **2D Arrays:** managing the board state.
* **Control Flow:** `do-while` loops for the game cycle.
* **Methods:** Modular code for `DrawBoard()`, `CheckWin()`, and `Reset()`.

## 🤝 Contributing

Feel free to fork this project! Ideas for improvement:
* Add a basic Computer Opponent (Random moves).
* Add colors to the console output (Green for X, Red for O).

## 📄 License

This project is licensed under the MIT License.
