# 🧩 Maze Solver using A* Algorithm

## 📌 Overview

This project implements the **A* (A-Star) Search Algorithm** to find the shortest path in a maze/grid from a start point to a goal point while avoiding obstacles.

It is part of my **Artificial Intelligence Internship at Syntecxhub**, focusing on search algorithms and problem-solving techniques.

---

## 🎯 Features

* Grid-based maze representation
* A* search implementation
* Uses **Manhattan Distance heuristic**
* Finds shortest path efficiently
* Handles unreachable cases
* Path visualization using matplotlib

---

## 🧠 Algorithm Used

A* algorithm evaluates nodes using:

* **f(n) = g(n) + h(n)**

  * g(n): Cost from start to current node
  * h(n): Heuristic estimate to goal

---

## 🛠️ Tech Stack

* Python 3
* Matplotlib (for visualization)

---

## 📂 Project Structure

maze_solver.py
README.md

---

## ▶️ How to Run

1. Install dependencies:

```
pip install matplotlib
```

2. Run the program:

```
python maze_solver.py
```

---

## 🧪 Example Input

Start: (0,0)
Goal: (4,4)

Maze:

```
0 0 0 0 1
1 1 0 1 0
0 0 0 0 0
0 1 1 1 0
0 0 0 0 0
```

---

## 📤 Output

* Shortest path coordinates
* Visual graph showing path

---

## 📊 Result

The algorithm successfully finds the shortest path using A* search and visualizes it.

---

## 🚀 Future Improvements

* Add diagonal movement
* Interactive GUI (Tkinter/Streamlit)
* Real-time animation
* Multiple heuristic comparisons

---

## 👨‍💻 Author

Suresh Soni
AI Intern @ Syntecxhub
