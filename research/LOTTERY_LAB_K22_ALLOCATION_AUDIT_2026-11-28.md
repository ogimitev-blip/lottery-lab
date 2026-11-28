# Lottery Lab — K22 and number-allocation audit (28 November 2026)

**Scope:** two independent hypotheses: (1) does K22 select more winning values than the fair-draw null? (2) do ticket-structure choices give a better probability of *at least one three-number-paying line* at identical ticket count? These are distinct from predicting winning numbers. The audit was completed **before draw #94**, without changing any previously frozen user proposal. **No purchases have been confirmed.**

## Sources and strict cutoff

- Model, unchanged: `lottery/models.py` — `production_score_649`, `flex_pool`, historical frequency 20/50/100/full, FM/momentum, repeats/neighbor motifs, overdue gap >20 using λ=0.75; flex pool takes top 20 and overlays from last two draws where applicable.
- History: `data/draws_649.csv`, official up to #93 (26 Nov 2026); **300** rows, only **31 dated, 269 undated**, undated order assumed chronological, not independently authenticated.
- Ticket proposals: `data/proposed_tickets_2026-11-29_draw94_8x649_v1.json` and `data/proposed_tickets_2026-11-29_draw94_22x649_v2_budget20.json` (8 lines €7.20, 22 lines €19.80). Both remain **unchanged**.
- New controls: `research/draw94_shadow_allocation_controls_2026-11-28.json`, **shadow only**, generated without seeing #94's outcome.
- Existing historical study on 15 Nov reported 439 / 150 K22 pool hits. This new independent reimplementation gives 441 / 150. The **two-hit discrepancy requires a row-by-row reproducibility comparison** of the earlier analysis before treating either historical total as a canonical benchmark; implementation/tie-break details may differ.

## Part A — K22 walk-forward number selection (no look-ahead within each test)

For each target draw, compute all K22 indicators using **strictly older** archived rows, build a 22-value pool, then count how many of the target's six winning numbers are inside it. Also score simple score-ranked top-22 (without flex overlay) and smoothed-frequency top-22.

| Historical test window | K22 hit count | K22 hits/draw | Score top-22 | Smooth top-22 | Uniform expected/draw |
|---|---:|---:|---:|---:|---:|
| Most recent 30 (dated) | 94 | **3.133** | 3.100 | 2.900 | 2.694 |
| 60 draws | 177 | **2.950** | 2.817 | 2.817 | 2.694 |
| 100 draws | 299 | **2.990** | 2.850 | 2.890 | 2.694 |
| 150 draws | **441** | **2.940** | **2.833** | **2.780** | **2.694** |

Uniform fair-draw null per draw for a fixed **preselected** 22-value pool: hypergeometric with mean `6×22/49 = 2.69388`, variance `1.32976`. Under an *unadapted, preregistered hypothesis* the exact one-sided upper tail for ≥441/150 is ≈`0.00502`, and for ≥94/30 is ≈`0.02250`.

**Crucial limitation:** neither tail is a valid confirmatory significance claim here. The K22 family and evaluation choices were developed using the same historical archive; many alternatives and windows have already been tried, and 269 archived records lack dates/provenance. This is **retrospective, researcher-tuned walk-forward**, *not* an independent blind holdout. The stronger K22 rate is **hypothesis-generating only**; no proven predictive skill.

## Part B — Ticket allocation at equal spend under a fair lottery

Uniform independent 6-of-49 outcomes were simulated **200,000 times** using identical outcomes for every strategy. Four **predraw-frozen** or shadow-frozen designs:

| Design | Price | Number coverage | At least one ≥3 | At least one ≥4 | At least two ≥3 lines |
|---|---:|---:|---:|---:|---:|
| Original 8 lines, near-paired | €7.20 | 39/49 | **13.886%** | 0.765% | 0.904% |
| Shadow 8 completely disjoint lines | €7.20 | 48/49 | **14.856%** | 0.799% | 0.082% |
| Original 22 lines | €19.80 | 49/49 | **36.702%** | 2.151% | 4.217% |
| Shadow 22 balanced 2-or-3 uses/number | €19.80 | 49/49 | **37.215%** | 2.180% | 3.857% |

Simulation standard error for the at-least-one-≥3 percent is ~0.08 percentage point for 8 lines and ~0.11 pp for 22 lines. The **difference** is best assessed using the shared-sample paired differences (not these independent SEs). Values are **Monte Carlo**, not exact mathematical optima or predictions.

### What changes, and what does not

- With equal **8-line** spend, spreading coverage (48 different numbers) modestly improves the chance of **at least one** triple compared with three close variants; overlapping variants make **two simultaneous** qualifying lines more likely. This is a structure/payout-correlation tradeoff, not a way to predict drawn values.
- With equal **22-line** spend, the balanced non-overlapping-triplet shadow offers an observed **+0.513 percentage point** in the chance of at least one triple versus the original design (37.215% vs 36.702%). It has the *same* 49/49 coverage and **15 values used twice, 34 used three times**. The original 22-row set has only **three** pairs of tickets with ≥3 shared values; the shadow has **zero**. Do not call this design optimal based on this one randomized audit.
- Every distinct six-number line has the **same fair-draw jackpot probability**. Increases from 8 to 22 tickets are paid for by a corresponding increase in stake and expected loss.

## Decision and next research steps

1. **Keep the frozen #94 user selection unchanged**; the balanced and disjoint controls are **research-only** (no claims of having played them).
2. Make the *primary criterion* for ticket allocation, at any fixed cost: maximize mathematically calculated or validated-simulation `P(at least one exact ≥3 match)`. Track `P(at least one ≥4)`, `P(two or more ≥3)` and the full prize/stake ledger as separate tradeoffs; use exact enumeration for candidates where feasible.
3. For number selection, split prospective evaluation by the **K22 pool hit count**, *without* conditioning candidate choice on results. Compare frozen K22 vs the unmodified top-22/smoothed-score/random baseline at fixed pool size.
4. Verify date/draw-number metadata for 269 older rows; resolve discrepancy 439 vs 441 over 150 before using the retrospective p-value to claim anything.
5. Precommit to **at least 30 future draws** with no parameter changes, then review. 30 is exploratory; use more draws for a robust forecastability test. Keep **System #9 excluded**.
6. Maintain a draw-budget cap the user selects (usual €10, optional €20 variant only by choice). Do not increase stakes based on streaks.

**Conclusion:** There are signs worth **testing**, not proof of predictive power. The strongest actionable finding is that, at a **fixed** ticket budget, lower overlap modestly improves `P(any ≥3)`. The alternative controls offer a reproducible prospective comparison without changing purchased recommendations.
