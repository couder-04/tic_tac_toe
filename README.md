<p align="center"><img src=".github/banner.svg" width="100%" alt="Tic Tac Toe: Two players, one terminal, plain C++" /></p>

# Tic Tac Toe in C++

A two-player Tic Tac Toe game for the terminal, written in a single C++ file. The board is drawn as an 18×18 character grid, so cells look like cells instead of a bare 3×3 matrix.

## Run it

```bash
git clone https://github.com/couder-04/tic_tac_toe.git
cd tic_tac_toe
g++ -std=c++17 tictactoe.cpp -o tictactoe
./tictactoe
```

## How to play

Enter both names, then take turns choosing a numbered cell. Player 1 is X and player 2 is O.

```
 1 | 2 | 3
---+---+---
 4 | 5 | 6
---+---+---
 7 | 8 | 9
```

Three in a row, column or diagonal wins. A full board is a draw. The game refuses a cell that is already taken.

## Possible next steps

- A computer opponent
- One win check shared by X and O
- Loops in place of the `goto` statements that handle input
