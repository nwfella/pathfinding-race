# 🏁 Pathfinding Algorithm Race

**A* · Dijkstra · BFS · Greedy Best-First** — four pathfinding algorithms race on the same maze, side by side.

[![Live Demo](https://img.shields.io/badge/demo-live-00bcd4?style=for-the-badge)](https://nwfella.github.io/pathfinding-race/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## ✨ What It Shows

Watch four algorithms simultaneously explore the same randomly-generated maze. The frontiers expand in real-time with distinct colors, so you can literally see *why* each algorithm behaves differently:

| Algorithm | Color | Strategy |
|-----------|-------|----------|
| **A\*** | Cyan 🔵 | Heuristic + cost — frontier lunges toward the goal |
| **Dijkstra** | Purple 🟣 | Cost only — explores evenly in all directions |
| **BFS** | Yellow 🟡 | Layer-by-layer — spreads like a wave |
| **Greedy BFS** | Pink 🩷 | Heuristic only — dashes straight at the target |

### 🧠 What You'll Learn

- **Why A\* is smarter** — its frontier reaches the goal faster than Dijkstra's uniform expansion
- **Dijkstra vs BFS** — same result, different search patterns (explored nodes, speed)
- **Greedy's blind spots** — fast but makes wrong turns when it hits dead ends
- **Nodes explored ≠ path quality** — Greedy explores fewer cells but finds a worse route

---

## 🎮 Controls

| Control | Action |
|---------|--------|
| 🔄 **New Maze** | Generate a fresh solvable maze |
| ⏸ / ▶ **Pause / Play** | Freeze mid-run to study frontiers |
| ↺ **Reset** | Restart algorithms on the same maze |
| ⚡ **Speed slider** | Slow → Med → Fast → Very Fast → Instant |

---

## 📊 Stats Panel

After all algorithms finish, a comparison table shows:

- **Nodes explored** — how much of the map each algorithm searched
- **Path length** — optimality of the found path
- **Time** — wall-clock runtime
- **Visual bars** — relative performance at a glance
- 👑 **Crown** — overall winner (shortest path, then fewest nodes)

---

## 🧩 Maze Generation

Mazes are generated with **Randomized DFS (recursive backtracker)**, guaranteeing every maze has at least one solution. Additional ~12% of walls are removed to create multiple paths, making the algorithm comparison more interesting.

- **Grid size:** 28 × 28
- **Start:** top-left corner (green)
- **Goal:** bottom-right corner (red)
- **Walls:** dark gray blocks

---

## 🛠 Tech

- **Vanilla JavaScript** — zero dependencies, no frameworks, no CDN
- **Canvas API** — pixel-perfect grid rendering
- **GitHub Pages** — instant deployment

Open `index.html` in any browser — that's it.

---

## 📄 License

MIT — see [LICENSE](LICENSE).

---

*Built to settle the "which algorithm is best" debate once and for all.*
