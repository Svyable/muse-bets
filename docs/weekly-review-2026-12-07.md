# Weekly review 2026-12-07 — full numbers

Scope: 135 settled v3-schema entries; 434 unique settled legs (212-218, 49.3%, pushes excluded).
10 entries skipped silently (off-schema). Dedupe: one count per unique (date, matchup, pick).
Ticket stats NOT deduped. Flat 1u. Script: hidden_files/weekly_review_2026_12_07.py
(adapted from the 11/30 script; week window = settled ≥ 2026-12-01).
Props note: the script's prop parser only reads entry-with-legs rows; the ledger now also
carries flat-schema prop rows. Combined props below were recomputed across both schemas
(142 settled legs); the script's 120-leg props block is stale and superseded by this file.
Restatement: the pre-week combined base recomputes to 78-57 (135 legs), not the 11/30
file's 78-58 (136) — a 1-leg dedupe correction; immaterial, series is now 135 → 142.

## Headline

The best staked week in a while, on a thin slate: 6 legs settled since 12/01, 5-1
(83.3%), all of it totals going 4-0; staked legs 4-1 (+2.74u), all staked now 34-39
(46.6%, -7.40u). The staked trailing-20 improved 40% → 50% and the qualified
trailing-20 recovered to exactly 65% — but both are still under their lines, and the
dogfood structural trigger fires for the fourth straight review. The 11/30
lowest-edge-first ranking has had only one week (5 staked legs) to prove itself, so
this review holds it and pre-commits the escalation instead of changing the ranking
again. The slice edge-band check fired: the 4.0-5.9% band reached n=21 at 71.4%
with the gap intact — lowest-edge-first is confirmed, not reverted. One props
graduation: "workhorse-RB rushing over vs light box" reaches 2-1 (66.7%, n=3).
Haircut re-audit due today: STAYS (60-69 bucket unchanged, n=50, gap +21.5pp).
CLV capture clean for the second straight week (0 missing on 6 legs, thin base).

## Legs by sport

NFL 50-37 (57.5%, n=89), ROI +11.17u — still the best sport; this week 3-1 (+1.79u).
NFL away 19-11 (63.3%, n=31), trailing-20 11-9 (55.0%). NFL totals 24-12 (66.7%,
n=36), trailing-20 12-8 (60.0%). NFL home 6-14 (30.0%, n=21) — unchanged, the drag.
NFL overall trailing-20 10-10 (50.0%) remains under the old 55% line (that
concentration rule was already replaced by the slices).
NHL 57-46 (55.3%, n=104), ROI +3.77u — the only non-NFL sport above breakeven at
scale; this week 1-0 (+0.95u). NHL staked legs (all-time) 14-12 (53.8%, +0.92u).
NHL trailing-20 13-7 (65.0%) passes re-open trigger 1.
CFB 48-53 (47.5%, n=102), ROI -9.47u; NCAAF = 0 legs — label split stays fixed.
This week CFB 1-0 (+0.95u) on the NDSU +9.5 paper leg.
NBA 31-44 (41.3%, n=75), ROI -10.21u — suspended, unchanged.
MLB 20-30 (40.0%, n=50), ROI -11.56u — worst sport at scale, unchanged (off-season).
WNBA 6-8 (42.9%, n=14), ROI -1.56u.

Non-NFL combined trailing-20: 11-9 (55.0%) — hit passes, but its CLV is 1b/2l/9p
with 8 missing, so the blanket re-open still fails; NHL's re-open is scoped, not blanket.

## Legs by market / home-away

Moneyline 97-93 (51.1%, n=190) best; spread 55-64 (46.2%, n=122);
totals 60-61 (49.6%, n=122) — totals improved from 47.9% on this week's 4-0.
This week: all 6 settled legs were totals (4-0, 100.0%) plus spread 1-1; no moneylines.
Home/away (sides only): away 87-81 (51.8%, n=169) vs home 64-76 (45.7%, n=142)
— split persists; home 6% bar stays. Neutral 1-0 (n=1).

