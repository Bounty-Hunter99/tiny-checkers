# tiny-checkers

[![make.fun](https://img.shields.io/badge/make.fun-tiny--checkers-blue)](https://make.fun/competitions/tiny-checkers)
[![referral](https://img.shields.io/badge/ref-7053etrm-green)](https://make.fun/r/7053etrm)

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

## License

MIT
