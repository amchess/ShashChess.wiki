# Hybrid Intelligence: The MCTS Architecture

[cite_start]**ShashChess** introduces a sophisticated **Hybrid Search Architecture**, integrating a state-of-the-art Monte Carlo Tree Search (MCTS) engine directly alongside the traditional Alpha-Beta search[cite: 895].

[cite_start]Crucially, this MCTS implementation is not a replacement but a **context-aware specialist**: it is selectively triggered based on Alexander Shashin's chess theory, specifically targeting defensive (*Petrosian*) and chaotic positions where standard engines often fail to find the most resilient path[cite: 896].

---

## 1. The Logic: Shashin-Guided MCTS

[cite_start]Traditional engines rely on Alpha-Beta pruning, which is highly effective but can suffer from "strategic blindness" in positions where long-term probabilities matter more than immediate tactical refutations[cite: 893, 894].

### The "MCTS by Shashin" Trigger
[cite_start]Unlike engines that use MCTS for everything (like *Leela Chess Zero*) or nothing (like *Stockfish*), ShashChess uses the **Shashin Framework** to decide *when* to use MCTS[cite: 898].

[cite_start]The engine analyzes the position's characteristics (**Win Probability**, **Piece Density**, **Mobility**) to classify it into a Shashin Zone[cite: 900]:

1.  **Petrosian Zones (Defensive/Passive):** These positions are notorious for being misevaluated by Alpha-Beta search. [cite_start]MCTS is activated here to find the most probabilistically sound defense[cite: 901, 902].
2.  [cite_start]**High-Density Capablanca:** In strategic positions with many pieces on the board, MCTS is enabled via the `MCTS Explore` option to understand statistical outcomes rather than calculating concrete variations[cite: 903, 904].

### Decision Flow Diagram
```mermaid
graph TD
    A[Root Position] --> B{Shashin Analysis}
    B -->|Standard Position| C[Alpha-Beta Search]
    B -->|Petrosian / High Density| D{Enable MCTS?}
    D -->|Yes| E[Hybrid MCTS Search]
    D -->|No| C
    C --> F[Best Move]
    E --> F