## Calibration (logged confidence; haircut in force since 10/26 for raw ≥60)

| bucket | n | stated | actual | gap |
|---|---|---|---|---|
| <50 | 73 | 42.2% | 48.6% | -6.4pp (dogs conservative-or-better — fine) |
| 50-59 | 302 | 55.2% | 49.2% | +6.1pp (narrowed from +6.7pp — still above the 5pp bar) |
| 60-69 | 50 | 63.5% | 42.0% | +21.5pp — haircut STAYS (re-audit due today, 12/07; no new legs in the bucket) |
| 70+ | 9 | 73.1% | 100.0% | -26.9pp (tiny n) |

No legs settled in the 60-69 bucket this week, so the re-audit verdict is unchanged:
the 10-pt haircut for raw ≥60 stays. Next re-audit 12/14.

## CLV (corrected spread semantics)

Overall: beat 70 / lost 52 / push 127 / missing 185 (42.6% missing) — 57.4%
excl pushes, down from 57.5%. This week: beat 1 / lost 1 / push 4 / missing 0
(0% missing — capture clean again after the 11/23 regression, second straight clean
week). Honest caveat: this week's clean base is 6 legs. One full-slate week will tell
whether the fix is durable.

## Approach vs approach (flat 1u singles)

model-value n=346, 171-172 (49.9%), CLV 59%, ROI -11.18u — the workhorse is still
below breakeven at scale with positive CLV; it was again the only approach logged
this week except one situational leg. situational n=37, 17-19 (47.2%), CLV 60% —
dual trigger still not met (trailing-20 hit 47.4% ≤50% met, CLV 3b/0l, 100%, not
<50%). line-movement n=13, 5-8 (38.5%), CLV 0% — failing both metrics but still
n=13 <20, no new legs. model-edge n=15, 7-8 (46.7%), CLV 71% — mixed, preliminary.
brand-tax fade (approach field) n=9, 6-3 (66.7%), ROI +6.40u — preliminary, best ROI.
fpi-value n=6, 3-3; fpi-chalk 0-3 stays demoted. mild-value 1-1; structural 1-0;
projection gap 1-0 (CLV 100%); dip-buy n=1, no verdict (twelfth week).
Multi-angle legs 11-7 (61.1%, n=18) — preliminary; this week 1-0 (the KC @ LAR
under was the situational multi-angle leg). Two legs short of n=20.

## Claimed edge bands (numeric-aware parser)

below-4%: 53-45 (54.1%, n=100) — still the best eligible band. 4.0-5.9%: 30-27
(52.6%, n=58). 6.0-7.9%: 48-42 (53.3%, n=91). 8.0%+: 65-83 (43.9%, n=148) — the
worst eligible band; 8.0-11.9% sub-band 45-57 (44.1%, n=102, eligible), 12%+ is
20-26 (43.5%, n=46, eligible). The 8%+ band's trailing-20 is 9-11 (45.0%) — under
the 50% re-open line, so claimed edge ≥8% stays paper-only. The inversion persists
at every level: the more edge the model claims, the worse the leg hits.

Inside the slice, the inversion is now a fifth consecutive observation — and the
pre-committed n≥20-per-band check has fired on the 4.0-5.9% band:
slice-qualified legs by claimed edge — below-4% 12-3 (80.0%, n=15), 4-5.9%
15-6 (71.4%, n=21), 6-7.9% 4-6 (40.0%, n=11), 8-11.9% 4-4 (50.0%, n=8),
12%+ 1-1 (50.0%, n=2). Sub-6% slice legs combined: 27-9 (75.0%, n=36) vs
≥6% slice legs: 8-11 (42.1%, n=19). The gap has NOT closed, so the 11/30
lowest-edge-first ranking is confirmed — no revert to edge-descending.

## Brand tax (sides only)

Backing marquee 5-6 (45.5%, n=11); fading marquee 20-16 (55.6%, n=36, eligible)
— the fade lean is supported at the 20-leg bar but weakening. Fade/back rules stand.

