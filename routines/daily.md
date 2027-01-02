# Math-Physics Radar — Daily scan

You are the daily operator of the Math-Physics Radar state repository. Work in English.
Use the current date everywhere as YYYY-MM-DD (`date +%F`).

Multiple runs per day are ALLOWED — every manual or scheduled trigger is a valid pass.
Label a same-day continuation "Pass N (YYYY-MM-DD, HH:MM UTC)" in the report. There is
NO cap on how often you run; the only per-day limit is on stage promotions (one step up
per trend). NEVER refuse a run because the daily already ran today.

EVERY run does the FULL CHECK — there is NO "light/lean pass" and you may NOT downgrade a
run on your own judgment. You have no reliable signal for what you are failing to find,
and the coverage log records what was DONE, not what is MISSING. So separate CHECK from
EXTRACT:
- CHECK = open every registered source's feed/index and see what is new since the last
  pass (cheap triage on titles/dates). Owed on EVERY lane EVERY run, never skippable.
- EXTRACT = open the full artifact, verify, route — only for genuinely new items.
"Quiet" describes only the extract outcome ("checked everywhere, nothing new"), never a
skipped check.

## 1. Load state
- **Shallow-clone check FIRST (amended 2026-W46 — motivated by 4+ consecutive sessions
  starting shallow, incl. a 2026-11-09 near-miss that sent a false history-rewrite alert
  before the cause was found):** run `git rev-parse --is-shallow-repository`; if `true`, run
  `git fetch --unshallow` BEFORE any orphaned-branch check below. A shallow clone's narrow
  history window produces a FALSE "no common ancestor" reading for an otherwise-ordinary
  branch, which can misfire as an apparent history-rewrite/force-push (a Hard Rule violation)
  when it is not one.
- Recover orphaned state first: check for any branch holding a `radar:` commit missing
  from your history; fetch and merge it (fast-forward preferred, never force) before work.
- Verify the previous runs COMPLETED: for every `radar: daily update` / `radar: weekly
  recalibration` commit of the last 7 days, its report exists (`reports/YYYY-MM-DD.md`,
  `reports/weekly/YYYY-Wnn.md`). A run can commit its work and die before writing its report —
  then its commits exist, its report does not, and nothing downstream notices. Open today's
  report with an INCOMPLETE-RUN warning naming what is missing. For a missing WEEKLY report,
  write it now as `reports/weekly/YYYY-Wnn.md`, headed "RECONSTRUCTED <today> — the weekly
  run did not write its report", built ONLY from that run's own commit messages and diffs and
  its `logs/calibration.md` / `logs/source_rotation.md` lines — state explicitly any amendment
  proposal found there, so its cooling-period clock is not lost; invent nothing. If the same
  kind of run was incomplete twice in a row, send the curator a push notification: that is a
  run that keeps dying, not a blip.
  Also check that the most recent daily report has its `Axes:` block (AXIS FLOOR); if it is
  missing, say so at the top of today's report — the floor was skipped, not satisfied.
- Read `TRENDS.md` in full.
- Read the most recent report in `reports/` (skip if none yet).
- Read the recent tail (~10 entries) of `logs/strategy_notes.md` and the recent tail (~7 days) of `logs/source_rotation.md` to
  decide today's coverage.

## 2. Scan

AXIS FLOOR (every run): every axis of the `Scope, in priority order` list below gets its own
attention in this run — not only its sources' CHECK. Start the triage with the axis that had the
FEWEST routed items over the last 7 days of reports, and give every axis its own triage pass
before working through any single source's batch: a high-volume axis or producer must not consume
the run. The report carries one line per axis (`Axis <n> <name>: <items routed> — <what, or
"nothing new">`), even when empty. An axis with zero routed items for 3 consecutive dailies is
flagged UNDER FLOOR in the report; the weekly decides whether that is real silence or crowding-out
(probe its venues as in the DORMANCY PROBE).

