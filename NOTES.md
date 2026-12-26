# Design notes

## Problem shape

Exact optimum is mandatory; speed is the ranking. The difficulty of a
15-puzzle board is extremely variable at fixed optimum depth, so the
design goal was a heuristic strong enough that A* node counts stay
manageable to depth ~50, without paying heavy startup on easy boards.

## What was tried, in order (same hard boards throughout)

Boards used for comparisons (optimum in parentheses):
`d42 = 2 1 3 8 / 7 6 14 11 / 15 5 9 4 / 10 0 13 12` (42),
`d46 = 3 4 0 12 / 5 14 8 7 / 2 13 15 9 / 11 10 1 6` (46),
`d50 = 7 11 1 8 / 9 4 15 3 / 12 10 0 5 / 13 2 14 6` (50).

1. **A* + Manhattan only** (v1): d42 12.5 s, d50 87 s in-process.
   Correct but far too slow past depth ~40.
2. **+ linear conflict**: d42 1.4 s, d50 ~45 s. The admissible form
   matters: counting *all* conflicting pairs can overestimate when one
   tile conflicts with several others. I used deletions =
   `len(seq) - LIS(seq)` per line, which is the minimum-vertex-cover
   form. (Spot-checked consistency: max heuristic drop over 20,000
   random boards x all moves was 1.)
3. **IDA\* + linear conflict + transposition table**: d42 4.6 s,
   d50 40 s. Re-expansion across bound iterations ate the cheaper
   per-node cost; A* won.
4. **+ disjoint pattern databases (4+4+4+3)**: one partition (2x2
   blocks) cut d42 expansions 84k -> 7k; three partitions (blocks,
   rows, columns) cut d50 expansions 818k -> 419k vs one partition.
   Final staged solver: d42 0.49 s, d46 0.56 s, d50 24 s end-to-end
   as a subprocess (shared/throttled VM, Python 3.12; empty
   `python3 -c pass` alone took ~100 ms here).

## Table construction (offline, embedded compressed)

- Line tables: for each row/column, all 65,536 possible 4-nibble line
  codes -> linear-conflict deletions; plus per-row Manhattan sums.
  786,432 bytes raw, 7,096 bytes zlib, ~2 ms to decompress.
- Pattern database per group: 0-1 BFS over (positions of group tiles,
  blank). Sources are all states with the group tiles home and the
  blank anywhere else, distance 0. Sliding a group tile into the blank
  costs 1; sliding the blank through a non-group tile costs 0. The
  table value is therefore a lower bound on moves of that group's
  tiles in any solution, and group values sum admissibly because each
  move slides exactly one tile. A 4-tile table has 16^5 = 1,048,576
  entries (524,160 reachable; the rest hold 255), a 3-tile table 16^4.
  One partition is 3,211,264 bytes raw, ~164 KB lzma, ~60 ms to
  decompress all four group tables. Three partitions are embedded;
  `main.py` is 691 KB, almost all of it base85 table data.
- Lookup is direct indexing (positions packed as nibbles), no rank
  computation. Group keys for a partition are packed into one int and
  updated per move with two xors.

## Staged search

1. Manhattan + linear conflict, cap 6,000 expansions.
2. Restart with the blocks partition, cap 100,000 expansions.
3. Restart with all three partitions, uncapped.

Easy/medium boards finish in stage 1 and never decompress pattern
tables. Worst-case restart waste is the two caps (~0.1 s + ~2-3 s on
this VM) before the strongest heuristic runs. Caps were chosen from a
25-board scramble sweep (30-80 scramble moves) where pattern databases
sometimes helped 10x even at low initial heuristic, so a purely
heuristic-based stage choice was unreliable.

Other details: board packed 4 bits/cell; child heuristic incremental
(only three lines change per move); heap ties prefer larger g;
immediately undoing the previous move is skipped; goal generated with
`ng == parent f` returns immediately; parity check returns -1 for
unsolvable input instead of exhausting the component.

## Tests

- Sample -> 9, solved -> 0, one-move -> 1, unsolvable (14/15 swapped)
  -> -1, extra whitespace tolerated, rerun byte-identical.
- Independent BFS from goal: every board to depth 10 plus 300 sampled
  boards at each depth 11-14 (4,954 boards) all match BFS distance.
- Independent Manhattan-only A* agrees on 7 scramble boards
  (optima 20, 23, 20, 25, 38, 26, 23).
- Subprocess timings: optima 38/42/46/50 -> 0.15/0.49/0.56/24 s;
  80-move scrambles 0.16-1.5 s; 120-move scrambles (optima 46/54/50)
  0.97/0.97/8.3 s.

## Honest limits

- A truly hard random board (optimum in the mid-50s with an unlucky
  heuristic gap) can still take minutes and large memory: A* stored
  ~0.8-1.5M boards on the d50 board. Depth alone does not predict
  runtime (optimum 54 solved in 0.97 s; optimum 50 took 24 s).
- Bigger pattern databases (5+5+5 or 6+6+3) would be stronger but the
  tables grow to millions of entries per group; embedding them would
  make `main.py` multi-megabyte and decompression/lookup slower.
  4+4+4+3 x 3 partitions was the size/speed sweet spot found.
- Timings are from a CPU-throttled shared VM under Python 3.12, not the
  judging environment (Python 3.13); relative ordering of the design
  choices should carry over, absolute numbers will differ.
- Input is assumed to be 16 integers forming a permutation of 0..15,
  as specified; malformed input is not validated beyond length.
