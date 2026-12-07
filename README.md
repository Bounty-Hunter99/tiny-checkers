# tiny-checkers

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/Bounty-Hunter99/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/Bounty-Hunter99/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A 4 KB English draughts (checkers) engine for the make.fun Tiny Checkers
bounty, by [Bounty-Hunter99](https://github.com/Bounty-Hunter99).

## How it works

- Bitboard move generation with compulsory multi-jump captures.
- Negamax search with principal-variation search, transposition table
  (incremental Zobrist hashing), late-move reductions, history ordering,
  and a capture quiescence search with delta pruning.
- NNUE evaluation: 128 piece-square features (side-relative) into a small
  clipped-ReLU hidden layer, int8-quantized weights, SWAR-packed
  accumulator updated incrementally, per-lane lookup-table evaluation.
  Trained on self-play positions labeled by deeper search.
- Fixed node budgets (deterministic; no wall-clock dependence), sized to
  the trial thinking clock with a safety margin.
- Perft-verified move generation (depth 7 = 179,740; depth 8 = 845,931).
- The entrypoint is packed with make.fun's official compress step; the
  readable source it was packed from is kept beside it in this folder.

`main.py` is the compressed entry (<= 4096 bytes), produced from a
readable source kept with the build record.

## Run it

```sh
python3 -P -s main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=7053etrm&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>

## License

MIT