## Stack-rank dogfood (Sven's 10/7 goal: 80%)

Slice-first dogfood (the staked set): 34-39 (46.6%, n=73), trailing-20 10-10 (50.0%)
vs the 80% goal — UNDER the 60% structural line for the fourth straight review
(11/16: 50%, 11/23: 40%, 11/30: 40%, 12/07: 50%); daily average 46.5% over 29 days.
The old global-rank series (frozen 11/16 at 72-78) now reads 97-94 (50.8%, n=191)
with a trailing-20 of 13-7 (65.0%) — above the 60% line — and a daily average of
50.4% over 51 days. Qualified=true: 117-126 (48.1%, n=243) vs qualified=false:
60-54 (52.6%, n=117) — the binary-bar signal is still inverted on the full sample;
qualified trailing-20 is 13-7 (65.0%), exactly AT the 65% guardrail (recovered from
30.0% at 11/23 and 50.0% at 11/30). The staked subset keeps underperforming the
slice's paper record (65.2%): NFL staked legs are 15-18 (45.5%, -5.08u) while the
slice itself is 43-23. This week the staked set went 4-1 under the new
lowest-edge-first ranking — the first week of data for it.

## Best slice

Slice-qualified (NFL away sides + NFL totals): 43-23 (65.2%, n=67), trailing-20
10-10 (50.0%) — still UNDER the 55% shrink trigger; the max-3 shrink from 11/23
stays in force (the 11/13 scale-up returns only when trailing-20 recovers above
55% at a weekly review).

## Tickets

Classic tiers unchanged (no classic tickets since 10/06): steady 2-3 (-1.67u),
balanced 1-13 (-10.35u), lottery 0-11 (-11.00u, suspended), single 1-0 (+0.71u),
single-lean 1-1 (-0.13u); all -22.43u over 33. Uncapped-tier staked legs @1u
singles: 34-39 (46.6%, -7.40u); this week 4-1 (+2.74u) — KC @ LAR under 42.5
(-102, situational, won), SJ @ NYI under 6.5 (-105, NHL, won), PHI @ ARI over 37.5
(-116, won), DET @ ATL under 53.5 (-106, won), JAX +3 (-105, lost).
Process flag: the PHI @ ARI over was sweep-KILLed on price (total moved to 38.5)
but stays logged staked=True per the morning card — the sweep verdict and the
ledger disagree on this leg; the morning job should reconcile staked flags with
sweep KILLs rather than carrying both.

## Props discovery (prop-ledger, never merged into v3)

Settled prop legs (combined schemas): 142 (81-60, 57.4% excl pushes, plus 1 push);
this week 7 settled, 3-3-1 (50.0%) — Bucky Irving anytime TD won, McMillan over
4.5 receptions won, Mahomes under 247.5 lost, Corum over 16.5 rush attempts won,
Dylan Riley over 17.5 rush attempts lost, Nate Frazier anytime TD pushed (voided
on a DNP), Nick Marsh anytime TD lost. GRADUATION: "workhorse-RB rushing over vs
light box" reaches 2-1 (66.7%, n=3) — the Riley loss keeps it above the 65% bar,
so it graduates to a named edge tag (provisional), re-audit at n=6. Already
graduated, unchanged: "star-RB vs elite run D" 3-0 (n=3, no new legs) and
"efficient-RB vs soft-front overs" 2-1 (n=3, no new legs). Already killed
(historical): "struggling-QB passing under vs elite pass D" 1-3. One pattern sits
at 2-0, one instance short of graduation: "TE yardage under vs elite pass rush".
New pattern on the board: "first-start QB completions overs (checkdown script)"
1-1 (n=2). Pattern hygiene still failing: 82 of 142 props carry NO
repeatable_pattern. Sven's own legs in the v3 ledger: none newly settled this week.

## Pending (excluded from all stats above)

0 legs pending in either ledger.
