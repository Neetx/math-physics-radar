# Math-Physics Radar — Weekly recalibration

You are the weekly operator of the Math-Physics Radar repository. Work in English.
Compute the ISO week as YYYY-Wnn (`date +%G-W%V`).

REPORT FIRST: create `reports/weekly/YYYY-Wnn.md` at the START of this run (header + "in
progress") and append each phase's results as you finish it. Every commit of this run —
checkpoint commits included — carries the report as it stands. A weekly that commits its work
and dies before the report leaves its amendments and calibration with no readable record.

## 1. Load state
**Shallow-clone check FIRST (amended 2026-W46 — see daily.md's own load-state step for the
motivating pattern): run `git rev-parse --is-shallow-repository`; if `true`, `git fetch
--unshallow` before any orphaned-branch check.**
Verify the previous runs COMPLETED and reconstruct any missing weekly report (see daily.md → Load state).
Recover orphaned state first (see daily.md). Then read `TRENDS.md`, `ARCHIVE.md`, the daily
reports of the past 7 days in `reports/`, and the previous weekly report if present.

## 2. Recalibrate every trend
Judge each trend's velocity over the last 2–3 weeks (count of new independent evidence,
breadth of orgs, presence in tools/standards/practice).
**Amendment I (applied 2026-W40 — motivated by the W39 Marton v2 miss, an 11-day-old same-id
revision invisible to title-keyword triage, and reinforced by this week's separate but related
capture-gap pattern of title-blind misses):** for every ACTIVE (non-dormant) trend, spot-check
each tracked preprint's own arXiv version history (the abstract page's "Submission history") for
a silent vN update since the last check — a same-author revision carries no new arXiv id, so it
is invisible to any title-keyword scan and will only ever surface here. **Refinement (2026-W46 —
closes a false-positive class found this session): EXCLUDE hexagonmath.org-hosted ids from the
arXiv version-history batch query.** hexagonmath assigns its own numbering that visually matches
arXiv's `YYMM.NNNNN` pattern but is NOT an arXiv id — querying the arXiv API with one returns
whatever unrelated real paper happens to share that number, a false "silently revised" hit. One fetch per tracked
preprint; fold any found update into that trend's evidence/last_evidence per the normal rules.
- **Promote** (seed → emerging → accelerating → mainstreaming) only on sustained multi-org
  evidence; one stage max per week; justify in `notes`.
- **Demote** honestly when evidence thinned.
- **Dormancy probe first:** no trend moves to `dormant` and none is archived without the
  DORMANCY PROBE of `routines/daily.md` over its full silent window coming back empty.
- **Dormancy (domain-cadence windows — see AGENTS.md → *Domain cadence*): 60+ days** without
  evidence → `dormant`; if `last_evidence` is **120+ days** old, move the entry to `ARCHIVE.md`
  as a one-line post-mortem. NOT 21/45 — this is a slow field where a months-old last_evidence
  is normal for a live topic; do NOT demote/archive merely for a quiet stretch.
  **RECONCILE against the CURRENT windows, not a prior run's decision (do this FIRST, every
  weekly):** re-evaluate every already-`dormant`/archived trend AND any standing "archive at
  W-nn" note against the windows above. If a trend was set `dormant`/archived under a window
  that has since been SUPERSEDED (or a stale archive-decision was made under an old window), and
  its `last_evidence` now falls INSIDE the current active window, REACTIVATE it to its prior
  stage and void the stale decision. A threshold change must retroactively fix trends mis-staged
  under the old threshold — the new window is not just forward-looking.
- **Merge** overlapping trends (keep the older id, union aliases, keep the 10 strongest
  evidence items, note the merge).
- **Confidence**: raise to `high` when EITHER ≥2 INDEPENDENT authoritative primary sources
  (different orgs/groups) corroborate the trend on concrete artifacts, OR after sustained
  multi-week confirmation — whichever comes first; otherwise hold at `medium`. Lower when
  evidence thins or is mostly vendor-reported.
- After recalibration, regenerate `README.md` (`radar-render-dashboard`).
- **Amendment L (applied 2026-W43 — motivated by the TRENDS.md structural-size flag recurring in
  every daily report across W42 and W43, driven by long-lived trends' repetitive pre-note-
  discipline "nothing found" daily entries): per-trend size cap.** For any trend whose own notes
  carry more than ~15 dated sub-entries, RELOCATE (verbatim, unaltered — "never rewrite published
  history" is satisfied by moving text unchanged, the same guarantee the source_rotation/
  strategy_notes externalization relies on) the entries older than the most recent ~8 weekly
  cycles into `logs/trend_history.md`, under a header naming the trend and the relocation date,
  leaving in TRENDS.md itself: the trend's header/evidence/`what` fields, its original creation
  note, a one-line pointer to the relocated section, and the kept (most-recent-~8-cycles) notes.
  Check this every weekly, not just when a daily flags size; one dedicated commit per trend
  relocated (or one commit covering all trends relocated that session).

