# Sudoku Solver

## Overview
This project implements a **Sudoku Solver using Java**.  
It solves a standard **9×9 Sudoku puzzle** using a **backtracking algorithm**, a common technique in recursion and constraint satisfaction problems.

The solver automatically fills empty cells while ensuring all Sudoku rules are satisfied.

## Features
- Solves any valid 9×9 Sudoku puzzle
- Uses **backtracking algorithm**
- Ensures all Sudoku rules are followed:
  - Each row contains numbers 1–9 without repetition
  - Each column contains numbers 1–9 without repetition
  - Each 3×3 subgrid contains numbers 1–9 without repetition
- Displays the solved Sudoku board

## Technologies Used
- Java
- Recursion
- Backtracking Algorithm
- Data Structures

## How It Works
1. The program scans the Sudoku grid for empty cells.
2. It tries numbers from **1 to 9**.
3. For each number it checks:
   - Row validity
   - Column validity
   - Subgrid validity
4. If valid, the number is placed and the algorithm moves forward.
5. If no valid number exists, the algorithm **backtracks** and tries a different number.

## How to Run

1. Compile the program
javac SudokuSolver.java
2. Run the program
java SudokuSolver
3. The program will display the solved Sudoku puzzle.

## Example Input
5 3 0 | 0 7 0 | 0 0 0
6 0 0 | 1 9 5 | 0 0 0
0 9 8 | 0 0 0 | 0 6 0
## Example Output
5 3 4 | 6 7 8 | 9 1 2
6 7 2 | 1 9 5 | 3 4 8
1 9 8 | 3 4 2 | 5 6 7
## Author
Ayush Solanki
