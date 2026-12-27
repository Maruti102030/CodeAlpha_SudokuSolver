# Sudoku Solver

A C++ console application that solves 9x9 Sudoku puzzles. Built as Task 3 of the CodeAlpha C++ Programming Internship.

## Features
- 2D array grid with row-by-row input
- Recursive backtracking algorithm
- Checks row, column and 3x3 box rules
- Detects invalid and unsolvable puzzles

## How to Run
```bash
g++ -std=c++17 -O2 Sudoku_Solver.cpp -o sudoku
./sudoku
```

## Limitations
Shows one solution even if a puzzle has several. Some very hard or unsolvable puzzles can take a long time.