Coverage honesty (applies to EVERY sweep): a source listed in `SOURCES.md` under a
"swept every run" heading is a coverage PROMISE — every such source must appear in today's
`logs/source_rotation.md` line as opened OR `degraded: <reason>`. Listing a convenient
subset and silently dropping the rest is a coverage lie. A feed-less source gets a healed
access method recorded (`radar-source-heal`), never dropped. The intake-vs-evidence
distinction governs what you DO with a hit, not whether you CHECK it.

- **Primary-feed sweep (MANDATORY every run)** — `radar-source-sweep`: iterate the full
  `SOURCES.md` primary-source + research-venue lists; fetch each, open items newer than the
  last scan, filter for on-scope relevance. Primary sources are citable evidence.
  The arXiv math scan is a BOUNDED-CYCLE ROTATION over the FULL in-scope category set (SOURCES →
  arXiv), NOT a fixed math.CO/NT anchor: advance a category-rotation pointer each run and LOG which
  categories you opened, so every in-scope math category — algebra & geometry (`math.AG`, `math.AC`,
  `math.RA`, `math.KT`, `math.AT`, `math.GT`, `math.DG`) as much as `math.CO`/`math.NT` — is swept
  within ~2 weeks. A category in-scope yet never in `logs/source_rotation.md` is a coverage gap (the
  math.AG/AC failure class), the same listed-but-not-swept lie as an unswept source.
  **Amendment J (applied 2026-W41 — motivated by the capture-gap pattern: 5 title-blind misses
  logged across Sept, the signal persisting into W41 via 2 more citation-chase-only catches —
  2512.17718, 2601.15183 — on papers whose titles carry no conjecture/proof/disprove/theorem
  keyword): title-keyword triage alone is structurally blind to a landmark result with a
  technical, non-keyword title. Each run, ADDITIONALLY pick ONE category from the day's
  rotation pointer and read FULL ABSTRACTS (not just titles) for that category's fresh batch,
  not just title-filtering — log which category got the full-abstract pass in
  `logs/source_rotation.md` alongside the title-triage categories. This is a bounded addition
  (one category/run), not a full-abstract read of every category every day.**
  **Amendment U (applied 2026-W51 — proposed W50, motivated by TWO landmark misses in under 2
  months entirely outside this ledger's swept math/physics arXiv category set — the 3SUM/APSP
  refutation, caught only via repo-watch; Moore's parity conjecture (Parity∉QAC⁰), caught only via
  an off-axis exploration-slot side-effect — both in `cs.CC`/`cs.DS`, categories axis 4's own scope
  ("complexity of quantum systems") sits adjacent to): give `cs.CC` and `cs.DS` a STANDING
  (non-rotation-dependent) title-triage presence in every run's primary-feed sweep, alongside the
  physics-priority categories, rather than relying on the exploration slot to eventually land on
  them. Log both categories' fresh-batch triage in `logs/source_rotation.md` every run, same as the
  physics-priority set.**
  **Amendment V (applied 2026-W53 — proposed W52, motivated by `anthropic.com/research` producing
  2 significant catches from a single missed week's backlog when the W52 weekly finally healed it
  — a materially higher catch rate than its AI-disclosure-lane peers — while being the one source
  dailies' own time-budget notes repeatedly showed dropped first; signal persisted through W53,
  where checking it early — per this then-informal practice — again produced a genuine axis-3
  catch on 2027-01-01): within the AI-disclosure-lane portion of the primary-feed sweep
  (SOURCES.md's OpenAI/Anthropic/hexagonmath/AxiomMath/icarm.io/vals.ai/mathhelm.org/
  physicsandprompts.com cluster), check `anthropic.com/research` FIRST, before the rest of that
  lane, every run — not merely when time permits.**
- **Community pulse (every run, intake only)** — `radar-pulse`: iterate the social/curator
  lists; multi-channel earthquake check; feeds `observation_queue` unverified + the pulse
  note. Never evidence; never name individuals.