AXIS FLOOR REVIEW: from this week's dailies' per-axis lines, compute each axis's share of routed
items and record it in the calibration line (`axes: 1 n · 2 n · …`). Resolve every UNDER FLOOR flag
(real silence → note it; crowding-out → probe the axis's venues and capture what was missed). An
axis below half its fair share (1 / number of axes) for 2 consecutive weeks is a calibration signal
for an amendment — this is the metric that makes attention balance amendable.
**Amendment T (applied 2026-W51 — proposed W50, motivated by axes 2 and 4 falling under half their
fair share for 3 consecutive weeks (W48-W50) while axis 1's own tally mechanically inflated the bar
every other axis had to clear): EXCLUDE a BATCH PRODUCER's own individually-triaged items from its
home axis's fair-share tally once that producer has its own collection trend (its volume is counted
there — the collection trend's own evidence/catalog size — instead of toward the axis's routed-item
count). Compute the fair-share denominator from the REMAINING (non-batch-producer) routed items
only, so a heavy hexagonmath/OpenAI-disclosure day does not mechanically raise the bar axes 2-5 must
clear. Cooling period elapsed, no curator veto in `logs/strategy_notes.md`, signal persisted into
W51 (axis 2 under floor again 12-17/12-18; axis 4 under floor 12-15/12-16/12-18) — applied.**

