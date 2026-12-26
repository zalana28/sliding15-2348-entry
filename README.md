[![make.fun · u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012](https://make.fun/badge/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012.svg)](https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012)
[![rank](https://make.fun/badge/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012/zalana28/sliding15-2348-entry/rank.svg)](https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012)
[![reward](https://make.fun/badge/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012/zalana28/sliding15-2348-entry/reward.svg)](https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012)

# Sliding 15-Puzzle Blitz — Fastest Exact Solver

Reads a solvable 4x4 sliding 15-puzzle board from stdin (4 lines of 4
space-separated integers, `0` = blank) and prints the **minimum** number
of single-tile slides needed to reach `1 2 3 ... 15 0` in row-major
order. Pure Python 3 standard library, single file (`main.py`).

## Run

```sh
printf '2 3 7 4\n1 5 0 8\n9 6 10 12\n13 14 11 15\n' | python3 main.py
# 9
```

Extra whitespace/newlines in the input are tolerated. An unsolvable
board (outside the task spec) prints `-1` instead of searching forever.

## Algorithm

A* over a bit-packed board (4 bits per cell), guided by

```
h = max(Manhattan + 2 * linear-conflict deletions,
        disjoint pattern-database sums)
```

- **Linear conflict** (admissible form): per row/column, tiles whose
  goal lies in that line must appear in goal order; the minimum number
  of tiles to remove to make the sequence increasing (length minus
  longest increasing subsequence) each cost at least 2 extra moves.
  Per-line values are table lookups, updated incrementally (a move
  touches only three lines).
- **Disjoint pattern databases**: tiles are split into groups of
  4+4+4+3. Each group table stores the minimum number of moves *of that
  group's tiles* needed to bring them home (0-1 BFS over placements of
  the group tiles plus the blank; sliding the blank through other tiles
  costs 0). Group values sum to an admissible heuristic. Three
  partitions are embedded (2x2 blocks, rows, columns); the maximum is
  taken.
- **Staged search**: easy boards run Manhattan+linear-conflict only and
  never pay for pattern-table decompression. If an expansion cap is hit,
  the search restarts with one partition, then with all three.

Tables are embedded compressed (zlib/lzma + base85) in `main.py` and
decompressed lazily. See `NOTES.md` for construction details and limits.

## Tests (measured on a shared, CPU-throttled VM; Python 3.12)

- Public sample → `9`; solved board → `0`; one-move board → `1`.
- **4,954 boards cross-checked against independent BFS** from the goal
  (every board up to depth 10, plus 300 sampled boards at each of
  depths 11-14): all exact.
- 7 scramble boards (20-45 scramble moves) cross-checked against an
  independent Manhattan-only A*: all agree.
- Hard boards, end-to-end subprocess time: optimum 38 → 0.15 s,
  optimum 42 → 0.49 s, optimum 46 → 0.56 s, optimum 50 → 24 s.
  (A Manhattan-only A* needed 12.5 s and 87 s on the optimum-42 and
  optimum-50 boards respectively.)
- Random scrambles: 80-move scrambles solved in 0.16-1.5 s;
  120-move scrambles (optima 46/54/50) in 0.97 s / 0.97 s / 8.3 s.
- Sample rerun output is byte-identical (`9\n`).