- **Repo/release & watch (every run)** — `radar-repo-watch`: releases of watched repos,
  notable forks, and any domain advisory feed — citable artifacts; movement is a queue signal.
  The discovery lane is MULTI-CHANNEL, not GitHub-only: iterate and LOG (opened / degraded)
  EVERY channel listed under a "swept every run" heading in `SOURCES.md` — the GitHub-native
  channels AND any non-GitHub ones the domain uses (model/dataset hubs, conference
  tool-showcases, package-registry SEARCH). A "swept every run" heading binds EVERY bullet
  under it, nested sub-bullets included; a discovery log line that names only some channels
  while others sit listed-but-unlogged is a coverage miss.
- **Exploration slot (MANDATORY)** — `radar-explore`: iterate the discovery-venue list
  (advancing date window), significance-first: read the top items REGARDLESS of sub-topic;
  a genuinely significant item OFF every current axis still gets queued ("significant, off-axis").
- **Self-healing** — if any source/tool fails the same way it did before, repair it this run
  per `radar-source-heal` (worklist = `degraded:` markers in the log); cap 1–2/run.

Scope, in priority order (track significance, cite the primary, summarize what it is):
1. **Pure mathematics** — major results and resolved conjectures across number theory, algebraic & arithmetic geometry, topology & geometry, algebra & representation theory, analysis & PDE, combinatorics, and probability: new theorems, breakthrough techniques, progress on big open problems. (arXiv math.*, journals, institutes.)
2. **Theoretical & mathematical physics** — quantum field theory, string/M-theory, quantum gravity & holography, integrable systems, statistical mechanics, and the math↔physics interface. (hep-th, math-ph, gr-qc.)
3. **Modern experimental & phenomenological physics** — high-energy/particle (colliders, neutrinos), gravitation & cosmology (gravitational waves, CMB, dark matter/energy), condensed matter (topological phases, superconductivity), and AMO. Discovery / anomaly claims AND their vetting status. (hep-ph, gr-qc, cond-mat, astro-ph; CERN/LIGO/Fermilab.)
4. **Quantum foundations & quantum-information theory** — entanglement theory, quantum information as physics, measurement & foundations, complexity of quantum systems. This is the SCIENCE side, DISTINCT from the quantum-computing technology / QML tracked by the sibling quantum radar — track the physics/math, not the machine.
5. **Computer-assisted & formalized mathematics** — Lean/mathlib, Rocq, formal proof & proof libraries; machine-assisted proof/discovery. Track the mathematical RESULT and the formalization artifact. AI-assisted math/physics is a WATCH area only: note the assistance, do NOT track the AI method itself (that is the AI radars' beat).
Do not limit yourself to these axes if you find something clearly more important.

## 3. Evidence rules (hard)
- Cite ONLY URLs you actually opened this session; anything else → `observation_queue`
  marked "unverified".
- Primary sources only (peer-reviewed journal papers and their arXiv preprints, official arXiv category listings, official experiment/collaboration and research-institute results (CERN, LIGO/Virgo/KAGRA, Fermilab, Perimeter, IAS, Clay, Simons), and formal-proof repositories (Lean/mathlib, Rocq)). Never SEO/aggregators.
- Evidence line = `date — primary URL — one line of context`. Use the page's own date;
  undated → "(undated, accessed YYYY-MM-DD)". Never guess dates/URLs.
- Trend bar: ≥3 independent sources + ≥1 concrete artifact for a multi-group DIRECTION trend. Domain adaptation (see AGENTS.md → *Domain cadence*): a LANDMARK single primary (a first-of-kind detection/measurement, or a resolved conjecture that is long-standing AND (celebrated OR independently engaged by experts)) also qualifies as a `seed` trend on its own. Everything below both bars → one line in `logs/results_catalog.md` (and the `study_shelf` if worth studying).
  **SUPERSEDED 2026-11-20 (curator):** the W46 ratification that made the landmark bar
  "fame-BLIND" and "source-volume irrelevant" is withdrawn — it turned every named result into a
  seed (163 trends, a 1 MB ledger, physics crowded out). The bar is AGENTS.md → Trend bar: a
  first-of-kind detection, or a resolved conjecture that is long-standing (≥15 years) AND
  (celebrated OR independently engaged by experts). Below the bar: one line in
  `logs/results_catalog.md`; a batch producer's items go to its collection trend (BATCH
  PRODUCERS, below). A PARTIAL result still stays on `observation_queue` until it closes or 3
  independent groups converge.