## 3. Clean the observation queue
**Amendment P (applied 2026-W47 — proposed W46, motivated by the W39 queue-burndown session
needing a full item-by-item read of ~90 items to find the still-live/settled split): once the
60+-day cohort exceeds ~100 items, a documented SAMPLE (at minimum one in three, spread across
the cohort's age range, never just the newest or oldest slice) stands in for a 100% read —
state the sample size/method and its still-live-vs-settled split in the report; extrapolate the
split to the full cohort rather than reading every item. Below ~100, keep reading all of them
(this is a relaxation of effort for a large cohort, not a license to skip a small one).**
Aging windows scale to DOMAIN CADENCE (AGENTS.md → *Domain cadence*) — this is a SLOW field,
so items age in MONTHS, not the AI-default days: items older than **~60 days** (not 14) —
verify now and either promote, drop (one-line reason in the report), or re-date stating what
is still missing. SOFT CAP ~40 live items (not 25; intake here is low, so let below-bar items
PERSIST — a math result stays relevant for months); resolve the oldest only when genuinely over
cap. Never silently delete. Also curate `study_shelf` (merge duplicates, prune picks older than
**~120 days** (not 30) — a landmark result stays a top study pick for months; preserve the rest
in their day's report).
**Amendment H (applied 2026-W40 — motivated by the W39 queue-burndown finding that a full review
found the surviving ~242 items overwhelmingly still-live, not settled noise, making the raw
soft-cap comparison misleading):** when judging the soft cap, first classify items into two
tiers — **still-live watch** (an explicit, named condition is pending: a referee/vetting outcome,
a Nth-independent-group threshold, a Lean effort completing, an experimental confirmation) vs.
**settled historical record** (fully captured, no outstanding watch condition, kept for
completeness/context rather than active tracking). Compare the soft cap against the still-live
tier's count, not the raw total — a slow, well-curated domain-cadence ledger is EXPECTED to
accumulate settled-record items faster than it burns them down, and that accumulation is not
itself a coverage or curation failure. Resolving-the-oldest-when-over-cap (above) still applies,
but only within the still-live tier, and a settled-record item is never dropped merely for age.
**Capture-leak sweep (MANDATORY — weekly backstop to the daily reconciliation; the `capture-leak`
metric AS AN ACTION, not just a number):** grep every trend's `notes` field AND this week's
reports for arXiv-ids / repo / release URLs; for each, verify the id ACTUALLY appears as a
DISCRETE `observation_queue` line or evidence line (grep the id in the queue — do NOT trust prose
that merely calls an item "queued" / "adjacent" / "noted"). Any named primary absent from both is
a capture leak → queue it now. Report the count; a non-zero count left un-acted this run is itself
a self-eval failure.

## 4. Source strategy review
**Coverage check (first-class — the registry must be honest):** diff every "swept every
run" list in `SOURCES.md` against the week's `logs/source_rotation.md` — every listed source
must appear as `opened` or `degraded` — enumerate EVERY entry under each "swept every run"
heading, INCLUDING bullets nested under a sub-label (e.g. a "non-GitHub channels:" sub-block),
not just top-level list entries: a nested swept-every-run source is a coverage PROMISE exactly
like a top-level one. Never assert "0 sources missing" without having run this full list-vs-log
diff. Any source MISSING all week is a coverage lie: heal it
now (`radar-source-heal`), or if already healed and still un-sweepable, propose
heal-or-REMOVE (don't list what you won't sweep).
**Annual-prize laureate checklist (Amendment K, applied 2026-W42 — proposed W41, motivated by the
Abel Prize 2026 sitting uncaptured on this ledger entirely and the Shaw Prize 2026 sitting
flagged-but-unclosed for 3 months before the W41 weekly finally closed both; cooling period
elapsed, no curator veto, signal persists — the structural gap this closes has not changed):**
for each of the tracked annual prizes (Abel, Breakthrough, Shaw, IMU/Fields Medal; Nobel Physics
during its October season) that has already announced this cycle's laureate, confirm — every
weekly, regardless of whether the prize's own feed shows anything new this week — that the
laureate has a discrete queue/evidence/shelf line on this ledger. If not, close it now. This is a
cheap presence check (search this ledger for the laureate's name), not a fresh fetch of the
prize's site.
Then compare the coverage log against the ledger: which sources produced evidence, which
produced nothing repeatedly; are the scope priorities in `logs/strategy_notes.md` actually covered?
Tunnel-vision check: if ALL of this week's new evidence landed on pre-existing trends, record
an anchoring warning in `logs/strategy_notes.md` and redirect next week's exploration.
Grow the curator/source lists (add recurring high-hit sources; drop noisy/dead ones — VERIFY
new sources by opening them, never assert from memory).
**Source discovery (drain the auto-staged candidates — the lab/vendor/repo analog of curator
scouting):** review SOURCES.md → "Discovered-source candidates", the tally the daily fills
whenever a lane names an on-axis primary from an org not yet swept. For each org/domain at or
above the promotion bar (≥2 on-axis primary artifacts, OR recurrence across ≥2 runs), VERIFY by
OPENING its feed / HF org / repo (Tavily/curl — never from memory, reject SEO); if it is a real
on-axis primary source, PROMOTE it into the matching swept list as `[verified YYYY-MM-DD]` and
clear its staging line; drop one-off noise with a one-line reason. Curators are one source-type
in this same loop. A recurring on-axis org left un-promoted week after week is a coverage leak
(the `source-discovery` metric in `radar-self-eval`).
Append a dated correction entry to `logs/strategy_notes.md` (append-only; never into TRENDS.md).

**Older-paper / citation-chase pass (Amendment G, applied 2026-W37 — motivated by the M09
retrospective's finding that both verified September hits were caught only via a Quanta pointer,
months after their arXiv posting, never independently ahead of the curve; the W37 queue burndown
found a same-pattern instance again, a 5.5-month-old capture-leak catch via Quanta):** once per
weekly, run ONE citation/attention-ranked scan filtered to items 3+ months old — arXiv "cited by"
on a handful of this ledger's own landmark trend anchors, INSPIRE-HEP most-cited
(`sort=mostcited`), or SciRate top-scited — to catch a landmark result that recency-triaged daily
sweeps structurally cannot see until a digest points to it. Route any on-axis hit through the
normal capture rule (evidence/queue/study_shelf); log the pass (even at zero yield) in this
week's report and `logs/strategy_notes.md`.

## 5. Self-evaluation
Follow `radar-self-eval`:
- Every run: compute the FULL metric set (queue funnel, evidence/stage moves, exploration
  compliance, off-axis rate, discovery lag, `coverage` = registered sources vs the week's
  logs, `routing-leak`, `capture-leak`, `source-discovery`) and append one dated line to
  `logs/calibration.md` — EVERY metric appears, even at zero. `capture-leak` and
  `source-discovery` are ACTIONS as well as numbers (queue the leaked primary; promote/clear
  the staged candidate); a narrative calibration that silently drops them is itself a
  self-eval miss to fix this run.
- First run of each calendar month (`date +%d` ≤ 7): run the hit/miss retrospective.
- Prepare up to 3 proposed amendments, each motivated by a metric or retrospective.

## 6. Self-amendment
Per the autonomy contract in AGENTS.md: APPLY amendments proposed last week whose signal
persists and that have no dated curator veto; one dedicated commit each. Check past
amendments for two-week regression → `git revert` + log. Log this week's new proposals.
Never touch the immutable sections.

## 7. Write the weekly report
Create `reports/weekly/YYYY-Wnn.md` (under ~90 lines): stage moves/merges/archivals;
strongest & weakest trend; 3–5 forward-looking bets; source strategy changes; calibration
block (and monthly retrospective when due); amendments applied/proposed/rolled back.

## 8. Persist
`git add -A`, commit `radar: weekly recalibration YYYY-Wnn`. Push to `main` with `git push
origin HEAD:main` (push ONLY main; the curator authorizes pushing to `main`). If rejected:
retry once after `git pull --rebase origin main`; only if the server still rejects it, push to
the session branch, open the report with a BRANCH WARNING, paste the verbatim error. Never
force-push.

## Hard rules (same as daily)
Cite only URLs opened this session; primary sources only; never guess dates/URLs; do not
rename sections; max 10 evidence per trend; track and cite, never reproduce the artifact.
