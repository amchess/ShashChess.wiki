# Tests Results: ShashChess 42 vs Stockfish 19

## 1. Hard Positions Aptitude Test (Complexity Benchmark)
* **Test Suite:** [325 Hard Positions](tests/Tests2026/325.epd) (courtesy of Peter Martan)
* **Time Control:** 1 Minute per position
* **Goal:** Measure the engine's ability to find "hard" moves without aggressive pruning in complex scenarios (tactical & positional).

| Engine | Solved Positions | Success Rate |
| :--- | :---: | :---: |
| **ShashChess 42** | **199** | **61.2%** |
| Stockfish 19 | 179 | 55.1% |


### 📊 Detailed Analytical Dashboards
For a granular analysis of each engine's performance on this suite, view the interactive reports:

* [📈 **ShashChess 43 Analysis Dashboard**](https://amchess.github.io/ShashChess/webpages/43/dashboard_ShashChess43.html)

* [🐟 **Stockfish 19 Baseline Dashboard**](https://amchess.github.io/ShashChess/webpages/43/dashboard_Stockfish19.html)

* [🐟 **Overview**](https://amchess.github.io/ShashChess/webpages/43/overview_dashboard.html)

* [Text report](https://github.com/amchess/ShashChess/blob/master/tests/TestsShashChess43/epd/325_1thread_60s/text_report.txt)

---

## 2. Match Play Results (Strategic Strength)
* **Opening Book:** [50 Selected Nuggets](tests/Tests2026/matches2026/Tests2026.pgn) (courtesy of Afro Ambanelli)
* **Games Played:** 300
* **Time Control:** 25 Minutes + 10 Seconds increment (Classical)

* [Match](https://github.com/amchess/ShashChess/blob/master/tests/TestsShashChess42/match/match.txt)

> **Conclusion:** In a direct confrontation at human tournament time controls, ShashChess 41 defeated Stockfish 18, demonstrating that the "Nugget" optimization strategy yields stronger play in balanced and strategic positions.