# tiny-checkers entry

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/gianghentai-cmyk/tiny-checkers-4kb/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/gianghentai-cmyk/tiny-checkers-4kb/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

A checkers engine in 4 KB of Python: bitboard negamax alpha-beta with a
transposition table, capture-only quiescence, principal-variation search
with late-move reductions, and iterative deepening on a fixed node
budget (deterministic, so replays match). The evaluation combines
material, piece-square tables, runaway-man cones, mobility, and an
endgame amplification term. `main.py` is a compressed payload with its
unpacker; the engine it unpacks is standard-library Python only.
