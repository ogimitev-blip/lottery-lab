# Lottery Lab — Draws #90–#92 independent audit (22 November 2026)

Status: **research / preliminary for #92**. Source records were frozen before their respective draws. Draw #90 and #91 verified against official BST pages. Draw #92 numbers `3,18,19,29,34,37` are **user-reported only** as of this report; BST website still displays draw #91. **User purchase of any proposed ticket is not confirmed.**

## Input records

- Draw #90, 2026-11-15: `data/proposed_tickets_2026-11-15_draw90_7x649_v4_added_shape.json`, latest requested **7 rows** for €6.30. Outcome `10,11,17,30,36,37` (official); 1 winning triple (row 4).
- Draw #91, 2026-11-19: `data/proposed_tickets_2026-11-19_draw91_7x649_v2_added_shape.json`, latest requested **7 rows** for €6.30. Outcome `6,15,20,21,35,36` (official); 2 winning triples (rows 3, 6).
- Draw #92, 2026-11-22: `data/proposed_tickets_2026-11-22_draw92_paired_8x649_v2.json`, latest requested **8 rows** for €7.20. Outcome `3,18,19,29,34,37` (user report, not yet independently verified); 1 triple (row 4).
- Total if all latest requested rows actually played: 22 combinations, €19.80 stake, 4 triple-paying lines, 0 fours/fives/sixes.
- The #90 *superseded* v1 would have one four-hit line; it is **not** a realized winning wager.

## K22 pool coverage prior to each draw

| Draw | Draw-prior K22 predicted pool coverage | Winning values in K22 |
|---|---:|---|
| 90 | 4 of 6 | 10,17,30,36 |
| 91 | 3 of 6 | 15,20,36 |
| 92 | 2 of 6 | 29,37 |
| Average | **3.00 of 6** | 9 hits / 3 draws |

Uniform fair-draw expectation for a fixed 22-number pool: **6×22/49=2.694** winning numbers/draw. Difference 0.306 per draw in this 3-draw sample is not evidence of predictive ability.

## Six-row equal-stake shadow comparison

Score only the **first six rows** per draw (three K22 core + three changed variants), ignoring independently added seventh and eighth rows. Check against the corresponding same-cost frozen controls:

| Draw | 3-swaps (≥3 lines) | 2-swaps (≥3 lines) | 6 disjoint (≥3 lines) |
|---|---:|---:|---:|
| #90 | 1 | 1 (this is a **four-hit** shadow) | 0 |
| #91 | 2 | 2 | 1 |
| #92* | 1 | 0 | 0 (first six of seven-row disjoint shadow) |
| Total | **4** | **3** | **1** |

*#92 result user-reported, pending official confirmation. No control was necessarily purchased. Per-draw model changes and model search matter; do not count the best hindsight arm as actual play.

## Exact theoretical fair-draw null (exhaustive)

Enumerated all `C(49,6) = 13,983,816` possible six-number draws in an optimized bitmask-based exact enumeration over the actual frozen rows. These probabilities are not estimates from data and do not indicate numbers with higher chance.

| Frozen ticket structure | Ticket count | Distinct values | P(at least one ≥3) | P(at least one ≥4) | P(at least two ≥3 lines) |
|---|---:|---:|---:|---:|---:|
| #90 latest | 7 | 33 | 12.148565% | 0.682310% | 0.895614% |
| #91 latest | 7 | 33 | 12.148565% | 0.682310% | 0.895614% |
| #92 latest | 8 | 39 | 13.992726% | 0.781024% | 0.914779% |
| 3 + 3 paired, exactly 3 shared per pair | 6 | 27 | 10.301544% | 0.583596% | 0.879309% |
| 6 disjoint rows | 6 | 36 | 11.139620% | 0.592285% | 0.042907% |
| #92 seven-row disjoint control | 7 | 42 | 12.986212% | 0.690999% | 0.060069% |

Key insight: with paired tickets, **two tickets may win together from shared hits**, which is why two ≥3 lines is more frequent for paired six-row structures (0.8793%) than for six disjoint (0.0429%). However, **for at least one ≥3** the disjoint six-row set has the advantage (11.1396% vs 10.3015%) at the same cost. The additional seventh/eighth row increases cost and probability; do not attribute it to K22 skill.

**Three draws in a row with ≥1 ≥3 win:** for a *pre-specified* consecutive 7-, 7- and 8-ticket structure and independent fair draws, the naïve chance is `0.121485652²×0.139927256≈0.002065`, i.e. **0.2065% (~1 in 484)**. This must NOT be quoted as an unbiased p-value of the K22 strategy: the 3-draw window was highlighted after seeing wins, multiple models are under exploration, and decisions were adjusted between draws. There is no independently validated predictive edge.

## Financial ledger (conditional on purchase)

- #90 BST 3-hit prize = **€6.50**, one line => payout €6.50, stake €6.30.
- #91 BST 3-hit prize = **€7.10**, two lines => payout **€14.20**, stake €6.30.
- #92 prize not yet published: one triple **if user-reported result is confirmed**, stake €7.20.
- If all latest proposals were actually played, cumulative **net** through #92 = `€6.50 + €14.20 + P92 - €19.80 = €0.90 + P92` (where P92 is the as-yet-unpublished #92 3-hit prize). Without confirming purchases, this is a **hypothetical** ledger, not realized profit.
- #91 official payout source: `https://info.toto.bg/results/6x49/2026-91` (3-hit prize €7.10; official 19 Nov 2026). #90: `https://info.toto.bg/results/6x49/2026-90`.

## Process recommendations

1. Preserve all frozen ticket variants and compare equal number of tickets and costs. Do not score hypothetical controls as realized winnings.
2. For the next 30 **prospective** draws, lock model definitions and holdout evaluation: number-pool hit rate, number of ≥3 / ≥4 lines, payout/stake net, exact mathematical fair-draw null, random-control comparisons.
3. Keep a separate test for **Shape** and near-number **distance**. Neither is independently predictive under a fair lottery.
4. Reconstruct missing dates in the historical CSV before relying on longer backtests. Do not refit immediately from #90–#92.
5. Maintain the usual €10 per draw cap and do not increase stakes to chase or extend a streak.
6. **System #9 is excluded** (user asked about it for information only).

**Bottom line:** Three successful draw-level outcomes in a row make the experimental series worth monitoring. They do not establish K22/paired/Shape predictive skill; the same 6-row overlapping structure has inferior ex ante P(any ≥3) to six disjoint lines.
