# Water Jug Problem Using BFS

## 📌 Project Overview

The Water Jug Problem is a classic Artificial Intelligence problem that demonstrates how state space search algorithms can solve problems through a sequence of actions.

This project implements the Water Jug Problem using **Breadth-First Search (BFS)** in Python to measure an exact quantity of water using two containers of fixed capacities.

## 🎯 Problem Statement

Given two water jugs:
- Jug A capacity: 4 liters
- Jug B capacity: 3 liters
- Target quantity: 2 liters

The objective is to obtain exactly 2 liters of water using the following operations:

- Fill either jug completely.
- Empty either jug completely.
- Pour water from one jug into the other until the source is empty or the destination is full.

## 🧠 Algorithm Used

**Breadth-First Search (BFS)**

BFS explores possible states level by level using a queue. It finds the shortest sequence of operations required to reach the goal state.

### State Representation

Each state is represented as:

`(A, B)`

Where:
- A represents the amount of water in Jug A.
- B represents the amount of water in Jug B.

**Initial State:** `(0, 0)`

**Goal State:** Any state where A or B contains exactly 2 liters.

## ⚙️ Technologies Used

- Python 3
- Collections module (`deque`)
- Breadth-First Search
- Set data structure

## 🚀 How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/YOUR-USERNAME/Water-Jug-Problem-Using-BFS.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Water-Jug-Problem-Using-BFS
   ```

3. Run the Python program:

   ```bash
   python water_jug.py
   ```

## 📊 Solution Path

The BFS algorithm finds the following sequence:

| Step | Jug A | Jug B | Operation |
|---|---:|---:|---|
| 0 | 0 L | 0 L | Initial State |
| 1 | 4 L | 0 L | Fill Jug A |
| 2 | 1 L | 3 L | Pour A into B |
| 3 | 1 L | 0 L | Empty Jug B |
| 4 | 0 L | 1 L | Pour A into B |
| 5 | 4 L | 1 L | Fill Jug A |
| 6 | 2 L | 3 L | Pour A into B |

**Result:** Exactly 2 liters are obtained in Jug A in 6 operations.

## ⏱️ Complexity Analysis

Let M and N represent the capacities of the two jugs.

- **Time Complexity:** O(M × N)
- **Space Complexity:** O(M × N)

Each possible state is explored at most once.

## 📁 Project Structure

```text
Water-Jug-Problem-Using-BFS/
│
├── water_jug.py
└── README.md
```

## 📚 Learning Outcomes

- Understanding state space representation.
- Implementing Breadth-First Search.
- Working with queues and visited sets.
- Generating valid state transitions.
- Finding the shortest path to a goal state.

## 👨‍💻 Author

Created as a hands-on Artificial Intelligence project to demonstrate state space search using Python.

## 📄 License

This project is available for educational and learning purposes.
