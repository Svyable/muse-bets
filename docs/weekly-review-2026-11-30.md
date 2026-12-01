# Weekly review 2026-11-30 — full numbers

Scope: 132 settled v3-schema entries; 428 unique settled legs (207-217, 48.8%, pushes excluded).
6 entries skipped silently (off-schema). Dedupe: one count per unique (date, matchup, pick).
Ticket stats NOT deduped. Flat 1u. Script: hidden_files/weekly_review_2026_11_30.py
(adapted from the 11/23 script; week window = settled ≥ 2026-11-24).
Props note: the script's prop parser only reads entry-with-legs rows; the ledger now also
carries flat-schema prop rows. Combined props below were recomputed across both schemas
(136 settled legs); the script's 120-leg props block is stale and superseded by this file.

## Headline

A thin, quiet week that went well on paper and changed almost nothing underneath:
8 legs settled since 11/24, 6-2 (75.0%), all totals; staked legs 1-1 (-0.03u).
All staked legs now 30-38 (44.1%, -10.14u). Two pre-committed items resolve cleanly:
the CFB label split is FIXED (NCAAF = 0 legs; the 11/23 pause lifts automatically),
and the haircut re-audit due today says the haircut STAYS (60-69 bucket unchanged at
n=50, gap +21.5pp — no new legs landed in the bucket this week). Both NHL re-open
triggers pass (NHL trailing-20 13-7, 65.0%; non-NFL CLV evaluable base 6/6, 100%),
so the scoped NHL re-open returns. The dogfood structural trigger fires for the third
straight review (staked trailing-20 8-12, 40.0% vs the 60% line), and the edge
inversion is now a fourth consecutive observation inside the slice — this review acts
on it: claimed edge ≥8% goes paper-only and slice legs rank lowest-edge-first.

## Legs by sport

NFL 47-36 (56.6%, n=85), ROI +9.38u — still the best sport; this week 1-1 on 2 legs.
NFL away 19-10 (65.5%, n=30), trailing-20 12-8 (60.0%). NFL totals 21-12 (63.6%,
n=33), trailing-20 11-9 (55.0%) — exactly at the line. NFL home 6-14 (30.0%, n=21)
— unchanged, the drag. NFL overall trailing-20 10-10 (50.0%) remains under the old
55% line (that concentration rule was already replaced by the slices).
NHL 56-46 (54.9%, n=103), ROI +2.82u — the only non-NFL sport above breakeven at
scale; this week 2-0. NHL staked legs (all-time) 13-12 (52.0%, -0.03u) — breakeven.
NHL trailing-20 13-7 (65.0%) passes re-open trigger 1.
CFB 47-53 (47.0%, n=101), ROI -10.42u; NCAAF = 0 legs — the label split is fixed and
the 11/23 logging pause lifts. This week CFB 3-1 (+1.71u) on 4 legs.
NBA 31-44 (41.3%, n=75), ROI -10.21u — suspended, unchanged.
MLB 20-30 (40.0%, n=50), ROI -11.56u — worst sport at scale, unchanged (off-season).
WNBA 6-8 (42.9%, n=14), ROI -1.56u.

Non-NFL combined trailing-20: 9-11 (45.0%) — blanket re-open still fails; NHL's
re-open is scoped, not blanket.

## Legs by market / home-away

Moneyline 97-93 (51.1%, n=190) best; spread 54-63 (46.2%, n=120);
totals 56-61 (47.9%, n=118) — totals improved from 45.9% on this week's 6-2.
This week: all 8 settled legs were totals (6-2, 75.0%).
Home/away (sides only): away 86-80 (51.8%, n=167) vs home 64-76 (45.7%, n=142)
— split persists; home 6% bar stays.

## Calibration (logged confidence; haircut in force since 10/26 for raw ≥60)

| bucket | n | stated | actual | gap |
|---|---|---|---|---|
| <50 | 73 | 42.2% | 48.6% | -6.4pp (dogs conservative-or-better — fine) |
| 50-59 | 296 | 55.2% | 48.5% | +6.7pp (narrowed from +7.5pp — still above the 5pp bar) |
| 60-69 | 50 | 63.5% | 42.0% | +21.5pp — haircut STAYS (re-audit due today, 11/30) |
| 70+ | 9 | 73.1% | 100.0% | -26.9pp (tiny n) |

No legs settled in the 60-69 bucket this week, so the re-audit verdict is unchanged:
the 10-pt haircut for raw ≥60 stays. Next re-audit 12/07.

## CLV (corrected spread semantics)

Overall: beat 69 / lost 51 / push 123 / missing 185 (43.2% missing) — 57.5%
excl pushes, down from 58.5%. This week: beat 0 / lost 2 / push 6 / missing 0
(0% missing — capture clean again after the 11/23 regression). The 11/02 rule-4
gate can stand down; the sweep checklist step is doing its job on a thin week.
Honest caveat: this week's clean base is 8 legs. One full-slate week will tell
whether the fix is durable.

## Approach vs approach (flat 1u singles)