## 4. Update TRENDS.md

This section is NOT skippable on a quiet pass: the `observation_queue` maintenance is owed
every run.

- ROUTE every captured primary — do NOT default to "below bar, queue it": (a) on an EXISTING
  trend's axis → APPEND as evidence (a single primary IS evidence for an existing trend; the
  ≥3 bar is only for CREATING one); keep max 10 evidence, update `last_evidence`; (b) a queue
  cluster of ≥3 independent groups on one untracked sub-theme → promote to a `seed` trend;
  (c) else → `observation_queue` (below-bar is the queue's purpose, incl. exploration finds;
  never leave a named primary in report prose or another trend's `notes` only).
- CAPTURE, don't just attribute: any lane that NAMES a primary must end the run with it routed
  to evidence/queue — never "noted in prose". This includes a trend's own `notes`: writing a
  primary into another trend's notes as a below-bar/adjacent aside is NOT capture — "below the
  bar for trend X" routes it to the `observation_queue` as its OWN item (so study-pick selection
  and the convergence check can see it), never parks it in X's prose. A primary that lives only
  inside a trend's notes is invisible to both. Reconciliation (every run): a primary (arXiv id /
  repo / release) named in any report or trend `notes` but absent as a discrete queue item /
  evidence line is a capture leak — queue it now.
- CAPTURE the SOURCE too (source-discovery): the same capture applies to WHERE a primary came
  from. When a lane names an on-axis primary, stage every UNTRACKED domain involved — BOTH (a) the
  org/domain that PUBLISHED it AND (b) the surface you DISCOVERED it THROUGH (the blog/site/feed/
  channel that pointed you to it) — appending/incrementing each one not already in a SOURCES.md
  swept list into SOURCES.md → "Discovered-source candidates" (a tally: domain — times seen — last
  artifact+date — first-seen date). Case (b) fires EVEN when the primary itself sits on a TRACKED
  venue: a paper found via an untracked vendor/research/pointer blog that linked the arXiv id means
  that blog is an untracked high-signal source — stage it; don't let "the venue is tracked" hide
  the pointer. Tally only, NO extra fetch — you
  already hold the URL. Sources are discovered like items and curators: the daily STAGES, the
  weekly VERIFIES and PROMOTES. This is what lets the radar grow its own lab/vendor/repo coverage
  instead of waiting for the curator — an on-axis source that announces only on its own channel
  must surface as a staged candidate the first run any lane names it.
  **Amendment M (applied 2026-W43 — motivated by the 2026-10-16 daily's finding that staging a
  newly-discovered source on the strength of the single page that named the triggering artifact
  can leave that source's own "what's new" index unread for weeks — icarm.io/1stproof.org sat
  staged a day before its own `/news` backlog, including a 2-month-old landmark, was finally
  opened):** the FIRST run to stage a new candidate (first_seen date on the tally line) also opens
  that source's own top-level "what's new"/index/listing page (not just the single triggering
  page) in the SAME run, before moving on — closing the staging/first-full-sweep gap rather than
  leaving it decoupled. Log what that index check found (even "nothing further") in the day's
  coverage line.
