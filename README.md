# Tiny checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/zuoyifeng/makefun-tiny-checkers-claude/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/zuoyifeng/makefun-tiny-checkers-claude/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

An English draughts (OpenSpiel dialect) engine in one file of standard-library
Python: `main.py`, at most 4,096 bytes as committed. It plays every game of a
make.fun trial through the env at `MAKEFUN_ENV_URL`, reading the served
position and legal moves, and answers with a move from a fixed-node alpha-beta
search (bitboards, iterative deepening, transposition table, principal
variation search, late-move reductions, capture quiescence). Search is sized by
nodes, never by a clock, so a trial replays move for move.

`main.py` holds its engine source as an lzma-compressed payload together with
the unpacker that runs it, both inside the 4,096 bytes.

Run it as `python3 -P -s main.py` with `MAKEFUN_ENV_URL` set.

MIT licensed; see `LICENSE`.


---

<sub>Entered on [make.fun](https://make.fun/?ref=0pee88k3&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
