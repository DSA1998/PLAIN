# Overview
An open-source chess engine in development that uses an NNUE neural network much like other modern engines. I hope to see it on the CCRL rating list one day
---

## Plain 1 vs Stash 33

| Engine | Elo | Games | W-D-L | Score |
|---|---|---|---|---|
| **Plain 1** | **3520 ±29** | 506 | 360-105-46 (Plain 1 view) | 80.8% |
| Stash 33 | 3270 (anchor) | 506 | | |

- **TC:** 20s+0.2s, 1 thread, Hash 64MB, Move Overhead 20ms
- **Hardware:** GCP T2D (AMD EPYC 7B13, BMI2), 24 cores, concurrency 15+7
- **Runner:** fastchess 1.8.3-alpha, paired openings (`gaia8.epd`)
- **Adjudication:** draw after move 40 (8 moves within ±10cp), resign at ±700cp (4 moves)
- **Builds:** native Linux, AVX2/BMI2 (Stash: PGO)
- **Result:** +250 ±29 Elo vs Stash 33 (95%), 0 crashes / time losses

---
License: GPL-3.0
---
<sub>supported by Claude