model-value n=341, 167-171 (49.4%), CLV 59%, ROI -13.89u — the workhorse is still
below breakeven at scale; it was again the only approach logged this week.
situational n=36, 16-19 (45.7%), CLV 60% — dual trigger still not met
(trailing-20 hit 47.4% ≤50% met, CLV 75% not <50%). line-movement n=13, 5-8
(38.5%), CLV 0% — failing both metrics but still n=13 <20, no new legs.
model-edge n=15, 7-8 (46.7%), CLV 71% — mixed, preliminary. brand-tax fade
(approach field) n=9, 6-3 (66.7%), ROI +6.40u — preliminary, best ROI.
fpi-chalk 0-3 stays demoted. dip-buy n=1, no verdict (eleventh week).
Multi-angle legs 10-7 (58.8%, n=17) — preliminary; this week 1-0.

## Claimed edge bands (numeric-aware parser)

below-4%: 53-45 (54.1%, n=100) — still the best eligible band. 4.0-5.9%: 27-27
(50.0%, n=55). 6.0-7.9%: 46-41 (52.9%, n=88). 8.0%+: 65-83 (43.9%, n=148) — the
worst eligible band; 8.0-11.9% sub-band 45-57 (44.1%, n=102, eligible), this week
3-0; 12%+ is 20-26 (43.5%, n=46, eligible). The inversion persists at every level:
the more edge the model claims, the worse the leg hits.

Inside the slice, the inversion is now a fourth consecutive observation:
slice-qualified legs by claimed edge — below-4% 12-3 (80.0%, n=15), 4-5.9%
12-6 (66.7%, n=18), 6-7.9% 4-5 (44.4%, n=10), 8-11.9% 4-4 (50.0%, n=8),
12%+ 1-1 (50.0%, n=2). The pre-committed n≥20-per-band check has still not fired
(below-4% at 15, 4-5.9% at 18), but the dogfood trigger (below) fires for the third
straight review, so this review acts on the ranking now rather than waiting for the
band check to complete.

## Brand tax (sides only)

Backing marquee 5-6 (45.5%, n=11); fading marquee 20-16 (55.6%, n=36, eligible)
— the fade lean is supported at the 20-leg bar but weakening. Fade/back rules stand.

## Stack-rank dogfood (Sven's 10/7 goal: 80%)

Slice-first dogfood (the staked set): 30-38 (44.1%, n=68), trailing-20 8-12 (40.0%)
vs the 80% goal — UNDER the 60% structural line for the third straight review;
daily average 41.6% over 26 days. The old global-rank series stays frozen.
Qualified=true: 112-125 (47.3%, n=237) vs qualified=false: 60-54 (52.6%, n=117)
— the binary-bar signal is still inverted on the full sample; qualified trailing-20
is 10-10 (50.0%), under the 65% guardrail. The staked subset keeps underperforming
the slice's paper record (64.5%): NFL staked legs are 12-17 (41.4%, -6.87u) while
the slice itself is 40-22. The mechanism is unchanged: the staked set is chosen by
ranking slice legs by claimed edge — the signal the ledger keeps showing is inverted.
Rule 3 below changes the ranking signal.

## Best slice

Slice-qualified (NFL away sides + NFL totals): 40-22 (64.5%, n=63), trailing-20
10-10 (50.0%) — still UNDER the 55% shrink trigger; the max-3 shrink from 11/23
stays in force (the 11/13 scale-up returns only when trailing-20 recovers above
55% at a weekly review).

## Tickets

Classic tiers unchanged (no classic tickets since 10/06): steady 2-3 (-1.67u),
balanced 1-13 (-10.35u), lottery 0-11 (-11.00u, suspended), single 1-0 (+0.71u),
single-lean 1-1 (-0.13u); all -22.43u over 33. Uncapped-tier staked legs @1u
singles: 30-38 (44.1%, -10.14u); this week 1-1 (-0.03u) — the CIN @ WAS under won
(staked 11/23, settled 11/24), the CHI @ DET under lost (Thanksgiving).

## Props discovery (prop-ledger, never merged into v3)

Settled prop legs (combined schemas): 136 (78-58, 57.4% excl pushes); this week
11 settled, 3-8 (27.3%) — the MNF trio went 0-3, McDavid over 1.5 points lost,
Thanksgiving went 2-3 (Gibbs and Javonte Williams won; Goff, Lamb, Allen lost),
and the two first-start QB completion overs split 1-1. No graduations, no kills.
The two patterns at 2-0 ("TE yardage under vs elite pass rush",
"workhorse-RB rushing over vs light box") got no new legs — still one instance
short. New pattern on the board: "first-start QB completions overs (checkdown
script)" 1-1 (n=2). Already graduated, unchanged: "star-RB vs elite run D" 3-0
(n=3, no new legs) and "efficient-RB vs soft-front overs" 2-1 (n=3, no new legs).
Already killed (historical): "struggling-QB passing under vs elite pass D" 1-3.
Pattern hygiene still failing: 77 of 136 props carry NO repeatable_pattern.
Sven's own legs in the v3 ledger: none newly settled this week.

## Pending (excluded from all stats above)

0 legs pending in either ledger.
