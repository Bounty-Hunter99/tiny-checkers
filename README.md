# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Bounty-Hunter99/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Bounty-Hunter99/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB English draughts (checkers) engine for the make.fun Tiny Checkers
bounty, by [Bounty-Hunter99](https://github.com/Bounty-Hunter99).

## How it works

- Bitboard move generation with compulsory multi-jump captures,
  perft-verified (depth 7 = 179,740; depth 8 = 845,931).
- Negamax search with principal-variation search, transposition table
  (exact no-capture-count Zobrist keys, ply-adjusted mate scores),
  killer moves, history ordering, late-move reductions, futility
  pruning, aspiration windows, and a capture/crown quiescence search
  with delta pruning.
- NNUE evaluation: 128 side-relative piece-square features into a
  clipped-ReLU hidden layer, int8-quantized weights, SWAR-packed
  accumulators updated incrementally, plus a king-endgame mopup term.
  Trained on ballot and odds-start self-play labeled by deeper search.
- Deterministic pacing: fixed node budgets sized by opponent level and
  piece count under a cumulative trial node pool (no wall-clock use).

`main.py` is the compressed entry (<= 4096 bytes).

## Run it

```sh
python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=7053etrm&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>

## License

MIT
