# tiny-checkers-4k

A compact English draughts (checkers) engine in a single Python file, built for the make.fun tiny-checkers-01 competition. Negamax alpha-beta search with a transposition table, capture quiescence, and fixed node budgets — no clock reads, so play is replay-safe.

[![Competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/massy-o/tiny-checkers-4k/rank.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/massy-o/tiny-checkers-4k/reward.svg)](https://make.fun/competitions/tiny-checkers-01-run-20261201)

## How it works

The engine plays 8x8 English draughts with forced captures and multi-jumps, using move strings such as `c3d4` for a quiet step and `a3c5e7` for a double jump.

Search is negamax with alpha-beta pruning, backed by a transposition table. Move ordering uses principal-variation search (PVS) together with killer moves and a history heuristic, and capture sequences are extended by a quiescence search so tactical shots are not cut off mid-exchange. Positions with no legal move, and the trial draw rules, are handled inside the search itself.

Evaluation combines material — a man counts 100 and a king 300, deliberately valuing kings well above the house scale — with piece-square terms that reward advancement toward the promotion row and central control. An endgame amplification sharpens the score as material disappears, and a small step-mobility term (counting the quiet moves available to each side) breaks ties between otherwise similar positions.

Because the engine never reads a clock, every decision is a pure function of the position: it searches to a fixed per-move node budget, so the same position always produces the same move and any trial can be replayed exactly.

The budget is banded by the opponent's rating — 6000, 14000, 22000 or 30000 nodes per move — and grows by half again (x1.5) once ten or fewer pieces remain on the board, when deeper search is cheap and decisive. Over a long trial the budget also tapers down as the cumulative node count climbs, keeping the total thinking time comfortably inside the limits no matter how many games the trial schedules.

## Local practice

In local practice trial 0 the engine scored an Elo of about 1213 against the kit's house ladder, using roughly 186 seconds of the 360-second trial clock — and no single move came close to the 10-second per-move cap. The shipped `main.py` (2,952 bytes) is the packed form of a readable 7,186-byte source, produced by the kit's official compress command; the whole repository snapshot stays under 5 KB.

## License

MIT
