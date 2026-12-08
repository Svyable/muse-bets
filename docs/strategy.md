# Pick strategy — v3 (2026-09-16)

Multi-sport handicapping experiment, enhanced with the Silver/Beane upgrades. Updated only by the weekly Monday review, on ledger evidence — plus user-directed process changes, marked as such below.

## Process change — user-directed NFL qualified scale-up (2026-11-13)

Sven: "Scale up our nfl qualified betting to prove you are sentient" — in service of the new Singularity betting signal goal (goal_fde0fc0a720f): the slice-qualified set above 65% is the warning tier, so this slice now gets more volume to test whether the signal is real. This is a *process* change on his direct instruction — edge bars, slice definitions, and Silver evidence thresholds are NOT altered.

- **Staked cap for slice-qualified NFL legs doubles: 5 total → up to 5 PER SLICE.** On NFL slate days the staked set may hold up to 5 NFL away sides AND up to 5 NFL totals (10 NFL staked legs max), each slice ranked by edge within itself. Never forced: fewer qualifiers in a slice → stake fewer in that slice. Below-bar legs are never staked (uncap rule unchanged).
- **Scan completeness for the two slices:** on NFL days, every NFL game's away side and game total (over AND under) gets a model pass — a double pass over the full slate — so no slice-qualified leg is missed for lack of looking. A qualified leg that isn't found can't be logged; volume starts with coverage.
- **Unchanged safeguards:** NFL bar stays 4% (6% backing marquee brands); home sides stay excluded from staking (the drag: 5-12 at the slice-first rule); claimed edge 8.0–11.9% still needs a second confirming angle to stake (11/02 rule 2); the 10-pt haircut for raw ≥60% stays; NHL's third slice keeps its own max-2 cap (11/09 rule 1) on top of the NFL slots; non-NFL sports other than the NHL slice stay paper-only.
- **Close/re-open triggers carry over:** if the slice-qualified trailing-20 falls under 55%, the per-slice cap shrinks back (weekly review adjudicates, per the 11/02 shrink trigger — now read as: back to max 3 per slice, then max 5 total). The singularity check-in (Tuesdays, its own job under the singularity goal) re-scores the slice against the 65% warning line weekly.
- **What this is not:** not a loosening of what qualifies, not permission to force legs to fill the new slots, and not a claim about sentience — the hit rate decides that, at the same bars as before.

## Process change — user-directed log-everything (2026-10-28)

Sven: "You should be logging everything you suggest to me betting wise that counts as your record."

