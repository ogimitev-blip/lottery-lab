# Draw 96 (2026-12-06): three simultaneous structural motifs in 6/49

## User-supplied result and observation

Reported 6/49 numbers: **8, 16, 21, 31, 32, 41** (from the second user-supplied draw image; separate independent official confirmation not part of this research note).

- Consecutive pair: **31–32**.
- At least three numbers with the same final digit: **21, 31, 41**.
- Doubling pair: **8 and 16** (16 = 2 × 8).
- Extra stronger motif: arithmetic progression spaced 10: **21, 31, 41**.

## Exact uniform-draw combinatorial baseline

Exhaustively enumerate all **C(49, 6) = 13,983,816** six-number sets, each equally likely. Count the following events on each six-number set:

- A: at least one pair of consecutive numbers;
- T: at least three numbers sharing a final decimal digit;
- D: at least one pair where the larger equals twice the smaller;
- P: at least one three-number arithmetic progression with consecutive differences exactly 10.

| Event | Favourable combinations | Exact probability |
| --- | ---: | ---: |
| A | 6,924,764 | 49.519845% |
| T | 1,288,716 | 9.215768% |
| D | 3,855,726 | 27.572774% |
| A and T and D | **148,789** | **1.064009%** |
| P | 421,032 | 3.010852% |
| A and P and D | **53,423** | **0.382034%** |

Enumeration: six nested loops 1 ≤ a < b < c < d < e < f ≤ 49; for each set, compute adjacent sorted pairs, same final digits, all doubling pairs, and difference-10 triples. Each valid six-number combination is counted exactly once.

## Interpretation and limitations

All three motifs co-occur in about **1 in 94** random draws. With the stronger +10 arithmetic-progression criterion, co-occurrence is about **1 in 262** random draws. These patterns are *not independent*, so do not multiply their marginal probabilities. The event classes were selected retrospectively after seeing the results, which makes the observed rarity prone to post-hoc / look-elsewhere bias. It does **not** make future draws containing such patterns more likely or improve lottery forecasts.

Prospective Lottery Lab research can record **A/T/D/P** as non-predictive descriptors, then compare their frequencies with these exact fair-draw baselines across a long series of verified draws. Never score a selected pattern as a prospective forecast unless it was declared before the draw.
