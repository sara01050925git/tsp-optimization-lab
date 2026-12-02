
# TSP Optimization Lab

## 1. Project Overview

### Project Goal
Develop a Python-based project to explore, implement, and compare different algorithms for solving the Traveling Salesperson Problem (TSP).

The main focus is on understanding algorithmic approaches, evaluating solution quality, and analyzing execution time and computational complexity.

### Main Objectives
- Model the TSP mathematically.
- Implement multiple algorithms to solve the problem.
- Compare exact and approximate solutions.
- Analyze algorithmic complexity and performance.
- Provide an interactive way to enter cities and inspect the resulting routes.

---

## 2. Confirmed Decisions
- **Problem:** Traveling Salesperson Problem (TSP).
- **Main focus:** Mathematical complexity, algorithm design, and optimization.
- **Initial problem type:** Euclidean and symmetric TSP.
- **Project format:** Multi-file Python application.
- **Development environment:** VS Code.
- **Testing framework:** pytest.
- **Primary goal:** Implement and compare different algorithms for solving TSP.
- **Initial city representation:** Each city is a point with two Cartesian coordinates, `(x, y)`.
- **Distance calculation:** Euclidean distance.
- **City input:** Users can enter coordinates manually or generate random sets of cities.
- **Route representation:** An ordered sequence of cities forming a closed loop, returning to the starting city.
- **Interface:** Text-based interface for Version 1. No graphical output.
- **First algorithm:** Nearest Neighbor.
- **Comparison algorithm:** Brute Force, to be implemented later.

---

## 3. Proposed Ideas

The following algorithms are potential candidates:
- Nearest Neighbor (first implementation).
- Brute Force (later implementation for comparison).
- 2-opt.
- Held-Karp.
- Simulated Annealing.

The remaining algorithms have not been finalized.

---

## 4. Initial Requirements

1. The program should allow the user to input cities.
2. The program should run an algorithm to find a route that visits all cities and returns to the starting city.
3. The program should display:
   - The resulting route.
   - The total distance of the route.
   - The execution time of the algorithm.

---

## 5. Open Questions

- How will the program's performance be measured in detail?
- How will the quality of approximate solutions be evaluated?
- Which additional algorithms will be included in the final version?
- Should graphical visualization be considered in a future version?

---

## 6. Progress Log

### Initial Stage
- Selected TSP as the final project problem.
- Defined the initial project direction.
- Started planning the technical architecture.
- Confirmed the initial use of 2D Cartesian coordinates and Euclidean distance.
- Decided to support both manual city input and random city generation.
- Clarified that a route is a closed loop returning to its starting city.
- Decided to use a text-based interface for Version 1.
- Selected Nearest Neighbor as the first algorithm.
- Selected Brute Force as a later comparison algorithm.
