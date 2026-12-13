# Tests Results: ShashChess 43 vs Stockfish 19

ShashChess 43 was tested on hard-position suites and in matches against Stockfish 19 and ShashChess 42.3. Most tests ran on our test server: two Intel Xeon 6972P processors, 192 cores in all, made available by **Intel Italia**. Some of the suites ran on Peter Martan's machine. Every position, game and result can be downloaded: see [Downloads](#5-downloads).

Where a cell has two numbers, they are two identical runs of the same engine; differences between them are chance.

## 1. Hard Positions Aptitude Test (Complexity Benchmark)
* **Test Suite:** [325 Hard Positions](https://github.com/amchess/ShashChess/blob/master/tests/Tests2026/325.epd) (courtesy of Peter Martan)
* **Time Control:** 1 minute per position, with [chess-analysis-tool](https://github.com/amchess/chess-analysis-tool) and 256 MB of hash per thread
* **Goal:** Measure the engine's ability to find "hard" moves without aggressive pruning in complex scenarios (tactical & positional).

| Engine | 1 thread | 4 threads |
| :--- | :---: | :---: |
| **ShashChess 43** | **197 and 199** (60.6%, 61.2%) | **222 and 222** (68.3%) |
| ShashChess 42.3 | 211 (64.9%) | 212 (65.2%) |
| Stockfish 19 | 179 (55.1%) | 198 (60.9%) |

* **Against Stockfish 19:**
  * with 4 threads, ShashChess 43 solved 24 positions more in each run (p = 0.001);
  * with one thread, 18 and 20 more (p = 0.03 and 0.02).
* **Against 42.3:**
  * with 4 threads, ShashChess 43 solved 10 positions more in each run (p = 0.14 and 0.11);
  * with one thread, 14 and 12 fewer (p = 0.05 and 0.09).
* **Why 4 threads matter.** In 43, when a pawn is on its 6th or 7th rank, every helper thread receives the static analysis of the root. Going from 1 to 4 threads, ShashChess 43 gained 25 positions, Stockfish 19 19 and 42.3 one. The first version of 43, which used the threads as 42.3 does, solved 207 positions in both runs. Almost all of the difference (27 of 30 positions over the two runs) comes from the 167 positions with a pawn on its 6th or 7th rank.
* **Noise.** Two identical runs with 4 threads differ in 36–37 positions, so differences of up to about ±10 positions between two single runs are within chance.

### 📊 Detailed Analytical Dashboards
For a granular analysis of each engine's performance on this suite (4 threads), view the interactive reports:

* [📈 **ShashChess 43 Analysis Dashboard**](https://amchess.github.io/ShashChess/webpages/43/dashboard_ShashChess43.html)

* [🐟 **Stockfish 19 Baseline Dashboard**](https://amchess.github.io/ShashChess/webpages/43/dashboard_Stockfish19.html)

* [🐟 **Overview**](https://amchess.github.io/ShashChess/webpages/43/overview_dashboard.html)

* Text reports: [4 threads](https://github.com/amchess/ShashChess/blob/master/tests/TestsShashChess43/epd/325_4threads_60s/text_report.txt) · [1 thread](https://github.com/amchess/ShashChess/blob/master/tests/TestsShashChess43/epd/325_1thread_60s/text_report.txt)

---

## 2. Other Test Suites
All these suites were compiled by Peter Martan.

| Suite | Time per position | Threads | Run by | ShashChess 43 | ShashChess 42.3 | Stockfish 19 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| [4096 positions](https://github.com/amchess/ShashChess/blob/master/tests/TestsShashChess43/positions/4096.csv) | 1 s | 1 | Peter Martan | **2858** | 2800 | 2851 |
| [506 positions](https://github.com/amchess/ShashChess/blob/master/tests/TestsShashChess43/positions/506.csv) | 5 s | 1 | Peter Martan | **389** (7869 MEA points) | 377 (7174) | 382 (7378) |
| [2048 positions](https://github.com/amchess/ShashChess/blob/master/tests/TestsShashChess43/positions/2048.epd) | 60 s | 1 | our server | **1930 and 1926** | 1918 | 1910 |
| 325 positions, MultiPV 3 | 90 s | 1 | Peter Martan | 258 | **267** | |
| 325 positions, MultiPV 3 | 90 s | 4 | Peter Martan | **263** | | |

* **Against 42.3:**
  * on the 4096, +58 (p = 0.05);
  * on the 506, +12 (p = 0.08); the MEA points differ more clearly (permutation test, p = 0.01);
  * on the 2048, +12 and +8 (not significant);
  * on the 325 at 90 s with one thread, −9 (p = 0.15), as on our server.
* **Against Stockfish 19:**
  * on the 4096, +7 (p = 0.84);
  * on the 506, +7 (p = 0.38); MEA points, p = 0.07;
  * on the 2048, +20 and +16 (p = 0.07 and 0.16).
* **Peter's 4-thread run.** ShashChess 43 solved 263 positions; the first version of 43, with the threads of 42.3, solved 248 (p = 0.02).
* **Missing cells.** Stockfish 19 is not in the 325 rows: in Peter's 1-thread run it is not marked MultiPV 3 like the other engines, and it was not in his 4-thread run.

The 506 positions also give MEA points, which reward good second-best moves. ShashChess 43 scored 7869, the highest of all the ShashChess versions in Peter's table.

---

## 3. Match Play Results (Strategic Strength)
* **Openings:** [130 Nuggets](https://github.com/amchess/ShashChess/blob/master/tests/TestsShashChess43/positions/nuggets130.epd), selected on the same Intel Italia server for a research paper submitted to the ICGA Journal. These are unbalanced positions where the favoured side's Pwin (W + D/2 in Stockfish's WDL model) is between 0.69 and 0.82. Each one is played four times with both colours.
* **Games Played:** 1040
* **Time Control:** 25 minutes + 10 seconds increment, 4 threads and 2 GB of hash per engine, Syzygy tablebases, cutechess-cli

| Match | Wins | Draws | Losses | Score | Elo (95% interval) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **ShashChess 43 vs Stockfish 19** | **260** | **530** | **250** | **50.5%** | **+3.3 [−4.7; +11.4]** |

* **In every game the side that started better either won or drew.** So the match measures how often each engine converts its advantage: ShashChess 43 converted 260 times, Stockfish 19 250 times.
* **The result is level within the margin of error of 1040 games** (p = 0.42).

* [Games (PGN)](https://github.com/amchess/ShashChess/blob/master/tests/TestsShashChess43/match/ShashChess43-dev-S_vs_Stockfish19.pgn): in the file, ShashChess 43 is called `ShashChess43-dev-S`, the name of its last test build.

### The development matches
ShashChess 43 was chosen among a few candidates, all played with the same settings and Nuggets:
* `dev-I` is the first version of 43, with the helper threads used as in 42.3;
* `dev-N` gives the static analysis of the root to every helper thread;
* `dev-R` is `dev-N` without the sacrifice flag in null move;
* ShashChess 43 is `dev-R` with the static analysis given to every helper only when a pawn is close to promotion.

| Match | Wins | Draws | Losses | Elo (95% interval) |
| :--- | :---: | :---: | :---: | :---: |
| **ShashChess 43 vs Stockfish 19** | **260** | **530** | **250** | **+3.3 [−4.7; +11.4]** |
| dev-R vs Stockfish 19 | 231 | 560 | 249 | −6.0 [−14.1; +2.1] |
| dev-N vs Stockfish 19 | 236 | 554 | 250 | −4.7 [−12.4; +3.0] |
| dev-I vs Stockfish 19 | 244 | 551 | 245 | −0.3 [−8.0; +7.3] |
| dev-N vs ShashChess 42.3 | 247 | 552 | 241 | +2.0 [−5.9; +9.9] |
| dev-I vs ShashChess 42.3 | 249 | 558 | 233 | +5.3 [−2.6; +13.3] |

* **Comparing the versions on the same Nuggets,** ShashChess 43 scored +9.4 Elo against `dev-R` (p = 0.11), +8.0 against `dev-N` (p = 0.18) and +3.7 against `dev-I` (p = 0.50).
* **None of these differences is significant: 1040 games cannot measure a few Elo.** The choice of 43 rests on all the tests together.

* [All the matches, the cutechess logs and the result of every Nugget](https://github.com/amchess/ShashChess/blob/master/tests/TestsShashChess43/README.md#our-server-matches-match)

---

## 4. Conclusion
> **On hard positions**, at non-ultra-rapid time controls, ShashChess 43 finds the solution of more positions than Stockfish 19: level at 1 second per position, slightly ahead at 5 seconds, clearly ahead at 1 minute (24 positions more on the 325 with 4 threads, p = 0.001). Against 42.3 it solves more positions on the 4096, 506 and 2048 suites and on the 325 with 4 threads, and fewer on the 325 with one thread.
>
> **In games** at 25'+10", ShashChess 43 won more games than it lost against Stockfish 19, 260 to 250: +3.3 Elo, level with Stockfish 19 within the margin of error.

---

## 5. Downloads
Everything is in [tests/TestsShashChess43](https://github.com/amchess/ShashChess/tree/master/tests/TestsShashChess43), described in its [README](https://github.com/amchess/ShashChess/blob/master/tests/TestsShashChess43/README.md):
* the 130 Nuggets, and the 2048, 4096 and 506 position suites (the 325 is [already in the repository](https://github.com/amchess/ShashChess/blob/master/tests/Tests2026/325.epd));
* the 1040 games of each match, with the cutechess logs and the result of every Nugget;
* the per-position results of the suites on our server, as text, CSV and dashboards;
* Peter Martan's runs: the files of his test-suite rater and its tables.

**Statistics:**
* **Suites:** exact two-sided binomial test on the positions solved by only one of the two engines. For MEA points, a permutation test.
* **Matches:** pentanomial model on the pairs of games with the same Nugget. Versions are compared on the same Nuggets with a t-test on the 130 per-Nugget differences.

---

## Thanks
* **Peter Martan** for the test suites and his runs, published with his permission.
* **Intel Italia** for the server on which our tests, and the selection of the Nuggets, ran.

---

## Earlier results: ShashChess 42 vs Stockfish 19
* 325 Hard Positions, 1 minute per position, one thread: ShashChess 42 199, Stockfish 19 179. See the [text report](https://github.com/amchess/ShashChess/blob/master/tests/TestsShashChess42/epd/text_report.txt) and the dashboards of [ShashChess 42](https://amchess.github.io/ShashChess/webpages/dashboard_ShashChess42.html), [Stockfish 19](https://amchess.github.io/ShashChess/webpages/dashboard_Stockfish19.html) and the [overview](https://amchess.github.io/ShashChess/webpages/overview_dashboard.html).
* Match on 50 Nuggets (courtesy of Afro Ambanelli), 300 games at 25'+10": [results](https://github.com/amchess/ShashChess/blob/master/tests/TestsShashChess42/match/match.txt).
