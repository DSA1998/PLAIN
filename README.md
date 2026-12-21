# Plain

A common UCI chess engine powered by an NNUE neural network.
## Overview

Plain is a open-source chess engine. It analyzes chess positions and
searches for the best moves, using an efficiently updatable neural network
(NNUE) for evaluation.

## Files

- `LICENSE` – the GNU General Public License v3
- `src/` – the complete source code
- `*.nnue` – the neural network file (already embedded in the release binaries)
## Builds

Release binaries are provided for several CPU targets, listed from newest to oldest:

1. `avx512-vnni`
2. `avx512`
3. `bmi2` (AVX2 + BMI2)
4. `avx2`
5. `sse41`

If you Not sure which one to download Start from the top of the list and try each
build in order. Use the first one that runs on your computer

License: GPL-3.0
---
<sub>supported by Claude
