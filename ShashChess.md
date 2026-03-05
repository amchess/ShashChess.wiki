# ShashChess: The Physics-Based Evolution

**ShashChess** is an advanced chess engine derived from Stockfish, designed not as a simple clone, but as a computational implementation of the universal chess theory developed by physicist and master **Alexander Shashin**.

Unlike traditional engines that rely almost exclusively on brute-force calculation, ShashChess aims to "understand" the intrinsic nature of the position—dynamic, static, or critical—adapting its search algorithm in real-time. This hybrid approach combines neural power (NNUE) with human heuristics inspired by physics.

---

## 1. The Philosophy: The Physics of Chess

The beating heart of ShashChess is the theoretical framework described in the book *"Best Play"*, which applies laws of physics and thermodynamics to the chessboard. The engine treats the game as a dynamic system oscillating between states of **equilibrium** and **chaos** (entropy).

The engine identifies three fundamental algorithms, personified by three archetypal World Champions:

* **Tal (Attack / Expansion):** Applied when the system has high energy ($\Delta K > 0$). The engine seeks chaos, speculative sacrifices, and forcing lines. It is governed by the principle of maximizing the opponent's entropy to force a win.
* **Capablanca (Strategy / Equilibrium):** Applied in balanced positions ($\Delta K = 0$). The engine seeks positional optimization, safety, and the accumulation of small advantages, following the principle of least action.
* **Petrosian (Defense / Contraction):** Applied in disadvantaged or critical positions ($\Delta K < 0$). The engine aims for solidity, building "fortresses," and minimizing risk by increasing defensive density.

![Shashin Zones](https://github.com/amchess/ShashChess/blob/master/doc/general/ShashinZones.png?raw=true)

---

## 2. Key Features and Innovations

### Shashin Zones and the WDL Model
ShashChess uses a sophisticated probabilistic **WDL (Win/Draw/Loss)** model to map every position into a specific "Shashin Zone" (e.g., *High Tal*, *Chaos*, *Capablanca*). This allows the engine to:
* **Modulate Aggression:** Dynamically alter search extensions and pruning based on the zone.
* **Dynamic Adaptation:** Use different evaluation parameters depending on whether the position requires a violent attack or positional defense.

### "GoldDigger" Mode (The Tactical Hunter) ⛏️
This specialized mode sacrifices a small amount of match-play strength (Elo) to maximize **tactical discovery**. By disabling conservative pruning filters in positions considered "Hot" (*NodeHot*), GoldDigger is capable of finding brilliant sacrifices and deep combinations that standard engines prematurely discard as "too risky."

### Hybrid Search and Learning
ShashChess integrates experimental concepts to overcome the limits of the classic Alpha-Beta algorithm:
* **Hybrid MCTS:** Selective use of *Monte Carlo Tree Search* for closed strategic positions (Petrosian style), where probabilistic understanding outperforms pure calculation.
* **BrainLearn:** A persistent reinforcement learning system that allows the engine to "remember" analyzed positions and improve over time.
* **LiveBook:** API integration with external databases (Lichess, ChessDB) to access always-up-to-date and collaborative opening and endgame theory.

---

## 3. International Validation and Testing Methodology

ShashChess adopts a unique testing philosophy, rejecting blind optimization for "Bullet" play (ultra-fast games) which creates hyper-specialized but strategically fragile engines. Instead, it uses the concept of **"Nuggets"**: scientifically selected, unbalanced positions designed to test the engine's deep understanding at long time controls.

### WCCC/ECAI Recognition
The scientific value of the project has been officially validated by its acceptance into the **World Computer Chess Championship (WCCC)** in Santiago and by recognition at the **ECAI/ICAICS** conference. Code reviews in these venues have confirmed ShashChess as a legitimate and original derivative engine.

![WCCC / ECAI Validation](https://github.com/amchess/ShashChess/blob/master/doc/41/ecai.jpg?raw=true)

### Performance
Independent benchmarks demonstrate that the ShashChess approach, particularly the GoldDigger mode, excels in complex problem solving, solving significantly more tactical positions compared to the standard Stockfish base.

---

## 4. Technical Specifications

* **Base:** Stockfish 18 (constantly updated to the latest optimizations).
* **Architecture:** Native support for advanced instruction sets (AVX-512), NUMA-Aware memory management, and Lazy SMP for parallelism.
* **Neural Networks:** Detached network architecture (external `.nnue` files) to ensure flexibility, modular updates, and lightweight executables.

---

## 5. Acknowledgments and Credits

The ShashChess project is the result of a synergistic collaboration between open-source developers, academics, and industrial partners.

<img align="left" width="100" src="https://github.com/amchess/ShashChess/blob/master/doc/41/s_200_paolo.ciancarini.jpg?raw=true" alt="Prof. Paolo Ciancarini" style="margin-right: 15px;">

**Prof. Paolo Ciancarini** (University of Bologna)
For his invaluable academic guidance and fundamental contribution to defining the theoretical framework and scientific validation.

<br clear="all">
<br>

<img align="left" width="120" src="https://github.com/amchess/ShashChess/blob/master/doc/41/intelitalia.jpg?raw=true" alt="Intel Italia" style="margin-right: 15px;">

**Intel Italia**
For critical hardware support (HPC) necessary to validate engine modifications with the required statistical confidence.

<br clear="all">
<br>

Special thanks to:
* **Ing. Massimo Venuto** for continuous engineering and technical support.
* **Afro Ambanelli** and **Peter Martan** for curating the "Nuggets" test suites and complex positions, essential for the development methodology.
* The chess programming community and the "Giants" met at Santiago 2024 for inspiration and collaboration.