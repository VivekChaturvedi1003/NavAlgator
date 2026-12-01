# NavAIgator 🎮

**A C++17 Maze Escape Game with Weighted Dijkstra Enemy AI**

NavAIgator is an interactive 2D maze-escape desktop game developed using **C++17** and **Raylib**. It demonstrates the practical application of data structures and graph algorithms through real-time gameplay.

The player navigates a dynamically generated maze while an enemy uses graph-search algorithms to find a route. The Phase-III implementation extends basic BFS pathfinding with **weighted Dijkstra**, allowing enemy movement to account for different terrain costs.

## Features

- **Weighted Dijkstra Enemy AI:** Calculates minimum-cost paths while accounting for Mud terrain penalties.
- **Custom STL-Free Data Structures:** Implements `ManualMinHeap`, `ManualStack`, and `ManualQueue` without relying on STL containers.
- **Dynamic Maze Generation:** Generates obstacles and validates that a route to the exit remains available using flood-fill traversal.
- **Terrain Costs:** Mud tiles introduce additional movement costs that influence enemy pathfinding.
- **Player Mechanics:** Includes movement history and stack-based undo functionality.
- **Power-ups:** Speed Boost and Immunity with HUD timers.
- **Shifting Bomb Hazards:** Adds teleporting hazards to gameplay.
- **Persistent Leaderboard:** Uses embedded SQLite to store high scores, with prepared statements and bound parameters for score insertion.
- **Victory Interface:** Includes a debounced, 12-character player-name entry overlay.

## Algorithms and Data Structures

| Concept | Application |
|---|---|
| BFS | Unweighted graph traversal |
| Weighted Dijkstra | Minimum-cost enemy pathfinding |
| ManualMinHeap | Priority queue for Dijkstra |
| ManualStack | Player movement history and undo |
| ManualQueue | Custom queue implementation |
| Flood Fill | Maze exit reachability validation |
| Insertion Sort | In-memory leaderboard fallback |

**Dijkstra complexity:** \(O((V+E)\log V)\), using the custom min-heap priority queue.

## Technology Stack

- **Language:** C++17
- **Graphics:** Raylib
- **Compiler:** GCC 14.2.0
- **Database:** Embedded SQLite
- **Algorithms:** BFS, Weighted Dijkstra, Flood Fill
- **Data Structures:** Custom STL-free Queue, Stack, and Min-Heap

## Repository Structure

```text
NavAlgator/
│
├── include/          # Project headers
├── libs/
│   └── sqlite/       # Embedded SQLite library
├── src/              # Game implementation
├── build.bat         # Windows build script
├── LICENSE
└── README.md
```

## Build and Run

The repository includes a Windows build script:

```bat
build.bat
```

Make sure the required compiler and Raylib development environment are configured before running the script.

## Repository

[GitHub – NavAlgator](https://github.com/VivekChaturvedi1003/NavAlgator)

**Developed as a Project-Based Learning project**  
Department of Computer Science & Engineering  
Graphic Era (Deemed to be University)  
Academic Session 2026–27

---

*NavAIgator demonstrates how custom data structures, graph algorithms, game mechanics, and database persistence can be integrated into a playable desktop application.*