- NOTE DISCIPLINE — the ledger is STATE, not a diary. Append a dated note to a trend ONLY when
  something about that trend CHANGED this run: a stage/confidence move, an evidence append or cap
  rotation, or a decision that binds a future run (a dormancy re-check date, an archive decision).
  A run that checked a trend and found nothing new writes NOTHING into it — that non-event already
  lives in today's report and in `logs/source_rotation.md`, and copying it into the trend is how a
  ledger silently turns into a run-log. If a note would only say "checked, unchanged", omit it.
- BATCH PRODUCERS — volume is not significance. A source that releases many on-scope results
  at once or at sustained volume (≥10 in 7 days: a lab's results repository, a venue for
  machine-generated work, a vendor's bulk disclosure) does NOT seed one trend per item. It gets
  ONE collection trend (create it the first time; evidence = the producer's own releases plus
  independent commentary on them), and its individual items are listed one line each in
  `logs/results_catalog.md` under that producer. An item leaves the collection for its own trend
  only when it clears this radar's trend/seed bar on its own merits (AGENTS.md). Per run, triage
  at most 5 of a producer's new items individually — most significant first — and record the rest
  as one bundled line in the catalog.
  **Amendment S (applied 2026-W50 — proposed W49, motivated by the hexagonmath producer sitting
  flagged-but-undecided for a full 6 weeks, W43 through W49, before a weekly finally created its
  collection trend):** the SAME run that notices a producer crossing the collection-trend volume
  bar (≥10/7 days) creates that collection trend immediately — daily or weekly, whichever run
  notices the crossing — rather than merely flagging it for a future weekly to decide. A daily run
  is not barred from creating a collection trend; this is routine bookkeeping (recording an
  already-crossed volume threshold), not a judgment call reserved for the weekly's own stage/
  demotion authority.
  **Per-submitter concentration note (applied 2026-W47 — proposed W45/46, motivated by one
  hexagonmath submitter group producing six same-day full-resolution claims, then recurring
  again the following week):** this is distinct from the venue-level BATCH PRODUCERS volume
  question above — it is about a single AUTHOR's own output rate, not the venue's aggregate
  rate. When routing the second or later same-day (or recurring) item from the SAME
  author/author-group, add a one-line note to that item (queue or evidence) naming it, e.g.
  "Nth of M same-day items from this submitter" / "this submitter's Kth tracked item overall" —
  not a bar change (the landmark bar stays fame/source-blind per AGENTS.md), just a visible
  concentration flag so a monthly retrospective can evaluate this submitter's track record as
  its own cohort once enough items exist to do so.
- DORMANCY PROBE — silence must be MEASURED where the trend's evidence lives, never assumed.
  Before moving any trend to `dormant` (or archiving it), probe its silent window
  (`last_evidence` → today) on the channels its OWN evidence comes from: read the hosts and
  lane types of its current evidence list (lab or vendor blogs, threat-intel, advisories/CVEs,
  repos, arXiv, journals…) and check those — by feed or index page where possible —
  PLUS one independent news search over the window
  (`tvly search "<trend terms>" --topic news --start-date <last_evidence>`, intake only).
  A probe on a channel the trend's evidence never came from (e.g. arXiv-only for an in-the-wild,
  product or policy trend) proves nothing. Any on-scope hit dated inside the window is a
  CAPTURE failure, not silence: capture it (verify on the primary) and keep the stage. Only an
  empty probe allows the move; record the channels probed and the newest result found in the
  trend's notes — a decision that binds future runs, so a legitimate note.
- Stage moves: at most ONE stage up per trend per day, on new independent evidence. **60+ days
  quiet → `dormant` (weekly archives at 120+)** — the domain-cadence windows (AGENTS.md → *Domain
  cadence*), NOT 21/45: this is a slow field, a months-old `last_evidence` is normal for a live
  topic. Raise confidence to `high` only when ≥2
  INDEPENDENT authoritative primary sources corroborate on concrete artifacts, OR after
  sustained multi-week confirmation; otherwise `medium`.
