# Reinforcement Learning: BrainLearn

**ShashChess** moves beyond the static evaluation of traditional engines by implementing **BrainLearn**, a persistent **Online Reinforcement Learning (RL)** system.

While standard Stockfish relies on a massive Neural Network (NNUE) trained *offline* on billions of positions, ShashChess has the ability to learn *online* from its own experience, refining its understanding of specific positions the more it encounters them.

![BrainLearn Architecture](https://github.com/amchess/ShashChess/blob/master/doc/general/Rlearning/Rlearning.png?raw=true)

---

## 1. The Concept: Persistent Memory

In a typical chess engine, if you analyze the same position twice, the engine starts from scratch (unless it's in the temporary Hash Table). **BrainLearn** changes this by creating a **Persistent Experience File**.

This file acts as the engine's long-term memory, storing critical data about positions it has analyzed or played. Over time, this allows ShashChess to "remember" mistakes and successes, adapting its playstyle to its specific user's repertoire.

### What is Stored?
[cite_start]For every significant position, the engine records a data tuple[cite: 502]:
* **Signature:** A unique identifier for the board position.
* **Best Move:** The move the engine determined was best.
* **Depth:** How deep the search went.
* **Score:** The internal evaluation.
* **Performance:** A metric indicating the outcome or quality of the position based on experience.

---

## 2. How It Works: Q-Learning

The system utilizes a form of **Q-Learning / Self-Learning**.

* [cite_start]**Update Mechanism:** When the engine explores a position and finds a better score or deeper truth than previously recorded, it updates the "Experience File"[cite: 723].
* **Re-use:** When encountering a known position, ShashChess retrieves the stored data. This gives it a "head start," allowing it to prune bad lines faster and focus on promising variations that were validated in previous sessions.

> **Contrast with Stockfish:**
> [cite_start]* **Stockfish:** Uses a static, generalized "brain" (NNUE) that does not change between games[cite: 506].
> * **ShashChess:** Uses the NNUE as a baseline but layers a dynamic, personalized "memory" on top of it[cite: 509].

---

## 3. Best Practices & Usage

Because BrainLearn relies on high-quality data, it is designed for specific use cases.

* **🚫 Not for Bullet/Blitz:** In ultra-fast games, the search depth is too shallow to generate reliable learning data. [cite_start]The "noise" of bad moves would corrupt the memory[cite: 511].
* [cite_start]**✅ Ideal for Long Time Controls:** BrainLearn shines in **Classical** games, **Analysis**, and **Correspondence** chess (> 5 minutes per game)[cite: 730]. Here, the engine has time to generate deep, accurate data points.
* **✅ Opening Preparation:** By analyzing your specific opening repertoire repeatedly, ShashChess effectively builds a custom "book" that covers the specific lines you play, becoming an expert in your systems.