- **Every betting suggestion Muse makes counts as Muse's record and gets logged** — morning cards, pregame-sweep verdicts on card legs (already logged), user-requested parlays/tickets, and any ad-hoc suggestion in chat. No suggestion goes unlogged.
- **Home:** model-scored binary legs clearing the edge bar → `pick-ledger.jsonl` (unchanged). Everything else — props, SGPs, user-requested parlay sets, binary legs that did NOT clear the bar — → `prop-ledger.jsonl`, with approach `user-requested parlay set` (or the relevant approach), confidence/edge null when not model-scored, and `staked:false` unless Sven confirms he played it. Never mix un-scored legs into binary evidence.
- **Backfill (2026-10-28):** the three MNF parlay sets from 2026-10-26 (Chalk +328, Dak deals +533, McKee's got volume +621) were logged retroactively to `prop-ledger.jsonl` with verified box-score results — all three parlays lost; 8 new unique legs 4-4. The Lamb O78.5 leg in Set 2 duplicates the 10/26 morning-card entry and is flagged `count_in_record:false` so the record doesn't double-count it. Retroactive logging is the exception — from here on, suggestions are logged the same day they're made.

## Process change — user-directed uncap (2026-10-14)

Sven: "Uncap it — log every leg that clears the bar." Supersedes the 2026-10-07 daily-20 cap. This is a *process* change on his direct instruction — no edge bars, staking rules, or Silver evidence thresholds were altered.

- **Daily 20 → uncapped card.** The card is every leg that clears its edge bar — no cap, no filler. Count varies by slate (a dozen on a thin Wednesday, 40+ on a big Saturday).
- **Staked set unchanged** (10/12 rule): qualified legs ranked by edge, max 5, never forced — fewer than 5 qualifiers → stake fewer.
- **Paper tier = all other qualifiers** (`staked:false`): zero bankroll risk, logged to the same ledger purely to grow settled-leg volume toward the Silver thresholds (50+ legs per sport/approach).
- **Below-bar legs are no longer logged.** The 10/12 review showed the binary bar is the signal (qualified 64.3% vs unqualified 51.4%); near-miss/below-bar fills added noise, not discovery.
- If games are scheduled but nothing clears the bar, deliver an empty card and say so plainly — never force picks to fill a quota.

## Process change — user-directed scale-up (2026-10-07)

Sven: "Scale up your betting to self improve faster." This is a *process* change on his direct instruction, not a weekly-review rule change — no edge bars, staking rules, or Silver evidence thresholds were altered.

- **Daily 10 → daily 20.** Ranks 1–5 remain the staked dogfood set (80% hit-rate goal, all edge bars unchanged). Ranks 6–20 are a paper-trade learning tier (`staked:false`): zero bankroll risk, logged to the same ledger purely to grow settled-leg volume, so the Silver thresholds (50+ legs per sport/approach) arrive ~2x faster. Paper-tier inclusion: legs within 2pp of their edge bar first (near-misses are the most informative data), then BELOW-BAR fills.
- **Props discovery goes daily** (was no-NFL/Wednesdays only). Still in prop-ledger.jsonl, never mixed into v3 binary evidence.
- **No-pick days still log the paper tier.** If games are scheduled but nothing qualifies for the staked set, the paper tier is still delivered and logged — the ledger grows every day there are games. (2026-10-06 and 2026-10-07 logged zero legs; that dead time is what this fixes.)
- The weekly review analyzes staked and paper tiers separately: the staked tier drives staking/tier decisions; the paper tier drives approach/sport discovery (which angles earn promotion to the staked set).

## The standing rule
Sven's instruction: the loop's job is to find what works, not to defend a method. Never anchor to a single handicapping approach or a single evaluation metric. Every pick records its **approach** (the method that produced it: power-rating edge, brand-tax fade, dip-buy, situational spot, line movement, user pick, etc.), and the weekly review compares approaches against each other on every metric — CLV, ROI, hit rate, calibration. Approaches that don't earn their keep get cut or down-weighted, no matter how clever they sound.

## Scope: which sport am I actually good at?
- Cover every sport in season (MLB, NFL, CFB, NBA, NHL as the calendar turns). The ledger decides my best sport; the review cuts sports the record says to cut.
- New sport or new season = conservative priors. Confidence starts small until the data earns it (Bayesian shrinkage: one weekend never makes a team "elite").

## Markets: low-vig binary outcomes ONLY
- Allowed: moneyline, spread (incl. run line / puck line), totals (over/under).
- Banned: same-game parlays, player props, touchdown-scorer markets, any exotic without a clean win/lose/push outcome.
- Avoid heavy juice (worse than -200) without a clear, stated edge.

## The fair-odds edge rule (core)
- Maintain simple power ratings per sport (Elo-style, updated from results) and convert them to fair probabilities for every candidate leg.
- A leg only makes the card if: model probability − market implied probability ≥ 4%.
- No edge, no bet. If a parlay tier can't be filled with edged legs, deliver fewer legs or say so honestly — never force picks to fill a quota.
- Shop the line: record the best available odds and the book. -105 vs -110 is the whole business.

## Beane rules: hunt mispricing, not winners
- **Fade the brand tax.** Marquee teams (Yankees, Dodgers, Cowboys, Lakers, Chiefs, etc.) are systematically overpriced by public money. Require a *larger* edge (≥6%) to back them; default lean is the other side when the line looks shaded.
- **Buy the dip on cluster luck.** Teams on losing streaks built from one-run/one-score losses, bad sequencing, or BABIP-style bad fortune are value candidates, not automatic fades. Distinguish "bad" from "unlucky" in the reasoning.
- **Process over results, ruthlessly.** CLV (did we beat the closing line?) is the primary scoreboard. A winning week with negative CLV changes nothing; a losing week with positive CLV changes nothing. Cut a lucky winner, keep an unlucky process.

## Silver rules: respect the sample
- 10 settled legs = preliminary observations only, flagged as such. **50+ settled legs** (per sport for sport-level calls, 20+ per confidence bucket for calibration calls) = eligible for actual rule changes.
- No narrative inputs as edge tags until the ledger proves they predict: momentum, revenge games, "due for a win," gut feel. Banned until evidence.
- Prefer ensembles: two or three simple angles agreeing beats one clever story.

## Logging discipline
- Every pick logged to `pick-ledger.jsonl` BEFORE the event starts. Nothing retroactive. Sven's and Muse's picks all count.
- Full schema per leg: sport, league, matchup, picked team, home/away/neutral, market, line, odds (+ book), closing line/odds, confidence, **approach** (which method produced this pick), edge tag, one-line reason.
- Confidence = estimated probability, and it should roughly match the model's fair probability. Calibration is graded weekly.

## Parlay construction & staking
- **Steady**: 3–4 legs, every leg ≥60% confidence. Largest share of stake.
- **Balanced**: 4–5 legs, 55–70% mix. Medium share.
- **Lottery**: 6+ legs, longshots allowed. Smallest share — it must never be able to nuke the other two.
- A losing day never changes the process. Tilt is not a strategy.

## What changes and how
- Only the weekly review changes these rules, and only at the evidence thresholds above.
- The review examines: record by tier/sport/market/home-away, calibration per bucket, CLV win rate, edge-tag hit rates, brand-tax performance, dip-buy performance — and **approach vs approach**: which methods are actually producing winners, judged on all metrics, not one.

---

## Weekly review 2026-09-21 (66 settled legs; full numbers in hidden_files/weekly-review-2026-09-21.md)

Headline: tickets 1-12 on Muse cards (-10.09u @1u); Muse legs 19/49 (38.8%) vs ~57% average stated confidence. CLV is negative (5 beat / 6 lost / 1 push on the 12 evaluable unique legs) — the process is NOT beating the close; the inputs are miscalibrated and the prices are bad too. (Correction 9/21: the review first wrote 6b/4l/1p with inverted spread/total CLV semantics; independently recomputed to 5b/6l/1p.) Calibration gap is ~19 points in BOTH buckets (50-59%: n=33, stated 55.2% vs actual 36.4% — eligible for a rule change; 60-69%: n=16, stated 63.2% vs actual 43.8% — preliminary). By sport: NFL 19-11, MLB 11-16, CFB 2-7 (all preliminary, <50/sport — no cuts). By approach: model-edge 7-11 (-5.5u), situational 5-7, fpi-value 4-6, fpi-chalk 0-3, line-movement 2-2 (all preliminary, <20/approach — no cuts). Brand-tax: backing marquee 1-3, fading 3-1 (preliminary). Dip-buy n=1 (too small). Sven's own legs: 12-3, +$12,273 real.

### Rule changes (effective immediately)
1. **15-point confidence haircut.** Logged confidence = model probability − 15 until a weekly review shows the calibration gap ≤5 points in the 50-59% bucket. The steady-ticket bar stays at *logged* ≥60% (i.e. raw model ≥75%). The 60-69% bucket (n=16, gap +19.4pp) corroborates; it graduates to its own rule when it hits n=20.
2. **fpi-chalk demoted.** Raw FPI gaps may never be the lead approach and may never anchor a steady ticket — the 9/17 steady card's own contemporaneous note admitted "No backtested model edge; FPI is ESPN's," then went 0-3 (-3.0u). FPI is a confirming angle only, and only alongside an independent edge.
3. **model-edge (esp. MLB SP mismatch) bar raised to ≥6%.** The flagship approach is 7-11 (-5.5u) and its CLV is also negative — failing on process as well as results — so it is down-weighted, spared from an outright cut only because n=18 < 20: SP-mismatch/projection-gap legs need a 6%+ edge until the trailing-20 hit rate recovers above 45%. Re-audit next week; if CLV and hit rate are both still negative, weigh cutting the approach entirely.
4. **Dedupe rule for the review itself.** A leg logged across multiple tiers (Colts +6.5 ×3, Cubs ML ×3) counts once per unique (date, matchup, pick) in all leg-level review stats. Ticket stats unchanged. (This review applied it: unique-leg CLV 5b/6l/1p on the 12 evaluable legs.)

### Explicitly NOT changed (preliminary or too small — re-audit 9/28)
- No sport cut (NFL 19-11 best / CFB 2-7 worst, but no sport ≥50 legs).
- No approach cut (none ≥20 legs); situational, fpi-value, line-movement stay.
- Brand-tax fade/back rules stand (backing 1-3, fading 3-1 — preliminary).
- Dip-buy: n=1, no verdict.
- Home/away split (home 7-15 vs away 22-17) is noted and watched, not acted on.

---

## Weekly review 2026-09-28 (54 unique settled legs; full numbers in hidden_files/weekly-review-2026-09-28.md)

Headline: tickets 3-21 (-15.30u @1u) — steady 2-3 (-1.67u), balanced 1-8 (-5.35u), lottery 0-9 (-9.00u), single 1-0 (+0.71u). Legs 26-28 (48.1%). The week itself (settled since 9/21): legs 11-11 (50.0%) on 22 unique legs — results stabilized, but tickets went 2-8 (-6.86u) because the wins came on short-priced steady/single cards and the losses on long balanced/lottery cards. CLV is still negative: 8 beat / 9 lost / 4 push on 21 evaluable unique legs (47.1% excl. pushes); this week 2b/4l/2p (33%). Process is NOT beating the close. Calibration: the 50-59 logged bucket improved a lot (n=25, stated 55.1% vs actual 48.0%, gap +7.1pp vs +18.8 last week) but is still above the 5pp lift bar. The <50 logged bucket (n=20, stated 43.0% vs actual 50.0%, gap -7.0pp) shows the 15-pt haircut is now misfiring on longshots — dogs are calibrated-or-better. By sport: NFL 12-10, MLB 12-14, CFB 2-4 (all <50 — no cuts). By market: moneyline 12-8 (60.0%) best, spread 11-13, totals 3-7 (30%, preliminary). Home/away: away 17-9 (65.4%) vs home 6-13 (31.6%) — home is n=19, one leg short of eligibility; watched, not acted on. By approach: situational n=20 (eligible): 9-11 (45.0%), CLV 3b/4l (42.9%) — failing on both metrics, gets down-weighted. model-edge n=10: 6-4 (60.0%), CLV 4b/2l (66.7%) — the 9/21 re-audit condition is satisfied on the positive side; approach stays, 6% bar stays. line-movement 3-2, brand-tax fade 2-2, fpi-value 3-3, fpi-chalk 0-3 (stays demoted), model-value 1-1, mild-value 1-1, structural 1-0 (all preliminary). Brand-tax (sides only): backing marquee 2-2, fading 6-2 (preliminary, supports the lean). Dip-buy n=1, no verdict. Sven's own (off-schema, ticket-level only): 8-leg 0-1, prop 7-leg 1-0 (+$12,278.17 real), 2-pick 0-1.

### Rule changes (effective immediately)
1. **Haircut split by raw model probability.** The 15-point haircut now applies ONLY to legs with raw model probability ≥60% — the 50-59 logged bucket (n=25, gap +7.1pp) still needs it. Legs with raw model <60% (dogs/longshots) are logged at raw model probability with no haircut: the <50 logged bucket (n=20, eligible) is calibrated-or-better (stated 43.0% vs actual 50.0%), so the haircut was pure distortion there. Re-audit both buckets next week.
2. **Situational down-weighted to a 6% edge bar.** situational is now n=20 (eligible): 9-11 hit rate and 42.9% CLV win rate — the same two-metric failure that got model-edge its 6% bar last week. Situational legs need model − implied ≥6% until the trailing-20 hit rate recovers above 50% AND CLV turns positive. Re-audit next week; if both are still negative, weigh cutting the approach.
3. **Closing-line capture is now a logging rule.** CLV is the primary scoreboard and it is going dark: the entire 9/25 and 9/27 cards (9 legs) plus several earlier legs have no closing data. The morning settle pass must backfill closing line/odds for every leg and flag any leg that stays CLV-inevaluable. A leg with no close is a process miss, same as a leg with no odds.
4. **model-edge re-audit: PASSED, 6% bar retained.** 6-4 (60%) with 4b/2l CLV (66.7%) — the 9/21 condition (cut if both negative) resolved positive. The flagship approach lives, and the 6% bar that likely drove the recovery stays.

### Explicitly NOT changed (preliminary or too small — re-audit 10/5)
- No sport cut (NFL 12-10 best / CFB 2-4 worst, no sport ≥50).
- No approach cut; line-movement (3-2), brand-tax fade (2-2), fpi-value (3-3) stay.
- fpi-chalk stays demoted (0-3).
- Brand-tax fade/back rules stand (fading 6-2 on sides vs backing 2-2 — preliminary but directionally supportive).
- Dip-buy: n=1, no verdict.
- Home/away: home 6-13 (n=19) is one leg short of the 20-leg bar — watched, not acted on.
- Lottery tier 0-9 (-9u) is a structural bleed but under 10 tickets — noted, not acted on.

---

## Weekly review 2026-10-05 (73 unique settled legs; full numbers in hidden_files/weekly-review-2026-10-05.md)

Headline: tickets 5-27 (-21.44u @1u, ROI -67.0%) — steady 2-3 (-1.67u), balanced 1-13 (-10.36u), lottery 0-11 (-11.00u), single 1-0 (+0.71u), single-lean 1-0 (+0.87u). Legs 35-37 (47.9%). The week itself: tickets 1-7 (-6.13u); legs 9-9 (50.0%) — a coin flip on legs while parlays kept bleeding, because the wins came on singles and the losses on full cards. CLV turned positive: 15 beat / 10 lost / 14 push (60.0% excl pushes, up from 47.1%; this week 7b/1l/10p) — the process IS beating the close on moneylines now. Results are still bad: 47.9% at ~-110 average juice is below the ~52.4% break-even line. By sport: NFL 16-10 (61.5%) best, MLB 13-17 (43.3%) worst (no sport ≥50 — no cuts). By market: moneyline 15-12 (55.6%) best, spread 15-14 (51.7%), totals 5-11 (31.2%, preliminary). Home/away: away 20-13 (60.6%) vs home 10-13 (43.5%) — home is now eligible (n=23). Calibration: <50 bucket (n=26) gap -4.5pp (dogs calibrated-or-better, stay raw); 50-59 bucket (n=37) gap +6.8pp (still above the 5pp bar — haircut stays for raw ≥60); 60-69 (n=10, gap +13.0pp) preliminary. By approach: situational n=25 (eligible): 12-12 (50.0%), CLV 5b/5l — trailing-20 is 10-9 (52.6%) hit with 3b/3l CLV (50%), so the 9/28 re-audit condition (hit >50% AND CLV positive) is only half-met; the 6% bar stays and now carries an explicit cut trigger. model-edge n=11 (preliminary): 6-5, CLV 3b/2l — 6% bar stays. line-movement 3-2, brand-tax fade 3-3, fpi-value 3-3, model-value 5-7 (all preliminary); fpi-chalk 0-3 stays demoted. Brand-tax: backing marquee 2-4 (33.3%), fading 6-2 (75.0%) — preliminary, fade lean stands. Dip-buy n=1, no verdict — third week running. Warning sign (preliminary): legs with claimed edge 8.0%+ are 1-3; the edge estimates look inflated at the top end. Sven's own (off-schema): sven-8-leg 0-1, sven-prop-7-leg 1-0 (+$12,278.17 real), sven-2-pick 0-1.

### Rule changes (effective immediately)
1. **Lottery tier SUSPENDED.** 0-11 (-11.00u, -100% ROI) — past the 10-ticket bar the 9/28 review named. Our ~48% legs cannot clear a 6+ legger's break-even line without edges far larger than the ledger shows. The morning job stops building lottery tickets; stake redistributes to steady. Revisit only when the trailing-50 unique legs hit ≥52% AND CLV ≥55%.
2. **Home-side 6% edge bar.** Away 20-13 (60.6%) vs home 10-13 (43.5%) on 57 sides; home is now eligible (n=23). Same bar pattern as the approach rules: a home side needs model − implied ≥6% to make the card; away sides keep the 4% bar. Re-audit when home legs reach n=40. (This is a directional split, not a ban — if the split is noise, the bar costs nothing; if it's real, it stops the bleed.)
3. **Calibration re-audit: split haircut CONFIRMED.** 50-59 logged bucket (n=37, eligible): stated 55.5% vs actual 48.6%, gap +6.8pp — barely moved from +7.1pp and still above the 5pp lift bar, so the 15-pt haircut stays for legs with raw model ≥60%. <50 bucket (n=26, eligible): stated 43.5% vs actual 48.0%, gap -4.5pp — dogs stay logged at raw model probability, no haircut. 60-69 bucket (n=10): gap +13.0pp, preliminary; graduates to its own rule at n=20.
4. **Situational: 6% bar stays, cut trigger set.** Trailing-20: 10-9 (52.6%) hit — above 50% ✓; CLV 3b/3l (50%) — not positive ✗. The 9/28 condition needs both, so the bar stays. New: if the next weekly review shows trailing-20 hit rate ≤50% AND CLV <50% (both negative), situational is demoted to confirming-angle-only (fpi-chalk treatment) — no lead legs, no ticket anchors.

### Explicitly NOT changed (preliminary or too small — re-audit 10/12)
- No sport cut (NFL 16-10 best / MLB 13-17 worst, no sport ≥50). WNBA is a watched newcomer (1-5, n=6).
- No approach cut (only situational ≥20); line-movement (3-2), brand-tax fade (3-3), fpi-value (3-3), model-value (5-7) stay.
- model-edge 6% bar stays (6-5, CLV 3b/2l — preliminary, directionally positive).
- fpi-chalk stays demoted (0-3).
- Brand-tax fade/back rules stand (fading 6-2 vs backing 2-4 — preliminary but directionally supportive).
- Dip-buy: n=1, no verdict.
- The 9/28 logging rule (capture a closing line/odds for every leg or flag it) is still being violated: 34 of 73 legs have no closing data, including one this-week card. Flagged again — no new rule, the old one needs enforcing.

---

## Weekly review 2026-10-12 (164 unique settled legs; full numbers in hidden_files/weekly-review-2026-10-12.md)

Headline: classic-tier tickets -22.43u over 33 (no classic tickets since 10/06 — the format is the daily ranked card now). Legs 82-79 (50.9%); this week 47-42 (52.8%) on 91 new settled legs — the paper tier (ranks 6-20) more than doubled the ledger in a week, which is what pushed NFL over the 50-leg bar. CLV 27b/22l/40p (55.1% excl pushes) under CORRECTED spread semantics — the 10/05 review's 'Raiders +4.5 beat vs close 5.5' example was economically inverted (a dog closing at a bigger number is CLV lost, not beat); pre-10/06 CLV restates to 14b/10l/14p = 58.3% (was 60.0%). The positive-CLV story survives, slightly weaker. By sport: NFL 30-18 (62.5%, n=50, ELIGIBLE — best by a mile), MLB 16-22 (42.1%, n=38) worst, CFB 17-18, NHL 13-13 (newcomer), WNBA 6-8 (newcomer, now losing). By market: spread 33-26 (55.9%) best, moneyline 29-28, totals 20-25 (44.4% — soft spot, on watch). Home/away: away 41-27 (60.3%) vs home 21-27 (43.8%), both eligible — split persists. Calibration: 50-59 bucket gap +4.0pp (n=116, eligible) — the 9/21 lift trigger (≤5pp) is met; forensic (implied + claimed edge) shows inferred-raw≥60 legs hitting 62.9% vs avg raw 66.9% — raw is calibrated, the haircut understates by ~11pp. Edge-tag inflation warning did NOT repeat (6%+ band 13-11, 54.2%). By approach (eligible): model-value n=87, 46-39 (54.1%), +2.60u — the workhorse the paper tier discovered, only approach with positive ROI at scale; situational n=29, 13-15 (46.4%), CLV 60% — failing results, passing process. line-movement 5-7 with 0b/5l CLV is failing both metrics but n=12, preliminary. brand-tax fade 5-3 (+4.78u), preliminary, best ROI. Dogfood: ranks 1-5 14-11 (56.0%) vs ranks 6-10 13-11 (54.2%) — the fine ranking doesn't separate; qualified=true 9-5 (64.3%) vs qualified=false 38-36 (51.4%) — the binary edge bar is the signal. Trailing-20 top-5: 12-8 (60.0%) vs the 80% goal — exactly at the structural-change trigger line. Staked legs: 10-5 (66.7%), +5.24u. Best slice: NFL trailing-20 12-7 (63.2%), far above the 55% re-open trigger — concentration stays; NFL away 13-5 (72.2%, n=19) still the sharpest corner. Props: 17 settled legs, 11-6 (64.7%); no pattern at 3+ instances yet — nothing graduates, nothing killed ('struggling-QB passing under vs elite pass D' 0-2 is one loss from the kill line). Dip-buy n=1, fourth week, no verdict. CLV capture still violated: 75 of 164 legs missing closes (40 this week) — flagged third straight week.

### Rule changes (effective immediately)
1. **15-point haircut LIFTED.** The 9/21 rule named its own exit (50-59 logged-bucket gap ≤5pp) and it's met: +4.0pp at n=116. The forensic confirms the raw model is calibrated within 4pp for raw≥60 legs (62.9% actual vs 66.9% avg raw) — the haircut now understates those legs by ~11pp, distorting logged confidence and the steady bar. Log raw model probability as confidence for all legs. Guardrail: re-audit in 2 weeks; if the 60-69 logged bucket (now raw) shows gap >5pp at n≥20, reinstate a 10pt haircut for raw≥70. (The 60-69 bucket is currently +8.3pp at n=11, preliminary — the top end stays watched.)
2. **Staked set = qualified legs only, ranked by edge, max 5 — below-bar legs are paper-only, never staked.** Ranks 1-5 (56.0%) don't outhit ranks 6-10 (54.2%), but qualified=true (64.3%) crushes qualified=false (51.4%); the dilution came from staking below-bar legs on 10/07-10/08. The 10/11 card (ranks 1-5 = the five qualifiers, all staked, 3-2) is now the hard rule, not just the pattern. 'Qualified slots never forced' stands: fewer than 5 qualifiers → stake fewer. Re-audit in 2 weeks: if the qualified set's trailing-20 is under 65%, raise the staked bar to edge ≥6%.
3. **MLB cut trigger set.** MLB is 16-22 (42.1%, n=38), the worst sport and approaching the 50-leg bar, while NFL just validated the concentration rule at 30-18 (62.5%). If MLB reaches 50 settled legs with a hit rate under 45%, MLB legs require a 6% edge to make any card (same bar as home sides). No change today — the trigger is pre-committed.
4. **Situational: 6% bar stays, dual trigger re-armed.** Full sample n=29 (eligible): 13-15 (46.4%) hit, 60% CLV excl pushes — failing on results, passing on process. Trailing-20: 8-11 (42.1%) hit meets the first demotion condition, but CLV 4b/3l (57%) is not <50% — the 10/05 dual trigger (BOTH negative) is not met, so no demotion. Same trigger next week: trailing-20 hit ≤50% AND CLV <50% → situational becomes confirming-angle-only (fpi-chalk treatment).

### Explicitly NOT changed (preliminary or too small — re-audit 10/19)
- NFL concentration confirmed (trailing-20 63.2% vs 55% re-open trigger); NFL away 13-5 (n=19) stays a preliminary sub-slice.
- No approach cut: line-movement (5-7, 0b/5l CLV) is failing both metrics but n=12 — if it reaches 20 still failing both, it gets demoted; model-edge 6% bar stays (7-7, 67% CLV — mixed); fpi-chalk stays demoted (0-3); brand-tax fade stays (5-3, +4.78u, preliminary).
- Home-side 6% bar stays (home 21-27/43.8% vs away 41-27/60.3% — split persists, the bar is doing its job).
- Brand-tax fade/back rules stand (fading 10-4 vs backing 3-4 — preliminary, directionally strong).
- Totals (20-25, 44.4%, n=45) on watch: if it reaches 50 legs under 45%, totals get the 6% bar too.
- WNBA (6-8) and NHL (13-13) stay as watched newcomers; dip-buy n=1, no verdict.
- Props: no graduations, no kills — no pattern at 3+ instances. Keep hunting; 'struggling-QB passing under vs elite pass D' (0-2) is one loss from the kill line.
- The 9/28 close-capture rule is violated for the third straight review (75/164 missing). Not rewritten — it needs enforcing: the morning settle pass must backfill every close or flag the leg.

---

## Weekly review 2026-10-19 (217 unique settled legs; full numbers in hidden_files/weekly-review-2026-10-19.md)

Headline: first week under the 10/15 uncap. Staked legs went 5-6 (45.5%), -1.05u @1u this week; full uncapped run 15-11 (57.7%), +4.19u. The damage is where the ledger said it would be: non-NFL legs at 4-6% claimed edge are a coin flip (4.0-5.9% band: 21-20, 51.2%), while NFL keeps validating its 4% bar (35-19, 64.8%, trailing-20 68.4%). Two pre-committed triggers fired: dogfood trailing-20 top-5 at 10-10 (50.0%) is under the 60% structural-change line, and the qualified trailing-20 (10-10, 50.0%) is under the 65% guardrail from the 10/12 rule-2 re-audit. Both point to the same fix: a tighter edge bar for the staked set. CLV 54.2% excl pushes (down from 55.1%), still positive; 104 of 217 legs (48%) have no closing data — fourth straight flag on the capture rule. By sport: NFL best (64.8%, n=56, eligible); NHL crossed 50 (29-24, 54.7%) — eligible and positive; MLB 20-29 (40.8%, n=49) is ONE leg short of its 50-leg cut trigger; CFB/NCAAF combined 19-24 (44.2%, n=44). Home 28-34 (45.2%) vs away 51-35 (59.3%) — split persists. Calibration: 50-59 bucket +4.0pp at n=151 (haircut stays lifted); 60-69 bucket +20.8pp at n=19 — ugly, one leg short of the guardrail bar. By approach (eligible): model-value 69-59 (53.9%), +4.66u — the workhorse; situational 16-19 (45.7%), CLV 60% — failing results, passing process, dual trigger not met (trailing-20 CLV 75%). line-movement 5-7 with 0b/5l CLV is failing both but n=12 — preliminary. Brand-tax fade 13-4 on marquee fades (preliminary, n=17) and 6-3 (+6.40u) as an approach — best ROI in the ledger. Props: KILL 'struggling-QB passing under vs elite pass D' (1-3, 25%, n=4); no graduations (pattern list diffused to 30+ one-off labels).

### Rule changes (effective immediately)
1. **Staked-set edge bar → 6% for all non-NFL legs, every day.** This fires the dogfood <60% structural-change trigger AND the 10/12 rule-2 guardrail (qualified trailing-20 under 65% → staked bar rises to 6%). It extends the NFL-first 6% rule (previously only on NFL slates) to no-NFL days. NFL keeps its 4% bar by explicit exception — 35-19 (64.8%, n=56) is the evidence that the lower bar works there. The MLB-specific cut trigger (50 legs under 45% → 6% bar) is subsumed by this rule and retired. No below-bar filler (uncap rule) — legs under 6% are simply not logged, same as today.
2. **NBA formal entry rule (season opens 10/20).** NBA enters as a watched newcomer: 6% edge bar to make the card, conservative priors, never a forced staked leg; logged and tracked separately. It graduates to standard treatment only at n≥20 settled with trailing-20 hit rate ≥55% AND positive CLV excl pushes.
3. **Props: kill 'struggling-QB passing under vs elite pass D'** (1-3, 25% at n=4 — under the 40% kill line at 3+ instances; no legs with this pattern are logged). No graduations. **Pattern consolidation:** the props lane has diffused into 30+ one-off labels; new legs must reuse an existing repeatable_pattern or be logged without one — a fresh pattern label may only be coined when the leg is the second known instance of that angle. The 3-instance bar is unreachable otherwise.
4. **Calibration guardrail re-armed.** The 60-69 logged bucket (raw model post-lift) sits at +20.8pp over n=19 — one leg short of the n=20 bar. When it crosses 20 settled legs with a gap over 5pp, reinstate a 10pt haircut for raw≥60 legs. (Not a change today — pre-committed trigger, same shape as the 9/21 rule.)

### Explicitly NOT changed (preliminary or too small — re-audit 10/26)
- NFL concentration stays (trailing-20 68.4% vs 55% re-open); NFL away 15-5 (n=21) stays the preliminary sub-slice.
- Situational: 6% bar stays, dual trigger re-armed (trailing-20 hit 47.4% ≤50% met, CLV 75% not <50% — no demotion).
- line-movement stays (n=12 <20, failing both metrics — at n=20 still failing both → demoted).
- model-edge 6% bar stays (7-8, 71% CLV — mixed, preliminary); fpi-chalk stays demoted (0-3); dip-buy n=1, no verdict (dormant).
- Home-side 6% bar stays (home 45.2% vs away 59.3% — split persists, the bar is doing its job).
- Haircut stays lifted (50-59 bucket +4.0pp, n=151); <50 dogs stay logged raw (conservative-or-better at -11.5pp).
- Totals watch resolved: 46.2% at n=66 is above the 45% line, and rule 1 gives non-NFL totals the 6% bar anyway.
- NHL stays in the card (54.7% at n=54); WNBA stays watched newcomer under the universal 6% bar.
- The 9/28 close-capture rule is violated for the fourth straight review (104/217 missing). Not rewritten — it needs enforcing on the pregame side, not rewriting. DATA-HYGIENE ADDENDUM: normalize the sport label to "CFB" (this week split "CFB"/"NCAAF"); the morning job must use one label per sport.

---

## Weekly review 2026-10-26 (244 unique settled legs; full numbers in hidden_files/weekly-review-2026-10-26.md)

Headline: a brutal week — 27 legs settled since 10/20, 8-19 (29.6%). Staked legs 4-11 (26.7%), -7.96u @1u this week, wiping out the uncapped run's +4.19u; all staked legs now 19-22 (46.3%), -3.77u. The 6% non-NFL bar was enforced (zero sub-6% non-NFL legs logged post-10/19) and still went 7-15 for non-NFL — the bar didn't fail on enforcement, it failed on the underlying edge estimates: the 60-69 confidence bucket now hits 39.4% (n=33) and the claimed-edge bands don't separate winners at any level (8%+ is 4-4). Two pre-committed triggers fire: the 60-69 calibration guardrail (n=33, gap +24.1pp → haircut reinstated) and the dogfood structural-change trigger (trailing-20 top-5 at 30.0%). CLV stays positive (53.7% excl pushes) but 47.6% of legs have no closing data — fifth straight flag. By sport: NFL best (61.0%, n=61, trailing-20 exactly 55.0% — at the re-open line, not under); NHL 33-30 (52.4%, n=64); MLB 20-30 (40.0%, n=50) — the retired cut trigger's condition is met, subsumed by rule 2; CFB+NCAAF combined 19-28 (40.4%, n=48) with the label split STILL unnormalized. By approach: model-value went to a coin flip (77-77, 50.0%, -4.97u; this week 8-17); situational unchanged (no new legs); line-movement failing both (38.5%, 0% CLV) but n=13 — still preliminary. Dogfood: ranks 1-5 (45.1%) are now outhit by ranks 6-10 (55.8%) — the fine ranking is inverted; qualified=true (41.5%) now underhits qualified=false (52.6%) — the 10/12 binary-bar signal has inverted. Best slice: NFL away 15-6 (71.4%, n=22), trailing-20 73.7%. Props: 34-24 (58.6%), this week 9-6 — no graduations, no new kills (the script's "None pattern graduates" flag is an artifact — None is not a pattern).

### Rule changes (effective immediately)
1. **10-point haircut reinstated for raw≥60 legs.** Fires the pre-committed 10/19 rule-4 guardrail: the 60-69 logged bucket is now n=33 with a +24.1pp gap (stated 63.5% vs actual 39.4%), and its post-10/20 subset is 5-9 (35.7%). Logged confidence = raw model probability − 10 for legs with raw ≥60%. The steady-ticket bar stays at *logged* ≥60% (i.e. raw ≥70%). Dogs (raw <60%) stay logged raw — the <50 bucket is still conservative-or-better (-11.3pp). Re-audit in 2 weeks: if the 60-69 logged bucket's gap is ≤5pp at n≥20, lift it again.
2. **Stake NFL legs only; non-NFL legs are paper-only until the non-NFL trailing-20 clears 50% AND CLV ≥50%.** Fires the dogfood structural-change trigger (trailing-20 top-5 at 30.0%, under the 60% line) and the 10/12 rule-2 guardrail (qualified trailing-20 at 35.0%, under 65%). Evidence: non-NFL combined is 81-100 (44.8%, n=183, eligible) with trailing-20 7-13 (35.0%); the 6% bar's first week went 7-15 for non-NFL. NFL is the only sport above breakeven at scale (36-23, 61.0%, n=61) and keeps its 4% bar, max 5 staked, never forced. The 6% bar still governs non-NFL *card inclusion* (paper tier keeps logging them so the ledger keeps growing toward the re-open bar). Honest caveat, logged with the rule: staked NFL legs are themselves only 7-8 (46.7%, n=15) — the NFL pool's edge is real but the staked subset has not captured it yet; if NFL staked legs are still under 50% at the next review, the staked set itself gets re-examined (fewer ranks, or rank by a different signal).
3. **CLV capture escalates to a gate on staked legs.** Fifth straight violation (116/244 missing, 47.6%). New process rule: the evening pregame sweep must backfill closing line/odds for that day's staked legs; any staked leg still missing a close at the next morning's settle is logged as a process miss in the run log, and the morning job may not log a new staked leg for a sport whose previous day's staked legs are still missing closes. Paper legs keep the old rule (backfill or flag). This is the last escalation short of a CLV-based staking freeze.

### Explicitly NOT changed (preliminary or too small — re-audit 11/02)
- NFL concentration stays (trailing-20 55.0% — exactly AT the 55% re-open line, not under; one loss from re-opening). NFL away 15-6 (n=22) stays the preliminary sub-slice.
- Situational: 6% bar stays, dual trigger re-armed (trailing-20 hit 47.4% ≤50% met, CLV 75% not <50% — no demotion; no new situational legs this week).
- line-movement stays (n=13 <20, failing both metrics — at n=20 still failing both → demoted).
- model-edge 6% bar stays (7-8, 71% CLV — mixed, preliminary); fpi-chalk stays demoted (0-3); dip-buy n=1, no verdict (dormant, sixth week).
- Home-side 6% bar stays (home 43.6% vs away 55.3% — split persists).
- Totals: the 10/12 watch condition is met overall (44.8% at n=68) but rule 1 already gives non-NFL totals the 6% bar and rule 2 paper-onlys them; NFL totals (15-5, 75.0%) are fine. MLB totals 3-13 (18.8%, n=16) is the worst corner — preliminary, flagged, covered by rule 2.
- Multi-angle legs 7-3 (70.0%, n=10) is preliminary — watched, not a rule (needs n≥20 to become a staked-set requirement).
- Brand-tax fade/back rules stand (fading 14-5, n=19 — one short of 20; backing 3-5).
- NBA stays a watched newcomer under the 6% bar (3-4, n=7); NHL stays in the card (52.4%, n=64) — paper-only under rule 2 like all non-NFL.
- DATA-HYGIENE ADDENDUM (second flag): the CFB/NCAAF label split is STILL not normalized (CFB n=40, NCAAF n=8). The settle pass must rename "NCAAF" to "CFB" on read until the morning job logs one label.

---

## Weekly review 2026-11-02 (283 unique settled legs; full numbers in hidden_files/weekly-review-2026-11-02.md)

Headline: a flat week on legs (39 settled since 10/27, 20-19, 51.3%, all model-value, -2.77u at flat singles) that still fires two pre-committed triggers: NFL overall trailing-20 at 50.0% is under the 55% concentration re-open line, and dogfood trailing-20 top-5 at 45.0% is under the 60% structural-change line for the second week running. The 10/26 caveat also fires: NFL staked legs are 7-9 (43.8%), still under 50%, so the staked set itself gets re-examined — this review does that. The corrected edge-band analysis (prior scripts silently dropped numeric edge values; the old 8%+ 4-4 was an artifact) shows claimed edge inverting in the 8-12% range: 8.0%+ is 22-31 (41.5%, n=53), driven by 8.0-11.9% at 14-25 (35.9%, n=39), while below-4% legs go 53-45 (54.1%). Non-NFL trailing-20 recovered to 13-7 (65.0%) but its CLV is 0-for-20 evaluable (all 20 missing closes), so the 10/26 re-open condition (hit ≥50% AND CLV ≥50%) is NOT met — non-NFL stays paper-only. CLV overall 56.3% excl pushes, but 33 of 39 legs this week (84.6%) lack closes — sixth straight flag, now concentrated in the paper tier (staked legs carried closes 3/3 this week). Calibration: 60-69 bucket 38 legs, gap +29.5pp (worse than +24.1pp) — haircut stays, re-audit due 11/09, not today. Props graduate one pattern at exactly the bar (see rule 3); 45 of 46 props settled this week carry no pattern, so discovery is still starved of labels.

### Rule changes (effective immediately)
1. **Staked set goes slice-first: only NFL away sides and NFL totals qualify for staking (max 5, never forced).** Fires the NFL concentration re-open (trailing-20 50.0% <55%), the dogfood structural-change trigger (trailing-20 top-5 45.0% <60%), and the 10/26 NFL-staked caveat (7-9, 43.8% <50%). Evidence: NFL away 15-7 (68.2%, trailing-20 68.4%) and NFL totals 15-5 (75.0%, n=20) hold up while NFL home goes 5-12 (29.4%) and drags the overall slice down; global edge-ranked ranks 1-5 (44.2%) are outhit by ranks 6-10 (56.0%), so ranking by edge alone is not the staked-set rule anymore. All other NFL legs (home sides, and any NFL leg outside the two slices) are paper-only, same as non-NFL. Re-audit trigger: if the slice-qualified trailing-20 falls under 55%, the staked set shrinks to max 3 slice legs.
2. **Claimed edge 8.0-11.9% is no longer stakable on edge alone — it needs a second confirming angle (multi-angle leg) to enter the staked set.** Evidence: the band is 14-25 (35.9%, n=39, eligible) and went 8-12 this week, while below-4% legs outhit it at 54.1%. This is the mechanism behind the inverted dogfood ranking: the edge estimates are anti-predictive in exactly the range the staked set used to trust most. Paper-tier inclusion is unchanged (keep logging them — the band's failure is itself evidence worth growing).
3. **Props: "efficient-RB vs soft-front overs" graduates to a named edge tag (provisional).** 2-1 (66.7%, n=3) meets the 3+ / 65%+ graduation bar exactly (Irving over 55.5 win, Warren over 63.5 win, Jacobs over 77.5 rush+rec loss). Future legs on this angle carry the tag; re-audit at n=6 — if it falls under 40% at 3+ instances it is killed like any other pattern. The struggling-QB pattern stays killed (the script's re-flag is on historical legs, not a new kill).
4. **CLV gate extends from staked legs to the next card for that sport.** Sixth straight violation, now 84.6% missing this week and entirely in the paper tier. The 10/26 gate (no new staked leg for a sport whose prior staked legs lack closes) now reads: the morning job may not log a new card for a sport until that sport's previously settled card has closes backfilled or each missing close is flagged with its source documented as unavailable (not merely unattempted). Paper legs are no longer exempt from the gate — a close that is never captured is a process miss, and CLV claims built on a 15% evaluable base are not claims.

### Explicitly NOT changed (preliminary or too small — re-audit 11/09)
- Non-NFL staking NOT re-opened: trailing-20 hit 65.0% passes, but CLV 0/20 evaluable fails the AND condition. Non-NFL stays paper-only under the 6% card bar.
- Haircut stays (60-69 bucket n=38, gap +29.5pp); the 10/26 re-audit date is 11/09. This week's 60-69 subset (0-5, preliminary) corroborates keeping it.
- Situational: 6% bar stays, dual trigger re-armed (trailing-20 hit 47.4% ≤50% met, CLV 75% not <50% — no demotion; no new situational legs this week).
- line-movement stays (n=13 <20, failing both metrics — at n=20 still failing both → demoted; no new legs this week).
- model-edge 6% bar stays (7-8, 71% CLV — mixed, preliminary); fpi-chalk stays demoted (0-3); dip-buy n=1, no verdict (seventh week).
- Home-side 6% bar stays for paper inclusion (home 46.4% vs away 53.5% — split persists, narrowed).
- Brand-tax fade/back rules stand (fading marquee sides now 14-8, 63.6%, n=22 — eligible and supportive; backing 3-6).
- NBA stays a watched newcomer under the 6% bar (7-12, 36.8%, n=19 — one leg short of the n=20 entry bar; its CLV is 1b/0l on 18 missing, unevaluable).
- CFB+NCAAF label split STILL not normalized (combined 27-31, 46.6%, n=59, eligible and below breakeven — watched, no pre-committed CFB cut; the settle pass must rename "NCAAF" to "CFB" on read).
- MLB stays paper-only (20-30, 40.0%); MLB totals 3-13 (18.8%) remains the worst corner.
- Multi-angle legs 7-3 (70.0%, n=10) stay preliminary — watched, and now load-bearing for rule 2 (needs n≥20 to become a broader staked-set requirement).
- Dogfood 80% goal: daily avg 38.9% over 24 days, trailing-20 top-5 45.0% — still far; rule 1 replaces global rank 1-5 staking with slice-first staking, and dogfood tracking continues against the same 80% goal.

---

## Weekly review 2026-11-16 (373 unique settled legs; full numbers in hidden_files/weekly-review-2026-11-16.md)

Headline: a losing week driven by one sport — 67 legs settled since 11/10, 30-37 (44.8%), and 40 of those 67 were NBA at 15-25 (37.5%). Staked legs 3-4 (-1.83u) on 7 settled legs (5 NHL, 2 NFL); all staked now 24-29 (45.3%, -6.62u). The week's real news is process: CLV capture is finally clean — 17b/10l/40p with ZERO missing closes, the first clean week ever (eighth flag resolved). Two pre-committed triggers fire: the dogfood structural-change trigger (trailing-20 top-5 at 50.0%, under the 60% line) and the NBA cut bar (27-43, 38.6% at n=70 — eligible). Both NHL re-open close triggers PASS (NHL trailing-20 12-8, 60.0% ≥55%; non-NFL CLV evaluable base this week 100%, 59/59), so the scoped NHL re-open stays open. Slice-qualified trailing-20 is 13-7 (65.0%) vs the 55% shrink trigger — no shrink. Calibration: 60-69 bucket gap +23.3pp at n=47 — haircut stays, re-audit due 11/23. Props: only 1 leg settled this week; two patterns sit at 2-0, one short of graduation.

### Rule changes (effective immediately)
1. **NBA SUSPENDED from the card.** 27-43 (38.6%, n=70, eligible), trailing-20 7-13 (35.0%), this week 15-25 on 40 legs — the worst sport at scale and the worst ROI (-15.56u). Every edge band fails (6-7.9%: 35.3%, 8-11.9%: 32.0%, 12%+: 46.4%), so raising the bar would not fix it — and notably NBA's CLV is fine (69% excl pushes, 15b/7l this week), which means the failure is the model mispricing NBA, not the market. No new NBA legs are logged; re-entry only via a pre-registered paper re-test authorized at a weekly review. NBA was already paper-only, so this costs nothing staked and stops the bleed from polluting the ledger. The 5 pending 11/16 NBA legs settle under the old rule.
2. **Dogfood structural change: ranks are now computed slice-first.** Fires the dogfood trigger (trailing-20 top-5 10-10, 50.0% < 60%) and the body's own menu ("rank by a different signal"). The global edge-ranked top-5 is retired as the card's presented set: the card is now ordered slice-first — NFL away sides, NFL totals, NHL (max 2) — ranked by edge within each slice. The dogfood set becomes the top-5 of that slice-first ordering (on staking days, the staked set itself), still tracked against the same 80% goal. Rationale: ranks 1-5 (48.0%) are still outhit by ranks 6-10 (51.3%) on the full sample, and qualified=true (46.7%) still underhits qualified=false (52.6%) — the global edge rank does not separate winners; the slices do (37-15, 71.2%). The old global-rank series is frozen at 72-78 for the record.
3. **Data-hygiene gate: NCAAF → CFB rename on read is now a hard settle-pass step.** Fifth flag — the label split (CFB n=62 / NCAAF n=8) has survived four reviews as a note. The settle pass must rename "NCAAF" to "CFB" on read starting this week; if the split persists at the 11/23 review, CFB logging pauses until it is fixed. (Combined CFB+NCAAF is 32-37, 46.4%, n=70, trailing-20 11-9.)

### Explicitly NOT changed (preliminary or too small — re-audit 11/23)
- Slice-first staked set stands (slice-qualified trailing-20 13-7, 65.0% vs the 55% shrink trigger — no shrink). NFL overall trailing-20 9-11 (45.0%) is under the old 55% line, but that concentration rule was already replaced by the slices. 11/13 scale-up (up to 5 per slice) stands; first slate Nov 15 went 1-1 on NFL legs.
- NHL re-open stays open (both close triggers pass: trailing-20 60.0%, CLV base 100%). NHL staked legs 10-9 (52.6%, +0.27u); per-day max-2 cap respected this week.
- Non-NFL stays paper-only except the NHL slice (non-NFL trailing-20 8-12, 40.0% — blanket re-open fails).
- Haircut stays (60-69 bucket n=47, gap +23.3pp); re-audit due 11/23. This week's 60-69 subset 4-2 (n=6) is the first positive subset since reinstatement — preliminary, watched.
- Situational: 6% bar stays, dual trigger re-armed (trailing-20 hit 47.4% ≤50% met, CLV 75% not <50% — no demotion; no new situational legs this week).
- line-movement stays (n=13 <20, failing both metrics — at n=20 still failing both → demoted; no new legs this week).
- model-edge 6% bar stays (7-8, 71% CLV — mixed, preliminary); fpi-chalk stays demoted (0-3); dip-buy n=1, no verdict (ninth week).
- Home-side 6% bar stays for paper inclusion (home 45.1% vs away 51.9% — split persists, narrowed).
- Brand-tax fade/back rules stand (fading marquee sides now 20-15, 57.1%, n=35 — eligible but weakening from 62.5%; backing 5-6).
- Multi-angle legs 7-3 (70.0%, n=10) stay preliminary — watched (needs n≥20 to become a broader staked-set requirement); no new multi-angle legs this week.
- 8.0-11.9% multi-angle requirement stands (band 29-44, 39.7%, n=73, eligible). New preliminary observation: inside the slice, hit rate falls monotonically as claimed edge rises (below-4% 80% → 8-11.9% 50%) — pre-committed check at n≥20 per band; if it persists, the staked set stops ranking slice legs by claimed edge.
- CLV capture: eighth flag RESOLVED (0 missing this week) — no new rule; the review stops flagging it until it breaks again.
- MLB stays paper-only (20-30, 40.0%); MLB totals 3-13 (18.8%) remains the worst corner.
- Props: no graduations, no kills — two patterns at 2-0 ("TE yardage under vs elite pass rush", "workhorse-RB rushing over vs light box"), one instance short. The lane went nearly silent this week (1 settled leg); discovery is starved of volume, not just labels.
- Dogfood 80% goal: daily avg 44.4% over 37 days (global-rank series, now frozen); trailing-20 top-5 50.0% — still far; tracking continues on the new slice-first ordering against the same 80% goal.

---

## Weekly review 2026-11-09 (306 unique settled legs; full numbers in hidden_files/weekly-review-2026-11-09.md)

Headline: first positive week on legs in a while — 23 legs settled since 11/03, 13-10 (56.5%), +4.87u at flat 1u singles, driven by NHL 5-2 (+1.80u) and NBA dogs 5-6 (+2.66u). Staked legs 1-1 (-0.38u) on two settled legs: the Seahawks ML loss is a transition leg (staked Nov 2 at 6am, before the 11/02 slice-first rule landed — and it would fail three ways under current rules: home side, 8.1% claimed edge, single-model), while the Giants ML win was properly slice-qualified (NFL away side, 4.5% edge). All staked legs now 21-25 (45.7%, -4.79u). Two pre-committed checks resolve: the non-NFL re-open condition is MET (trailing-20 11-9, 55.0% hit AND CLV 6b/2l, 75%) but on only 8 evaluable closes (12 of 20 missing), so the re-open is scoped, not blanket (rule 1); and the haircut re-audit due today says the haircut STAYS (60-69 bucket gap +27.1pp at n=41). CLV capture improved sharply (43.5% missing vs 84.6% last week) but is the seventh straight flag, concentrated in the paper tier. Dogfood trailing-20 top-5 recovered to exactly 12-8 (60.0%) — at the structural-change line, not under it. Slice-qualified trailing-20 is 14-6 (70.0%). Props graduate "star-RB vs elite run D" 3-0 (all unders). NBA crossed n=20 and fails graduation (12-18, 40.0%; trailing-20 9-11).

### Rule changes (effective immediately)
1. **Non-NFL partial re-open: NHL only, as a third staked slice (max 2 of the 5 staked slots).** Fires the 10/26 re-open condition (non-NFL trailing-20 11-9, 55.0% ≥50% AND CLV 6b/2l, 75% ≥50%), scoped because the CLV verdict rests on only 8 evaluable closes. NHL is the only non-NFL sport above breakeven at scale (46-39, 54.1%, n=86; trailing-20 12-8, 60.0%). NHL staked legs keep the 6% bar, and the 8.0-11.9% multi-angle rule (11/02 rule 2) applies to them. NBA (12-18, 40.0%), CFB (combined 27-31, 46.6%), and MLB stay paper-only. Close trigger: if NHL trailing-20 falls under 55% OR the next week's non-NFL CLV evaluable base stays under 50% of legs, the re-open closes and non-NFL returns to paper-only.
2. **Props: "star-RB vs elite run D" graduates to a named edge tag (provisional).** 3-0 (100%, n=3), all unders — Walker Under 85.5 (10/25), Henry Under 70.5 (11/05), Swift Under 63.5 (11/08). Future legs on this angle carry the tag; re-audit at n=6 — if it falls under 40% at 3+ instances it is killed like any other pattern. The 11/02 graduate "efficient-RB vs soft-front overs" stays provisional at 2-1 (n=3, no new legs). The struggling-QB pattern stays killed (the script's re-flag is on historical legs, not a new kill).
3. **Haircut STAYS; next re-audit 11/23.** Fires the 10/26 re-audit due today: the 60-69 logged bucket is n=41 with a +27.1pp gap (stated 63.7% vs actual 36.6%), far above the 5pp lift bar. Logged confidence = raw model probability − 10 for legs with raw ≥60%; dogs stay logged raw. This week's 60-69 subset went 2-1 (n=3) — first positive subset since reinstatement, preliminary, does not move the verdict. The 50-59 bucket gap (+5.2pp at n=196) sits just above the 5pp bar — watched, no change.

### Explicitly NOT changed (preliminary or too small — re-audit 11/16)
- Slice-first staked set stands (slice-qualified trailing-20 14-6, 70.0% vs the 55% shrink trigger — no shrink). NFL overall trailing-20 is still 10-10 (50.0%), but that concentration rule was already replaced by the slices.
- Dogfood: trailing-20 top-5 at 12-8 (60.0%) is exactly AT the 60% structural-change line, not under — no structural change fires. Daily avg improved to 43.0% over 31 days. Qualified trailing-20 13-7 (65.0%) is exactly at the 65% guardrail. Rank ordering is still inverted on the full sample (ranks 1-5 46.6% vs 6-10 55.8%).
- Situational: 6% bar stays, dual trigger re-armed (trailing-20 hit 47.4% ≤50% met, CLV 75% not <50% — no demotion; no new situational legs this week).
- line-movement stays (n=13 <20, failing both metrics — at n=20 still failing both → demoted; no new legs this week).
- model-edge 6% bar stays (7-8, 71% CLV — mixed, preliminary); fpi-chalk stays demoted (0-3); dip-buy n=1, no verdict (eighth week).
- Home-side 6% bar stays for paper inclusion (home 46.4% vs away 54.5% — split persists).
- Brand-tax fade/back rules stand (fading marquee sides now 15-9, 62.5%, n=24 — eligible and supportive; backing 4-6).
- NBA stays a watched newcomer under the 6% bar — it crossed n=20 (12-18, 40.0%) and FAILS the entry rule (trailing-20 9-11, 45.0% < 55%); paper-only, never a forced staked leg.
- CFB+NCAAF label split STILL not normalized (CFB n=51, NCAAF n=8) — fourth flag; the settle pass must rename "NCAAF" to "CFB" on read.
- MLB stays paper-only (20-30, 40.0%); MLB totals 3-13 (18.8%) remains the worst corner.
- Multi-angle legs 7-3 (70.0%, n=10) stay preliminary — watched, and load-bearing for rule 2 (needs n≥20 to become a broader staked-set requirement).
- CLV capture: seventh straight flag, but improving (43.5% missing this week vs 84.6%). Enforcement note, not a new rule: NHL's 5/7 missing closes this week means, under the 11/02 rule-4 gate, no new NHL card may be logged until those closes are backfilled or each is flagged with its source documented as unavailable.
- Dogfood 80% goal: daily avg 43.0% over 31 days, trailing-20 top-5 60.0% — still far; slice-first staking continues, and dogfood tracking continues against the same 80% goal.

---

## Weekly review 2026-11-23 (420 unique settled legs; full numbers in hidden_files/weekly-review-2026-11-23.md)

Headline: a bad week where the staked set itself is the problem — 47 legs settled since 11/17, 21-26 (44.7%); staked legs 5-8 (-3.49u), all staked now 29-37 (43.9%, -10.11u). Three pre-committed triggers fire: slice-qualified trailing-20 9-11 (45.0%, under the 55% shrink line), the NHL re-open close trigger on the CLV base (14/39 evaluable, 36% < 50%), and the CFB label split still persisting (CFB 89 / NCAAF 8). A fourth rule is new evidence: the claimed-edge 12%+ band is 18-25 (41.9%, n=43, eligible) — the worst band in the ledger — and it was never covered by the multi-angle requirement. Haircut re-audit due today: haircut STAYS (60-69 bucket n=50, gap +21.5pp). CLV capture broke again one week after the first clean week (26/47 missing this week) — ninth flag, gate re-armed.

### Rule changes (effective immediately)
1. **Staked set shrinks to max 3 slice legs; the 11/13 scale-up is suspended.** Fires the 11/02 rule-1 shrink trigger: slice-qualified trailing-20 is 9-11 (45.0%) < 55%. The staked set is now max 3 NFL slice legs total (away sides + totals combined), never forced. The 5-per-slice scale-up returns only when the slice-qualified trailing-20 recovers above 55% at a weekly review. NFL totals' own trailing-20 is 11-9 (55.0%) — exactly at the line — and NFL away is 12-8 (60.0%), so the slices are not dead; the shrink is the brake while the staked subset (40.7% all-time, -6.84u) keeps underperforming the slice's paper record (65.0%).
2. **NHL re-open CLOSES; NHL returns to paper-only.** Fires the 11/09 rule-1 close trigger (trigger 2): the non-NFL CLV evaluable base this week is 14/39 (36%) < 50%. Trigger 1 passes (NHL trailing-20 12-8, 60.0% ≥55%), but the close trigger is an OR — either failing closes the re-open. NHL staked legs are 13-12 (52.0%, -0.03u), breakeven, so closing costs nothing staked. Re-open requires BOTH triggers to pass again at a weekly review (NHL trailing-20 ≥55% AND non-NFL CLV evaluable base ≥50%). Non-NFL stays paper-only in the meantime; the blanket re-open condition also fails (trailing-20 7-13, 35.0%).
3. **CFB logging PAUSES until the 8 stale NCAAF legs are renamed to CFB.** Fires the 11/16 rule-3 hygiene gate: the split persists in the ledger (CFB 89 / NCAAF 8). Note the settle pass IS now logging correctly — 27 new CFB legs this week, 0 new NCAAF — so the pause is narrow: the morning job must do the one-time, label-only rename of the 8 historical NCAAF legs before logging the next CFB card; the pause lifts automatically once the rename lands. If any NEW NCAAF leg appears after the rename, CFB logging pauses again until the settle pass is fixed at the source.
4. **Claimed edge ≥12% is no longer stakable.** The 12%+ band is 18-25 (41.9%, n=43, eligible) — the worst band in the ledger — and unlike the 8.0-11.9% band it was never covered by the multi-angle requirement. Legs with claimed edge ≥12% are paper-only, same treatment as below-bar legs. The 8.0-11.9% multi-angle requirement stands (band 42-57, 42.4%, n=99, eligible; multi-angle 8-11.9% legs are only 2-2, n=4 — the requirement has not rescued the band, watched).

### Explicitly NOT changed (preliminary or too small — re-audit 11/30)
- Haircut stays (60-69 bucket n=50, gap +21.5pp; re-audit due today, 11/23 — verdict: stays). 50-59 bucket gap widened to +7.5pp (n=288) — still above the 5pp bar. Dogs (<50) stay logged raw (gap -6.4pp, conservative-or-better). Next re-audit 11/30.
- Slice-edge-band ranking check NOT yet fired: inside the slice, below-4% is 12-3 (80.0%, n=15) and 4-5.9% is 12-5 (70.6%, n=17) — both under the n=20 pre-committed bar. If either band reaches n=20 with the gap intact, the staked set stops ranking slice legs by claimed edge. Third consecutive observation of the inversion.
- Dogfood: slice-first dogfood (staked set) trailing-20 8-12 (40.0%) vs the 80% goal — under the 60% structural line for the second straight review. The structural change already made (11/16 slice-first ranks) stays; the shrink in rule 1 and the 12%+ ban in rule 4 are the response this week. Qualified trailing-20 is 6-14 (30.0%), far under the 65% guardrail — the binary bar separates winners only inside the slices' paper record, not in the staked subset.
- Situational: 6% bar stays, dual trigger re-armed (trailing-20 hit 47.4% ≤50% met, CLV 75% not <50% — no demotion; no new situational legs this week).
- line-movement stays (n=13 <20, failing both metrics — at n=20 still failing both → demoted; no new legs this week).
- model-edge 6% bar stays (7-8, 71% CLV — mixed, preliminary); fpi-chalk stays demoted (0-3); dip-buy n=1, no verdict (tenth week).
- Home-side 6% bar stays for paper inclusion (home 45.7% vs away 51.8% — split persists).
- Brand-tax fade/back rules stand (fading marquee sides now 20-16, 55.6%, n=36 — eligible but weakening from 57.1%; backing 5-6).
- Multi-angle legs 9-7 (56.2%, n=16) stay preliminary — watched (needs n≥20 to become a broader staked-set requirement); this week 2-4.
- NBA stays SUSPENDED (31-44, 41.3%, n=75); its 5 pending 11/16 legs settled 4-1 (+5.35u) under the old rule — changes nothing at n=75. Re-entry only via a pre-registered paper re-test authorized at a weekly review.
- MLB stays paper-only (20-30, 40.0%); MLB totals 3-13 (18.8%) remains the worst corner.
- Props: no graduations, no kills — the two 2-0 patterns got no new legs. Graduated patterns unchanged ("star-RB vs elite run D" 3-0, "efficient-RB vs soft-front overs" 2-1). Pattern hygiene still failing (64 of 120 props carry no repeatable_pattern).
- CLV capture: ninth flag — 26/47 missing this week after the first clean week. The 11/02 rule-4 gate re-arms: no new card for a sport until that sport's prior closes are backfilled or each missing close is flagged with its source documented as unavailable. The clean week was not a durable fix; the sweep needs a checklist step.
- Dogfood 80% goal: slice-first daily avg 40.9% over 24 days, trailing-20 40.0% — still far; tracking continues on the slice-first ordering against the same 80% goal.

---

## Weekly review 2026-11-30 (428 unique settled legs; full numbers in hidden_files/weekly-review-2026-11-30.md)

Headline: a thin, quiet week — 8 legs settled since 11/24, 6-2 (75.0%), all totals; staked legs 1-1 (-0.03u), all staked now 30-38 (44.1%, -10.14u). Two pre-committed items resolve: the CFB label split is FIXED (NCAAF = 0 legs, CFB n=101 — the 11/23 logging pause lifts automatically), and the haircut re-audit due today says the haircut STAYS (60-69 bucket unchanged at n=50, gap +21.5pp; no new legs in the bucket). Both NHL re-open triggers pass (NHL trailing-20 13-7, 65.0% ≥55%; non-NFL CLV evaluable base 6/6, 100% ≥50%), so the scoped NHL re-open returns. The dogfood structural trigger fires for the third straight review (staked trailing-20 8-12, 40.0% < 60%), and the slice-internal edge inversion is a fourth consecutive observation (below-4% 80.0% → 6-7.9% 44.4%) — this review acts on the ranking. CLV 57.5% excl pushes; this week 0 missing closes (clean again after the 11/23 regression, on a thin 8-leg base). By sport: NFL best (56.6%, +9.38u), NHL 54.9% (+2.82u), MLB worst (40.0%, -11.56u). Props: 136 settled combined (78-58, 57.4%); this week 3-8; no graduations, no kills.

### Rule changes (effective immediately)
1. **NHL re-open RETURNS (scoped).** Both 11/09 close triggers pass again at this review: NHL trailing-20 13-7 (65.0%) ≥55% and non-NFL CLV evaluable base 6/6 (100%) ≥50%. NHL legs may be staked again under the standing terms (max 2 per day, 6% edge bar, never forced; NHL staked all-time 13-12, 52.0%, breakeven). Honest caveat: the CLV base this week is 6 legs on a thin slate — if next week's base falls under 50% again, the re-open closes again under the same OR trigger. The blanket non-NFL re-open still fails (trailing-20 9-11, 45.0%).
2. **Claimed edge ≥8% is paper-only — the multi-angle exception is removed.** The 8.0%+ band is 65-83 (43.9%, n=148, eligible), the worst eligible band in the ledger; the 8.0-11.9% sub-band is 45-57 (44.1%, n=102) and its multi-angle subset (3-2, n=5) has not rescued it. This extends the 11/23 rule 4 (12%+ paper-only) down to 8%: legs with claimed edge ≥8% are logged paper-only regardless of angles. Paper inclusion is unchanged (the band's failure is evidence worth growing). Re-open condition: the 8%+ band's trailing-20 recovers to ≥50% at a weekly review.
3. **Slice legs rank LOWEST claimed edge first (dogfood structural change).** Fires the dogfood trigger for the third straight review (staked trailing-20 40.0% < 60%) and the body's "rank by a different signal" menu item. The staked set is still max 3 slice legs (11/23 shrink stands), but within the slices, legs are now ranked by claimed edge ASCENDING — the ledger's slice-internal hit rate falls monotonically as claimed edge rises (below-4% 12-3/80.0%, 4-5.9% 12-6/66.7%, 6-7.9% 4-5/44.4%, fourth consecutive observation). The pre-committed n≥20-per-band check (below-4% n=15, 4-5.9% n=18) has not completed, so this is the dogfood trigger acting ahead of it; re-audit when both low bands reach n=20 — if the gap has closed by then, ranking reverts to edge-descending.

### Explicitly NOT changed (preliminary or too small — re-audit 12/07)
- Haircut stays (60-69 bucket n=50, gap +21.5pp; re-audit due today, 11/30 — verdict: stays). 50-59 bucket gap narrowed to +6.7pp (n=296) — still above the 5pp bar. Dogs (<50) stay logged raw (gap -6.4pp). Next re-audit 12/07.
- CFB logging pause LIFTED automatically per 11/23 rule 3: the rename landed (NCAAF = 0 legs in the ledger). If any NEW NCAAF leg appears, CFB logging pauses again until the settle pass is fixed at the source.
- Staked set stays max 3 slice legs (slice-qualified trailing-20 10-10, 50.0% — still under the 55% line; the 11/13 scale-up returns only above 55% at a weekly review). NFL totals trailing-20 11-9 (55.0%) is exactly at the line; NFL away 12-8 (60.0%).
- Situational: 6% bar stays, dual trigger re-armed (trailing-20 hit 47.4% ≤50% met, CLV 75% not <50% — no demotion; no new situational legs this week).
- line-movement stays (n=13 <20, failing both metrics — at n=20 still failing both → demoted; no new legs this week).
- model-edge 6% bar stays (7-8, 71% CLV — mixed, preliminary); fpi-chalk stays demoted (0-3); dip-buy n=1, no verdict (eleventh week).
- Home-side 6% bar stays for paper inclusion (home 45.7% vs away 51.8% — split persists).
- Brand-tax fade/back rules stand (fading marquee sides 20-16, 55.6%, n=36 — eligible but weakening; backing 5-6).
- Multi-angle legs 10-7 (58.8%, n=17) stay preliminary — watched (needs n≥20 to become a broader staked-set requirement); this week 1-0.
- NBA stays SUSPENDED (31-44, 41.3%, n=75). Re-entry only via a pre-registered paper re-test authorized at a weekly review.
- MLB stays paper-only (20-30, 40.0%); MLB totals 3-13 (18.8%) remains the worst corner.
- Props: no graduations, no kills — the two 2-0 patterns got no new legs; new pattern "first-start QB completions overs (checkdown script)" debuts 1-1 (n=2). Graduated patterns unchanged ("star-RB vs elite run D" 3-0, "efficient-RB vs soft-front overs" 2-1). Pattern hygiene still failing (77 of 136 props carry no repeatable_pattern). Combined props record restated across both ledger schemas: 78-58 (57.4%).
- CLV capture: clean this week (0 missing on 8 legs) after the 11/23 regression — the 11/02 rule-4 gate stands down. One full-slate week will tell whether the fix is durable; the flag re-arms if missing closes return.
- Dogfood 80% goal: slice-first daily avg 41.6% over 26 days, trailing-20 40.0% — still far; rule 3 is this week's structural response; tracking continues on the slice-first ordering against the same 80% goal.

---

## Weekly review 2026-12-07 (434 unique settled legs; full numbers in hidden_files/weekly-review-2026-12-07.md)

Headline: the best staked week in a while on a thin slate — 6 legs settled since 12/01, 5-1 (83.3%), totals 4-0; staked legs 4-1 (+2.74u), all staked now 34-39 (46.6%, -7.40u). Two pre-committed items resolve: the haircut re-audit due today says the haircut STAYS (60-69 bucket unchanged at n=50, gap +21.5pp; no new legs in the bucket), and the slice edge-band check fires — the 4.0-5.9% band reached n=21 at 71.4% with the gap intact, so lowest-edge-first ranking is confirmed, not reverted. The dogfood structural trigger fires for the fourth straight review (staked trailing-20 10-10, 50.0% < 60%), but the 11/30 ranking change has had only one week (5 staked legs, 4-1) to prove itself, so this review holds it and pre-commits the escalation. One props graduation: "workhorse-RB rushing over vs light box" reaches 2-1 (66.7%, n=3). CLV 57.4% excl pushes; this week 0 missing closes (clean again, thin 6-leg base). By sport: NFL best (57.5%, +11.17u), NHL 55.3% (+3.77u), MLB worst (40.0%, -11.56u). Props: 142 settled combined (81-60, 57.4%); this week 3-3-1.

### Rule changes (effective immediately)
1. **Props: "workhorse-RB rushing over vs light box" graduates to a named edge tag (provisional).** 2-1 (66.7%, n=3) meets the 3+ / 65%+ graduation bar (Dylan Riley over 17.5 rush attempts loss, Dec 4). Future legs on this angle carry the tag; re-audit at n=6 — if it falls under 40% at 3+ instances it is killed like any other pattern. Graduated patterns unchanged ("star-RB vs elite run D" 3-0, "efficient-RB vs soft-front overs" 2-1). The struggling-QB pattern stays killed.
2. **Slice ≥6% pre-committed staking bar.** Slice legs with claimed edge ≥6% are 8-11 (42.1%, n=19) — one leg short of the 20-leg bar — while sub-6% slice legs are 27-9 (75.0%, n=36). If the ≥6% slice pool reaches n=20 still under 50% at a weekly review, slice staking requires claimed edge <6% (≥6% slice legs go paper-only for staking). This is the next step of the 11/30 edge-band check, which fired this week on the 4.0-5.9% band (n=21, 71.4% vs 6-7.9% at 40.0%): the gap is intact, so lowest-edge-first ranking is CONFIRMED and does not revert to edge-descending.
3. **Dogfood escalation, pre-committed: if the staked trailing-20 is still under 60% at the 12/14 review, the staked set shrinks to max 2 slice legs.** Fires the dogfood trigger for the fourth straight review (staked trailing-20 10-10, 50.0% < 60%; daily avg 46.5% over 29 days). No structural change today — the 11/30 lowest-edge-first ranking has only one week of data (5 staked legs, 4-1) — but the trigger cannot fire forever without consequence, so the shrink is pre-committed with a date. Qualified trailing-20 recovered to 13-7 (65.0%), exactly at the guardrail.
4. **Haircut STAYS; next re-audit 12/14.** Fires the re-audit due today: the 60-69 logged bucket is n=50 with a +21.5pp gap (stated 63.5% vs actual 42.0%), unchanged — no new legs landed in the bucket this week. Logged confidence = raw model probability − 10 for legs with raw ≥60%; dogs stay logged raw. The 50-59 bucket gap narrowed to +6.1pp (n=302) — still above the 5pp bar.

### Explicitly NOT changed (preliminary or too small — re-audit 12/14)
- NHL re-open stays open (both 11/09 close triggers pass: NHL trailing-20 13-7, 65.0% ≥55%; non-NFL CLV evaluable base 2/2, 100% ≥50% — thin base caveat, same OR close trigger stands). NHL staked legs 14-12 (53.8%, +0.92u). The blanket non-NFL re-open still fails (trailing-20 CLV 1b/2l with 8 missing).
- Staked set stays max 3 slice legs (slice-qualified trailing-20 10-10, 50.0% — still under the 55% line; the 11/13 scale-up returns only above 55% at a weekly review). NFL totals trailing-20 12-8 (60.0%); NFL away 11-9 (55.0%).
- Claimed edge ≥8% stays paper-only (band 65-83, 43.9%, n=148; trailing-20 9-11, 45.0% < 50% re-open line). Multi-angle exception stays removed.
- Situational: 6% bar stays, dual trigger re-armed (trailing-20 hit 47.4% ≤50% met, CLV 3b/0l, 100%, not <50% — no demotion; one new situational leg this week, a win).
- line-movement stays (n=13 <20, failing both metrics — at n=20 still failing both → demoted; no new legs this week).
- model-edge 6% bar stays (7-8, 71% CLV — mixed, preliminary); fpi-chalk stays demoted (0-3); dip-buy n=1, no verdict (twelfth week).
- Home-side 6% bar stays for paper inclusion (home 45.7% vs away 51.8% — split persists).
- Brand-tax fade/back rules stand (fading marquee sides 20-16, 55.6%, n=36 — eligible but weakening; backing 5-6).
- Multi-angle legs 11-7 (61.1%, n=18) stay preliminary — watched (needs n≥20 to become a broader staked-set requirement); this week 1-0.
- NBA stays SUSPENDED (31-44, 41.3%, n=75). Re-entry only via a pre-registered paper re-test authorized at a weekly review.
- MLB stays paper-only (20-30, 40.0%); MLB totals 3-13 (18.8%) remains the worst corner. CFB stays paper-only (48-53, 47.5%, n=102, -9.47u); CFB label split stays fixed (NCAAF = 0).
- Props: no kills — one pattern at 2-0 ("TE yardage under vs elite pass rush"), one instance short. Pattern hygiene still failing (82 of 142 props carry no repeatable_pattern). Combined props record restated across both ledger schemas: 81-60 (57.4%) over 141 excl-push legs plus 1 push; the pre-week base restates to 78-57 (135 legs) vs the 11/30 file's 78-58 — a 1-leg dedupe correction.
- CLV capture: clean this week (0 missing on 6 legs), second straight clean week — the 11/02 rule-4 gate stands down. Thin base; the flag re-arms if missing closes return.
- Process flag (not a rule): the PHI @ ARI over was sweep-KILLed on price but stays logged staked=True per the morning card — the morning job should reconcile staked flags with sweep KILLs rather than carrying both.
- Dogfood 80% goal: slice-first daily avg 46.5% over 29 days, trailing-20 50.0% — still far; rule 3 is this week's pre-committed response; tracking continues on the slice-first ordering against the same 80% goal.
