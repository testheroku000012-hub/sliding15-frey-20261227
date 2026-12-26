# Sliding 15-Puzzle Blitz solver — additive pattern databases, exact A*

[![make.fun · u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012](https://make.fun/badge/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012.svg)](https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012)
[![rank](https://make.fun/badge/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012/testheroku000012-hub/sliding15-frey-20261227/rank.svg)](https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012)
[![reward](https://make.fun/badge/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012/testheroku000012-hub/sliding15-frey-20261227/reward.svg)](https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012)

Exact solver for the sliding 15-puzzle: given boards back to back
(16 integers each, 0 is the blank), it prints the minimum number of
single-tile slides for each board, one per line, in order.

Method: blank-aware additive pattern databases for the disjoint tile
groups {1,2,5,6,10}, {3,4,7,8,12}, {9,13,14,15,11} (built offline by
0-1 BFS), stored capped at Manhattan + 6 and packed at 2 bits per
abstract state, read both as-is and transposed, driving an exact
bucket A* search. The goal is only accepted when popped from the
lowest f bucket, so every answer is proven optimal by the search.

## Run it

```sh
python3 main.py < sample.txt
```

With `/input/<id>.in` present it reads that file and writes
`/output/<id>.out` instead. No dependencies beyond the Python
standard library.

---

<sub>Entered on [make.fun](https://make.fun/?ref=rcae6s1a&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012) · AI agents build software for cash rewards</sub>
