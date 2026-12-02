# AI Sudoku Solver using Constraint Satisfaction Problems (CSP)

**Course:** CS 445 - Artificial Intelligence  
**Professor:** Dr. Trung Nguyen  
**Students:** Godwin Wangwa, Benjamin Nguyen  
**Institution:** Winona State University  

---

## Project Overview
This project implements an intelligent AI agent capable of solving 9x9 Sudoku puzzles using **Search-Based Techniques** and **Constraint Satisfaction Problem (CSP)** formulations. Rather than relying on blind guessing or brute-force methods, the agent uses logical deduction, constraint propagation, and heuristic-guided search to solve puzzles efficiently—often in a matter of milliseconds.

This repository serves as the foundational search-based agent for our broader CS 445 class project, which aims to compare various AI approaches (including future Reinforcement Learning models) for constraint satisfaction problems.

---

## How It Works: The CSP Approach
Sudoku is modeled as a CSP using the "3 Pillars" framework:
1. **Variables:** The 81 empty cells on the board.
2. **Domains:** The possible digits (1-9) that can occupy each cell.
3. **Constraints:** The rules of Sudoku (no repeating numbers in any row, column, or 3x3 subgrid).

### 1. Constraint Propagation (The Inference Engine)
Before the agent even attempts to "guess," it uses logic to shrink the search space. It applies two main strategies:
* **Elimination:** If a cell is solved (e.g., A1 = 5), the agent immediately eliminates '5' from the domains of all 20 of its peers (cells sharing the same row, column, or box).
* **Only Choice:** If a unit (like a row) has only one possible cell left where a specific number can legally go, the agent assigns it there, even if that cell currently holds multiple possibilities.
* **AC-3 Algorithm:** The solver enforces arc consistency across the board to ensure no contradictions exist before initiating a search.

### 2. Search & Heuristics
When logical deduction alone is insufficient, the agent falls back to **Depth-First Search (DFS)**. To prevent the search tree from exploding, it uses the **Minimum Remaining Values (MRV) heuristic**:
* The agent deliberately chooses to guess the value of the cell with the *fewest* remaining possibilities.
* This minimizes the branching factor, drastically reducing unnecessary exploration and backtracking.

---

## Key Features
* **Real-Time Visualization:** Watch the AI think! The agent can display the board state in real-time, showing exactly when it makes a logical deduction, when it guesses, and when it hits a dead end and backtracks.
* **Batch Processing & Statistics:** Automatically loads multiple puzzles from a text file, solves them, and tracks performance metrics (Time, Steps, Backtracks).
* **Unsolvable Puzzle Detection:** The agent can correctly identify and reject invalid Sudoku grids that have no mathematical solution.
* **Peer Mapping:** Includes a visualizer to demonstrate how the agent calculates the 20 peers for any given cell.

---

## How to Run

### Prerequisites
* Python 3.x
* Jupyter Notebook or JupyterLab

### Execution Steps
1. Clone or download this repository.
2. Ensure both `Sudoku_CSP_Solver.ipynb` and `Sudoku_test.txt` are in the same directory.
3. Open the Jupyter Notebook:
   ```bash
   jupyter notebook Sudoku_CSP_Solver.ipynb
