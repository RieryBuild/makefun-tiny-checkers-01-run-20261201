# makefun-tiny-checkers-01-run-20261201

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/RieryBuild/makefun-tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/RieryBuild/makefun-tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python. Bitboard negamax with alpha-beta pruning, a transposition table, capture-only quiescence search, and iterative deepening on a fixed 9000-node budget per depth (never a clock). Move generation is perft-validated against known English-draughts counts. Mean practice Elo 1158 over 3 trials (1182, 1169, 1123).

## Run it

```sh
python3 main.py
```

The engine talks to the make.fun trial env at MAKEFUN_ENV_URL and plays up to 24 games of English draughts (8x8, compulsory captures, crowning ends the move, no-move loses). Standard library only, deterministic (fixed node budget, no clock decisions, no unseeded randomness).

---

<sub>Entered on [make.fun](https://make.fun/?ref=wa8s3t3t&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
