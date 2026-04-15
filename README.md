# 🧩 Sudoku Solver using CSP (Simple Version)

## 📌 Overview

This project implements a **Sudoku Solver** using concepts from **Constraint Satisfaction Problems (CSP)**.
The solver uses a **backtracking algorithm with basic constraint checking** to solve Sudoku puzzles of different difficulty levels.

---

## 🎯 Objective

* Model Sudoku as a CSP problem
* Apply backtracking to find a valid solution
* Demonstrate constraint-based problem solving in AI

---

## 🧠 CSP Formulation

### **Variables**

* Each cell in the 9×9 grid (Total = 81 variables)

### **Domains**

* Values from **1 to 9**
* Pre-filled cells have fixed values

### **Constraints**

* No duplicate values in:

  * Row
  * Column
  * 3×3 subgrid

---

## ⚙️ Approach

### ✅ Backtracking

* Select an empty cell
* Try values from 1–9
* Check constraints
* Recursively solve
* Backtrack if needed

### ✅ Forward Checking (Basic)

* Ensures assigned value does not violate constraints immediately

---

## 📂 Project Structure

```
sudoku-solver/
│── sudoku_solver.ipynb   # Main notebook
│── README.md             # Project documentation
```

---

## ▶️ How to Run

1. Open the `.ipynb` file in Jupyter Notebook
2. Run all cells
3. The solver will:

   * Display original board
   * Display solved board

---

## 🧪 Test Cases

The following difficulty levels are included:

* Easy
* Medium
* Hard
* Very Hard

---

## 📥 Input Format

* 9 lines of digits
* Each line has 9 numbers
* `0` represents empty cells

Example:

```
004030050
609400000
005100489
...
```

---

## 📤 Output

* Prints:

  * Original Sudoku board
  * Solved Sudoku board

---

## ⚠️ Limitations

* Does not use advanced CSP techniques (AC-3)
* No heuristics (MRV, LCV)
* May take longer for very hard puzzles

---

## 🚀 Future Improvements

* Add AC-3 algorithm
* Use heuristics (MRV, LCV)
* Improve performance

---

## 👨‍💻 Author

* Name: *Um e Habiba*
* Course: AI 2002 – Artificial Intelligence

---

## 📌 Notes

This project is implemented in a **simple and understandable way** to demonstrate CSP concepts and support learning.

---
