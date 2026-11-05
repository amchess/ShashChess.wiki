# Tests Results: ShashChess 41 vs Stockfish 18

Below is the comprehensive summary of the performance benchmarks comparing ShashChess 41 (Standard & GoldDigger) against Stockfish 18.

![RecapFromBenchmark](https://github.com/amchess/ShashChess/blob/master/tests/Tests2026/RecapFromBenchmark.png?raw=true)

---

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

* [📈 **ShashChess 41 Analysis Dashboard**](https://amchess.github.io/ShashChess/webpages/dashboard_ShashChess42.html)

* [🐟 **Stockfish 19 Baseline Dashboard**](https://amchess.github.io/ShashChess/webpages/dashboard_Stockfish19.html)

* [🐟 **Overview**](https://amchess.github.io/ShashChess/webpages/overview_dashboard.html)

* [Text report](https://github.com/amchess/ShashChess/blob/master/tests/TestsShashChess42/epd/text_report.txt)

---

## 2. Match Play Results (Strategic Strength)
* **Opening Book:** [50 Selected Nuggets](tests/Tests2026/matches2026/Tests2026.pgn) (courtesy of Afro Ambanelli)
* **Games Played:** 300
* **Time Control:** 25 Minutes + 10 Seconds increment (Classical)

* [Match](https://github.com/amchess/ShashChess/blob/master/tests/TestsShashChess42/match/match.txt)

> **Conclusion:** In a direct confrontation at human tournament time controls, ShashChess 41 defeated Stockfish 18, demonstrating that the "Nugget" optimization strategy yields stronger play in balanced and strategic positions.