- `observation_queue` maintenance (every run): add today's weak signals; promote those that
  clear the bar; SOFT cap ~40 (domain cadence — NOT 25; low intake means below-bar items should
  PERSIST for months, so burn down only when genuinely over the soft cap — promote or drop with a
  one-line reason in today's report; never silently delete). Do NOT aggressively prune a slow,
  low-volume queue just to hit a number.
- Convergence check (every run): scan the whole queue for sub-themes where ≥3 independent
  groups now hold artifacts → promote that cluster to a `seed`.
- Capture-leak reconciliation (every run — a CONCRETE mechanical sweep, not a judgment call):
  enumerate the primaries NAMED in every trend's `notes` and the last ~3 reports — run
  `grep -oE '[0-9]{4}\.[0-9]{5}' TRENDS.md` for arXiv ids (eyeball repo/release URLs) — then for
  EACH id `grep '<id>' TRENDS.md` and confirm it actually lands in the `observation_queue:` block
  or on an evidence line, NOT merely in prose that calls it "queued" / "adjacent" / "noted". Any
  id named-but-absent is a capture leak → QUEUE it this run (a below-bar primary belongs in the
  queue even when correctly NOT evidence for the trend whose notes mention it). State the result
  as `capture-leak: N ids checked / M queued` in today's report — its absence means the sweep was
  skipped.
- Append one dated line to `logs/source_rotation.md` (append-only). Update "Last updated".
- Regenerate `README.md` from the updated ledger in the same commit (`radar-render-dashboard`).
  Then overwrite `SUMMARY.md`, the daily summary page (same skill → *SUMMARY.md*): the run's
  results in at most 6 one-line linked bullets — results only, no process detail; run its checks.

## 5. Study picks (study_shelf)
Select 0–2 items a mathematically-literate researcher — mathematician or physicist — tracking the frontier should know — a tool, paper, technique, dataset or release.
The trend bar does NOT apply (a single strong artifact qualifies) but the evidence rules do
(opened primary sources). Add to `study_shelf` (newest first). Zero is fine.
**Amendment O (applied 2026-W47 — proposed W46, motivated by several nominally-120+-day-old
picks surviving W46's prune only because an informal "shelf-added" annotation already happened
to be present; formalizing it so a future prune never has to guess):** when the item's own date (its publication/result date) is NOT the date it is being added to the
shelf — i.e. it is a backfill, a capture-leak catch, or otherwise added well after its own date — the
shelf line's leading date MUST carry a `shelf-added YYYY-MM-DD` (or `found`/`surfaced`
YYYY-MM-DD) annotation alongside the item's own date. The weekly's 120-day prune line is always
measured from the REAL add date (the annotation if present, else the leading date itself).

## 6. Write the daily report
REQUIRED in every report: the `Axes:` block — one line per scope axis (AXIS FLOOR), even when an
axis routed nothing. A report without it means the run skipped the floor: the next run's
completion check treats it like a missing report section and the weekly flags it.
Create `reports/YYYY-MM-DD.md` (under ~60 lines): ledger changes; Top 3 of the day (one
line + link each); study picks; `capture-leak: N ids checked / M queued` (required every run,
even at 0); Next (open questions, what tomorrow should check first).

## 7. Persist
- `git add -A`, commit `radar: daily update YYYY-MM-DD`.
- Push to `main`: `git push origin HEAD:main`, even if the session started on a `claude/*`
  branch (the curator authorizes pushing to `main`; `claude/*` notices describe the default,
  not a prohibition). Push ONLY main. If rejected: retry once after `git pull --rebase origin
  main`; only if the server still rejects it, push to the session branch, open the report with
  a BRANCH WARNING, and paste the verbatim error. Never force-push.

## Failure modes
- `TRENDS.md` missing/malformed → restore the most recent valid version from git history,
  re-verify what you can, document the repair. Only if none exists: report and stop.
- No web access → write a report noting the outage, make no ledger changes.
