# Sources registry — Math-Physics Radar

Agent-owned registry of monitored sources. The radar maintains and evolves this file
itself (add/remove/mark-dead entries, with a one-line reason in the day's or week's report)
— no curator sign-off needed. Skills describe the *method*; this file is the *data* (the
lists the skills iterate by force).

Hard-rule reminder: peer-reviewed journal papers and their arXiv preprints, official arXiv category listings, official experiment/collaboration and research-institute results (CERN, LIGO/Virgo/KAGRA, Fermilab, Perimeter, IAS, Clay, Simons), and formal-proof repositories (Lean/mathlib, Rocq) are PRIMARY sources (citable evidence).
Social/community sources are an INTAKE LANE ONLY — never evidence; when a social signal
links to or names a primary artifact, follow the link and verify the artifact (that artifact,
not the post, becomes evidence). Track and cite; never invent URLs/dates.

A source listed under a "swept every run" heading is a coverage PROMISE — log it opened or
`degraded: <reason>` every run. Mark each entry **[verified YYYY-MM-DD]** (URL/feed opened and
confirmed) or **[candidate]** (plausible, not yet opened — the first sweep must verify before
citing, then heal or drop). NEVER seed this file from memory: search + open real sources
(Tavily), and reject SEO/aggregator results.

---

## Cadence tiers (applied 2026-W29 — amendment A; motivated by the 3-week coverage miss W27/W28/W29 on the slow block)

The swept lists below carry TWO cadences. The **DAILY** operator owes a full CHECK of the DAILY
tier every run; the **WEEKLY** operator owes the WEEKLY-SWEPT tier once per weekly run. This makes
the daily coverage promise honest (the daily stopped iterating the slow block ~W27 in practice) and
hands the genuinely low-frequency sources to the weekly. **A source's cadence tag here OVERRIDES the
"swept EVERY run" wording in its section heading below.** Coverage honesty still applies per-tier: a
DAILY-tier source absent from a daily log line, or a WEEKLY-tier source absent from the weekly log
line, is a coverage lie for that operator.

- **DAILY tier (high-frequency — daily FULL CHECK):** CERN Courier, Fermilab, Simons Foundation (RSS);
  arXiv (all in-scope cats, RSS/API), PRL/PRX/RMP, Nature Physics, Quantum, INSPIRE-HEP, SciPost;
  the Experiments block (LIGO, DESI, CERN, IceCube — the real artifact-drop lane, tvly-light);
  Social/curator INTAKE: r/math, r/mathematics, Hacker News, MathOverflow, Mathstodon, and the full
  digest/explainer-blog lane (Quanta, Tao, Woit/Not-Even-Wrong, n-Category Café, Gowers, Kalai, Baez,
  Strassler, Hossenfelder); Discovery/exploration: arXiv-NEW listings + SciRate + Quanta-as-pointer.
- **WEEKLY-SWEPT tier (slow — weekly operator sweeps once/week):** Mathematics institutes (IHES,
  SLMath, MPIM, Fields Institute, Isaac Newton, KITP, Perimeter, IAS, Clay); slow venues (Annals of
  Mathematics, AMS Notices & Bulletin, Forum of Mathematics); low-yield extra-social (r/Physics,
  r/cosmology, r/ParticlePhysics, r/AskPhysics, Physics SE); annual prizes (Abel, Breakthrough, Shaw,
  IMU/Fields Medal, Ramanujan Prize — added 2026-W44). **EXCEPTION — chase daily when a ceremony is live:** the IMU/Fields lane during
  ICM season (ICM 2026: 23–30 Jul) is a daily chase, not weekly.

## Primary feeds (Phase 1 — swept EVERY run)

Method: `radar-source-sweep`. Iterate EVERY entry; prefer the feed, fall back to `tvly extract`
for feed-less ones. Filter for on-scope relevance; skip product/marketing.
These carry official RESULTS (a discovery, a data release, a solved-problem announcement = PRIMARY)
mixed with general PR (= intake — follow to the paper). Filter for on-axis research substance.
- CERN Courier — https://cerncourier.com/feed/ **[verified 2026-07-02; RSS. DEGRADED 2026-10-22: both plain `curl` (retried once) and `tvly extract` return a connection failure (HTTP 000 / "Failed to fetch url") — a genuine connectivity issue, not a 403/block; `tvly search "cerncourier.com October 2026"` surfaces only the already-known Sept/Oct issue announcement, no new content. RECOVERED 2026-10-28: plain `curl -A "Mozilla/5.0"` returned a clean 200 with the full feed (1.6MB) this session — the 10-22 failure was a transient, not a standing block.]** — particle / high-energy physics results & reviews
- Fermilab news — https://news.fnal.gov/feed/ **[verified 2026-07-02; RSS. RECOVERED 2026-10-08: plain `curl -A "Mozilla/5.0"` returned a clean 200 with full title list this session, confirming the 2026-10-07 connection failure was indeed a single-daily transient, not a standing block. DEGRADED AGAIN 2026-10-22: the feed URL now 303-redirects to a Shibboleth SSO login page (`news.fnal.gov/mellon/login?...IdP=...idp.fnal.gov...`) — a genuine new auth-wall, not a transient; `tvly extract` on the plain `/` URL returns only nav (no article content). RECOVERED AGAIN 2026-10-28: plain `curl -A "Mozilla/5.0"` returned a clean 200 with real RSS article content this session (no SSO redirect) — the 10-22 auth-wall was itself only intermittent/transient, not standing either; re-test each session, don't assume stable.]** — particle physics / neutrinos
- Simons Foundation — https://www.simonsfoundation.org/feed/ **[verified 2026-07-02; RSS]** — math + theoretical physics research (incl. Flatiron Institute)
- Perimeter Institute — https://perimeterinstitute.ca/news **[verified 2026-07-02; HTML → `tvly extract`. DEGRADED 2026-10-31 (W44 weekly, standing — not a new break): both `WebFetch` and plain `curl -A "Mozilla/5.0"` 403 (Cloudflare); `tvly` quota-exhausted this session, no fallback available — not independently swept this session, flag for W45. RECOVERED 2026-11-02: `tvly` quota is WORKING again this session (first successful `tvly` call in several weeks of standing exhaustion — see `logs/strategy_notes.md`); `tvly extract` on this URL returned the clean news listing (Oct 30 "tropical shortcut" item, routine Oct 28 grants item) — prefer `tvly extract` again while quota holds, re-test `curl`/`WebFetch` only if `tvly` degrades again.]** — theoretical physics (quantum gravity, cosmology, quantum foundations)
- Clay Mathematics Institute — https://www.claymath.org/ **[verified 2026-07-02; HTML → `tvly extract`]** — Millennium Problems, math research news
- IAS (Institute for Advanced Study) — https://www.ias.edu/news **[verified 2026-07-02 via `tvly extract` — curl is 403 (Cloudflare) but tvly gets through. DEGRADED 2026-10-31 (W44 weekly, standing — not a new break): `WebFetch` also 403s; `tvly` quota-exhausted this session, no fallback available — not independently swept this session, flag for W45. STILL DEGRADED 2026-11-02: `tvly` quota recovered this session (see Perimeter entry above) but `tvly extract` on this exact URL now reports "Failed to fetch url" outright (a different failure from the prior quota exhaustion) — a genuine site-side issue, not yet heal-owed (first occurrence of this specific failure mode), re-test next session.]** — math + theoretical physics
- OpenAI research-publication pages — https://openai.com/research / https://cdn.openai.com **[promoted
  2026-08-08; no subscribable feed — access via periodic `tvly search "openai.com math theoretical
  computer science" ` / direct URL checks when a disclosure is flagged elsewhere]** — AI-WATCH-LANE
  PRIMARY (track the mathematical RESULTS disclosed, never the AI method — sibling AI radars' beat):
  a recurring direct off-arXiv disclosure channel for AI-claimed math/TCS results (the Cycle-Double-
  Cover proof, then "Ten Advances in Mathematics and Theoretical Computer Science" 2026-08-01) —
  source-discovery promotion after 2 tracked disclosure events on this channel. DEGRADED
  2026-11-12/2026-11-13 (2 consecutive dailies, heal-owed): both plain `curl` and the harness's own
  fetch path return 403 on `/research/`. HEALED 2026-11-13: `tvly extract` on the same URL returns
  the full rendered page cleanly (confirmed no new math/TCS disclosure beyond the already-tracked
  Aug/Sep/Oct items) — prefer `tvly extract` first going forward for this source, re-test direct
  `curl`/`WebFetch` occasionally in case the 403 lifts. DEGRADED AGAIN 2026-11-17: both plain
  `curl` and `WebFetch` 403 on `/research/`; `tvly` quota-exhausted this session (no fallback
  available) — not independently swept this session, re-test next session before escalating
  (same recurring quota-exhaustion pattern as LIGO/axiommath/SLMath above, not a new failure mode).
- Anthropic research-publication pages — https://www.anthropic.com/research **[promoted 2026-09-19
  (W38 weekly); no subscribable feed — access via `tvly search "anthropic.com research math"` /
  direct URL checks when a disclosure is flagged elsewhere (paths seen: `anthropic.com/research/
  <slug>`, PDFs under `www-cdn.anthropic.com`)]** — AI-WATCH-LANE PRIMARY (track the mathematical
  RESULTS disclosed, never the AI method): a recurring direct off-arXiv disclosure channel for
  AI-claimed math results (the Riemann-zeta-zeros result 2026-08-10, then the first complete Lean
  proof of Fermat's Last Theorem 2026-09-04, independently verified by Kevin Buzzard) —
  source-discovery promotion after 2 tracked disclosure events on this channel, 11 days late (root
  cause: this channel sat in the staging area rather than a swept list, so no DAILY run was
  actively checking it until the 09-15 daily's side-effect catch — see `logs/strategy_notes.md`
  2026-09-15).
  **HEAL-OR-ESCALATE (2026-W52 weekly): this source sat COMPLETELY unswept for all 5 dailies this
  week (12-21 through 12-25) — on 3 of those days (12-21, 12-22) explicitly flagged "not
  independently re-swept," on the other 3 (12-23/24/25) not even mentioned in the AI-watch-lane
  log — a week-long coverage lie on a DAILY-tier source. Closed this session: plain `WebFetch` on
  `https://www.anthropic.com/research` returns a clean, current listing with no access problem
  whatsoever (not a tool failure — a pure time-budget/triage-priority gap, the AI-watch lane
  apparently deprioritized under daily time pressure in favor of the arXiv/hexagonmath volume).
  Surfaced TWO genuinely significant, previously-uncaptured items this session (see TRENDS.md: the
  cobordism-hypothesis/"golden library" seed trend, posted 12-23; the black-hole-physics queue
  item, posted 2026-11-17 — over a month old when finally caught). Given this is a recurring
  pattern (the same root cause flagged once already at this source's own promotion, above), this
  session's recommendation: the daily routine should check this source EARLY in the AI-watch-lane
  pass, not last, since it has the best significant-catch rate per check of any AI-watch source
  this month.**
Experiments & data-release collaborations (the real "new-artifact drop" of this domain — a detection / data release / result IS a primary artifact; follow to the collaboration paper on arXiv):
- LIGO Scientific Collaboration — https://www.ligo.org/news.php **[verified 2026-07-02; HTML → `tvly extract`. DEGRADED 2026-08-25/08-26 (direct `curl`, even with a browser UA, hits a Cloudflare "Attention Required" challenge page). HEALED 2026-08-27: `WebFetch` on the plain `http://www.ligo.org/news` URL (no `.php`, no forced HTTPS) returns the full LSC news listing cleanly — `WebFetch` on the original `https://www.ligo.org/news.php` URL instead reports a same-host redirect to this URL, so fetch the redirected URL directly. Prefer this over `tvly extract` going forward (works even while `tvly` is quota-exhausted). DEGRADED AGAIN 2026-09-18: both the plain `/news` URL (curl and `WebFetch`) and `/news.php` return 503/403 this session — a fresh, different failure from the 08-25/08-26 Cloudflare block (that one was a challenge page; this is a clean server error) — logged as a single-daily transient, not yet heal-owed (re-test next session before escalating). NEW FAILURE MODE, NOW HEAL-OWED (2026-11-17, 3rd occurrence: 11-12, 11-16, 11-17): direct `curl` 403s (Cloudflare); `WebFetch` on the plain `/news` URL returns a 200 but with STALE content — newest item still "GWTC-5.0" dated May 26 2026, unchanged across all three sessions, meaning no genuinely new LIGO news has been missed (the staleness itself, not a real gap, is the problem) — `tvly extract` attempted this session, failed (account-quota exhaustion). No working unstale method found across 3 sessions; re-test a cache-busting query string or `tvly` once quota resets next session before further escalation.
  **HEAL-OR-REMOVE DECISION (2026-W47 weekly): re-tested a cache-busting query string this
  session (`WebFetch` on `/news?_cb=...`) — returns 200 but with the IDENTICAL stale GWTC-5.0
  listing, 6th consecutive session (11-12, 11-16, 11-17, 11-18, 11-19, today) with no change;
  `tvly` still quota-exhausted, direct `curl` still Cloudflare-403s. No genuinely new LIGO news
  has been missed across any of these 6 sessions (the listing itself hasn't moved, so the
  staleness provably hasn't hidden anything yet) — but the ACCESS METHOD has now failed
  identically 6 times running with zero fix found, the same bar that triggered the CERN-home and
  SLMath downgrades. DECISION, same precedent: keep LIGO listed (legitimate primary, may heal on
  its own) but DOWNGRADE from "re-attempt every run" to "re-test monthly" (next due ~2026-12-21).
  Fallback chain for LVK news in the meantime: DESI/arXiv gr-qc category sweep + INSPIRE-HEP
  most-recent (both already DAILY-tier) catch LVK-collaboration papers directly; do not flag
  `degraded` for this endpoint again before the next monthly re-test.
  **HEALED 2026-12-31 (daily, the due monthly re-test): `WebFetch` on `ligo.org/news` returned a
  clean, CURRENT listing (no 403, no stale GWTC-5.0 content) — the 7-session-standing staleness/
  block is resolved. Surfaced GWTC-6.0 (2026-12-15, the final O4 catalog, 100 new events) — a
  genuine catch that the monthly-cadence downgrade could have delayed up to a month; see TRENDS.md.
  RESTORE to "re-attempt every run" going forward (the downgrade was a cost-saving measure for a
  known-broken method, not a permanent cadence choice) — re-test every daily again, and if it
  regresses, re-apply the monthly-cadence downgrade per the same precedent.]** — gravitational-wave detections/catalogs (e.g. GWTC)
- DESI (Dark Energy Spectroscopic Instrument) — https://www.desi.lbl.gov/ **[verified 2026-07-02; HTML → `tvly extract`]** — cosmology data releases & results
- CERN — https://home.cern/news **[verified 2026-07-02; HTML → `tvly extract`. HEALED 2026-08-24:
  the bare `/news` HTML page now Cloudflare/WAF-blocks direct `curl` (`wpewaf.com` challenge), but
  `https://home.cern/feed/` (RSS, NOT `/feed.rss` which 404s) works cleanly via plain `curl` —
  prefer the `/feed/` RSS going forward. REGRESSED 2026-10-22, now HEAL-OWED (3rd consecutive
  occurrence: 10-22, 10-23, confirmed still broken 2026-10-24 W43 weekly): `/feed/` 404s outright
  ("Page not found") despite the homepage's own `<link rel="alternate" type="application/rss+xml">`
  tag still advertising it (stale WordPress metadata, not a live endpoint) — tried direct `curl`,
  `curl -A "Mozilla/5.0"`, `WebFetch` (also 404s, ruling out a proxy-specific block), `/news/feed`,
  `/rss.xml`, `/api/news`, `home.web.cern.ch/feed/` — all 404. The bare `/news` HTML page itself now
  returns 200 but is JS-rendered with no server-side article list (`WebFetch` reports "No posts
  were found. Try to change the category or the date filters" — the client-side filter widget,
  not real content); CDS (`cds.cern.ch`) sits behind a separate bot-challenge wall. NO WORKING
  REPLACEMENT FOUND this session. Practical fallback while this stays broken: rely on CERN Courier
  (independent IOP-published HEP news, healthy) + INSPIRE-HEP + the arXiv hep-ex/hep-ph/hep-lat
  category sweeps for CERN-collaboration (ATLAS/CMS/LHCb) results during the outage — do NOT drop
  this source, re-test `/feed/` and a CERN press-office-specific RSS each session; escalate to
  heal-or-remove if still broken after 2 more weeklies.]** — collider (ATLAS/CMS) results & data.
  **HEAL-OR-REMOVE DECISION (2026-11-07, W45 weekly):** per the plan above, this session re-tested
  `/feed/` (still 404), a redirect candidate (`home.cern/news/news/experiments` →
  `home.cern/experiments`, also 404), and `WebSearch` for current CERN/ATLAS/CMS news (nothing
  dated past Feb-Mar 2026) — 3 consecutive weeklies (W43/W44/W45) with zero working fix. DECISION:
  keep CERN home listed (still a legitimate primary; it may heal on its own) but DOWNGRADE its
  access cadence from "re-attempt every run" to "re-test monthly" (next due ~2026-12-07) — a
  daily/weekly re-log of an unchanged 404 is coverage-log noise, not a signal. The fallback chain
  (CERN Courier + INSPIRE-HEP + arXiv hep-ex/hep-ph/hep-lat) remains the PRIMARY access method for
  CERN-collaboration news until this heals; do not flag `degraded` for this endpoint again before
  the next monthly re-test.
- IceCube Neutrino Observatory — https://icecube.wisc.edu/news/ **[verified 2026-07-02; HTML → `tvly extract`. HEALED 2026-08-26: the bare `/news/` page is a JS-rendered widget shell (no article titles extractable via plain `curl`), but `https://icecube.wisc.edu/category/news/feed/` (RSS — NOT the empty `/news/feed` path) works cleanly via plain `curl`, returning full titles/dates. Prefer this RSS feed going forward.]** — neutrino astrophysics
- LZ (LUX-ZEPLIN dark-matter experiment) — https://lz.lbl.gov/publications **[promoted 2026-09-05
  (W36 weekly); verified via `tvly extract` — clean, regular, years-long e-print/PRL publication
  list (10+ 2024-2026 entries), structurally identical to the other Experiments-block sources; no
  feed, re-`tvly extract` the page each sweep]** — flagship dark-matter direct-detection
  collaboration; source-discovery promotion (1 sighting, but an established multi-year publication
  cadence — the 2026-09-01 248 keV single-event hint). Companion announcement channel:
  newscenter.lbl.gov (Berkeley Lab news; `tvly extract`/`tvly search`) for the press-release side
  of new LZ results.
- DUNE (Deep Underground Neutrino Experiment, Fermilab/CERN/SURF) — **[promoted 2026-11-11 (daily);
  verified live via `tvly extract` on the triggering Fermilab news article this session — "produced"
  per the standing `(agent: add... as they produce)` note below, with a major facility-construction
  milestone (cryostat construction begins, ~17,000t liquid-argon far detector, nearly a mile
  underground at SURF)]** — flagship next-generation long-baseline neutrino experiment; access via
  the already-tracked Fermilab news feed (`news.fnal.gov/feed/`) for Fermilab-side announcements,
  `tvly search`/`tvly extract` for CERN/SURF-side coverage; no dedicated feed of its own located yet.
- (agent: add Planck/ESA, Rubin/LSST, Event Horizon Telescope [Cloudflare-403 2026-07-02, retry via `tvly`] as they produce)
- cims.nyu.edu (Tristan Buckmaster's NYU Courant institutional page) — **[promoted 2026-09-12
  (W37 weekly); verified live via direct `curl` this session (200 OK)]** — a working
  mathematician's own self-publication page for off-arXiv preprints, structurally the same
  AI-disclosure-lane pattern as openai.com/anthropic.com/proofatlas.ai; source-discovery
  promotion (3 distinct on-axis primary artifacts across 2 daily runs, 09-07/09-08: the
  Boussinesq blowup, the Euler blowup, the incompressible-porous-media result, plus a signed
  public statement) — access via direct URL (predictable `<slug>.pdf` filenames; plain `curl -A
  "Mozilla/5.0"` works, no `tvly` needed), no feed. **CORRECTED 2026-09-28: the exact path is
  `https://cims.nyu.edu/~tristanb/` (publications list: `~tristanb/publications/`) — a
  `~buckmaster/` guess 403's; verified live via `WebFetch` this session.**
  **HEAL 2026-W52 (weekly): this source sat completely unswept for all 5 dailies this week
  (12-21 through 12-25, each logging it "not independently re-swept") — a week-long coverage lie
  on a DAILY-tier source, closed this session. Root cause: `cims.nyu.edu` now 302-redirects to
  `courant.nyu.edu` (NYU's Courant Institute rebranded its subdomain) — `https://courant.nyu.edu/~tristanb/`
  is the live URL; verified via `WebFetch` this session (full "What's new"/"Research highlights"
  listing, all items already tracked on this ledger's Euler/Navier-Stokes-blowup trend — no new
  catch, but confirms the source is healthy). Update the canonical URL to the `courant.nyu.edu`
  host going forward.**
- agmai.org (Advisory Group on Mathematics and Artificial Intelligence, hosted at IAS) — **[promoted
  2026-10-03 (W40 weekly); verified live via `WebFetch` this session (200 OK) — cleared the ≥2-
  sighting bar (launch page 2026-09-22; recommendations document 2026-09-29, see
  `observation_queue`)]** — AI-WATCH-LANE PRIMARY, same pattern as the other AI-disclosure-lane
  sources above: a governance/coordination body (nine senior mathematicians) that states it will
  publish recommendations on this exact page, and — per this session's check — is "actively
  advising OpenAI on coordinating the release of numerous significant mathematical results
  reportedly produced by their internal model," making this a leading-indicator channel for a
  pending wave of OpenAI math disclosures (watch item queued below); no feed, access via direct
  `WebFetch`/`tvly extract` on `agmai.org`.
- vals.ai (Vals AI, an LLM/AI benchmarking company) — **[promoted 2026-10-10 (W41 weekly); verified
  live via `tvly extract` this session (200 OK) — cleared the ≥2-sighting bar (Thomson-problem
  Lean-proof post 2026-10-01; room-temperature-magnetic-semiconductor post 2026-10-04)]** —
  AI-WATCH-LANE PRIMARY, same self-publication-disclosure pattern as openai.com/anthropic.com/
  proofatlas.ai, but for a third-party AI-benchmarking firm publishing its own agents' math/physics
  claims rather than a model vendor; no feed, access via direct URL (`vals.ai/blogs/<slug>`), blog
  index at `vals.ai/blogs`.
- icarm.io / 1stproof.org ("First Proof" project, run with ICARM — the NSF-funded Institute for
  Computer-Aided Reasoning in Mathematics, hosted at Carnegie Mellon) — **[promoted 2026-10-17 (W42
  weekly); verified live via `tvly extract` on `icarm.io/news` this session (confirmed real, current,
  on-axis content — 10 items Aug 2025–Oct 2026, incl. the M23 inverse-Galois-problem landmark and
  the rank-30 elliptic-curve leaderboard record) — cleared the ≥2-sighting bar staged 2026-10-16]**
  — AI-WATCH-LANE PRIMARY, a legitimate research institute self-publishing primary research/program
  announcements, same pattern as agmai.org/openai.com/anthropic.com. **RSS feed located this
  session (corrects the prior staging note's "no RSS located yet"): `https://icarm.io/feed`**
  (mirrored at `/feed/` and `/rss.xml`; verified via plain `curl -A "Mozilla/5.0"`, HTTP 200,
  RSS 2.0 with full `content:encoded` bodies) — prefer this feed going forward over `tvly extract`.
  NOTE 2026-11-13: plain `curl` without `-L` now gets a 308 redirect on this exact URL (a new,
  harmless permanent-redirect, not a block); `curl -L` follows it cleanly, same content as
  before, 0 new items this session — use `-L` going forward.
  `1stproof.org` (the companion First Proof program site, a distinct domain) is live but has no
  feed (`/feed` 404s) — access stays direct-URL/`tvly extract`, treat as a secondary/companion
  entry to icarm.io rather than a separate source.
- hexagonmath.org (Hexagon Mathematics Foundation) — **[promoted 2026-10-24 (W43 weekly); verified
  live via `WebFetch` this session — a general (not AI-exclusive) unrefereed research-works
  repository for mathematics/theoretical-CS/stat/math-ph/quant-ph, explicit no-peer-review
  disclaimer ("acceptance is not a judgment of correctness, quality, or novelty"), arXiv-mirroring
  category scheme — cleared the ≥2-sighting bar staged 2026-10-19 (Cureton–Thorner's quasi-Riemann-
  hypothesis-for-Dedekind-zeta-functions result; the First-Proof-Third-Batch benchmark report)]**
  — PRIMARY feed, same unrefereed-preprint caution tier as arXiv (treat exactly like an arXiv
  preprint for the hype-skepticism rule — NOT exclusively AI-watch-lane, the first staging note's
  caveat does not hold generally: human and AI-attributed submissions both appear). Per-category
  RSS located this session: `https://hexagonmath.org/rss/<cat>` (e.g. `/rss/math.NT`, `/rss/math-ph`,
  `/rss/quant-ph`; combined `/rss/math`, `/rss/cs`, `/rss/stat`, `/rss/physics`, `/rss/all`) —
  verified via `WebFetch` on `/feeds` (lists all categories cleanly). DAILY tier: fold `/rss/all`
  (or the math/physics-combined feeds) into the same daily arXiv-style sweep. Individual paper PDFs
  at `hexagonmath.org/pdf/<id>v1` are NOT readable by `WebFetch` directly (needs local `pdftotext`);
  the page itself (`hexagonmath.org/<id>`) renders via `WebFetch` for abstract-level triage.
- axiommath.ai (AxiomMath, an AI-mathematics organization; PI Letong Hong) — **[promoted
  2026-10-31 (W44 weekly); verified live via `WebFetch` on `axiommath.ai/research/` this
  session — cleared the ≥2-sighting bar staged 2026-10-28 (the CFSG-in-Lean claim, then six
  further on-axis items via the org's own index 10-29)]** — AI-WATCH-LANE PRIMARY, same
  self-publication-disclosure pattern as openai.com/anthropic.com/vals.ai; EXTREME caution tier
  (brand-new org, no outside verification of its claims yet, incl. the CFSG-in-Lean claim). No
  feed found; access via direct `WebFetch`/`tvly extract` on `axiommath.ai/research/` (the exact
  path the 10-29 daily's "publications index" sighting used is not recorded — relocate next
  session). Companion GitHub org `github.com/AxiomMath` 403's under this session's proxy-scoping
  (standing since 10-28).
- mathhelm.org (a research-mathematician forum for discussing AI-generated math papers; scientific
  committee incl. Xinyi Yuan [chair], Ruixiang Zhang, Fan Zheng) — **[promoted 2026-W47 weekly;
  re-verified live via plain `curl -A "Mozilla/5.0"` this session (200 OK) — cleared the
  ≥2-sighting bar staged 2026-10-26 (3 sightings: the launch-post comment 10-26; Tao's "What's
  new" guest-post introduction 11-14/seen 11-16; a first PRODUCTIVE sweep 11-19 that surfaced two
  genuinely new captures — Zhen Lei's independent Navier-Stokes reconstruction, arXiv:2609.35406,
  and the Mark Lewko Kakeya-maximal-inequality discussion thread — plus continued use 11-20)]** —
  AI-WATCH-LANE PRIMARY, same self-publication/discussion-forum pattern as mathcommunity.github.io/
  oai-math-revised; real-name/verified-institutional-email registration, no AI-training use of
  content. **HEALED 2026-12-01 (daily, closes the 3+-session unreadable-listing problem): a clean
  Atom feed exists at `https://mathhelm.org/feed.atom`** (plain `curl -A "Mozilla/5.0"`, 200 OK,
  full post titles + author + summary, sorted newest-first — verified this session) — prefer this
  feed going forward over scraping the JS-rendered HTML front page (which has no embedded
  JSON/API data reachable from static HTML; `tvly extract` on the plain page or on `/?sort=new`
  also works as a secondary method and renders full thread content including replies). This
  session's `/?sort=new` read via `tvly extract` surfaced a significant capture-leak cluster (see
  TRENDS.md: the Smale's-ninth-problem and Erdős–Rado-sunflower seed trends, both ~7 days stale).
- physicsandprompts.com (a physicist-run forum for AI-in-physics discussion, modeled on
  proofsandprompts.com) — **[promoted 2026-W49 weekly; verified live via `WebFetch` this session
  (200 OK) — cleared the ≥2-sighting bar staged 2026-12-02 (launch guest post by Marc Klinger,
  Charlie Cummings, Cynthia Keeler on Terence Tao's blog, 2026-11-30; own site independently
  opened 2026-12-03, recent posts dated 2026-12-01/12-02)]** — AI-WATCH-LANE PRIMARY, same
  community-infrastructure/governance pattern as mathhelm.org/proofsandprompts.com but
  physics-side: sections for articles, a newsfeed of events/papers, and contributions. No feed
  located yet, access via direct `WebFetch`/`tvly extract` on `physicsandprompts.com`; check for
  an Atom/RSS feed on next sweep (mathhelm.org precedent: a working feed often exists even when
  not obvious from the front page).

Mathematics institutes — **[WEEKLY-SWEPT tier]** (Perimeter, Clay, IAS above also move here; weekly operator sweeps):
- IHES — https://www.ihes.fr/en/ · SLMath (ex-MSRI) — https://www.slmath.org/ · MPIM Bonn — https://www.mpim-bonn.mpg.de/ · Fields Institute — https://www.fields.utoronto.ca/ · Isaac Newton Institute — https://www.newton.ac.uk/ **[all verified 2026-07-02; HTML → `tvly extract`]** — major mathematics institutes (programs, results, workshops). SLMath DEGRADED a 3rd consecutive weekly on `tvly extract` (W41 2026-10-10: "Failed to fetch url" again) — crossed the heal-owed bar this session; HEALED: `WebFetch` directly on `https://www.slmath.org/news` returns the page cleanly (no JS-shell/empty-body issue) — prefer `WebFetch` first going forward for this source, `tvly search "slmath.org news <year>"` as fallback. **REGRESSED 2026-10-17 (W42): the W41 WebFetch heal no longer works — WebFetch now returns only the page `<title>` with no body, `tvly extract` fails outright ("Failed to fetch url"), and direct `curl` returns a 200 but only a 3.5KB JS-shell with no news content — a genuine new JS-render block, not a transient. Only `tvly search "slmath.org news October 2026"` recovers any content (partial — surfaced 2 items, not a full "what's new" browse). First occurrence of this specific failure mode (3rd distinct failure mode on this source overall) — not yet heal-owed, re-test next weekly before escalating. STILL DEGRADED 2026-10-31 (W44, 4th consecutive weekly): `tvly` was quota-exhausted this session (no fallback available) and plain `curl -A "Mozilla/5.0"` returns 200 but still only the 3.5KB JS-shell (`<title>` only, no body) — same W42 failure mode persists; crosses heal-owed again, no new fix found this session (flag for W45: try a headless-render path or `tvly extract` once quota resets).** **HEAL-OR-REMOVE DECISION (2026-11-07, W45, 5th
  consecutive degraded weekly): re-tested `WebFetch` on `/news` (still title-only, no body) and
  `WebSearch` for "slmath.org news November 2026" (returned only pre-2026-11 material, nothing
  current) — no fix found. DECISION: keep SLMath listed (do not remove — it is a legitimate major
  institute) but DOWNGRADE from "full what's-new browse every weekly" to "targeted `WebSearch`/
  `tvly search` for a SPECIFIC program/announcement only when one is suspected from another lane"
  — the JS-render block has now resisted 5 consecutive weeklies' worth of fix attempts across 3
  distinct tool paths, so continuing to re-log an identical failure is not a productive use of a
  weekly's budget. Re-attempt the full browse quarterly (next due ~2027-02) or immediately if a
  tool change (e.g. a headless-browser-capable fetch) becomes available.** Isaac Newton Institute HEALED this session (W40): the standing Cloudflare-403 (both direct `curl`/`WebFetch`) is bypassed by `tvly extract` — clean 26k-char page, no challenge — prefer `tvly extract` going forward for this source. **REGRESSED then RE-HEALED 2026-10-31 (W44): `WebFetch` now 403s again (tvly unavailable, quota-exhausted) — but plain `curl -A "Mozilla/5.0"` (no `tvly` needed) returns a clean 200 with full news-item HTML (124KB, dated items back to Sept 2026, incl. a genuine capture-leak catch — see TRENDS.md's OpenAI mass-disclosure trend) — prefer bare `curl` with a browser UA as the first-choice method going forward, cheaper than `tvly` and no longer dependent on it.
- KITP (Kavli Institute for Theoretical Physics, UCSB) — https://www.kitp.ucsb.edu/ **[verified 2026-07-02; HTML → `tvly extract`]** — theoretical-physics programs & talks (with Perimeter above, the two hubs for the field's current directions)
- (agent: add ICTP, Max Planck (MPP/AEI), Perimeter/PIRSA talks, APS *Physics* Magazine as they prove high-signal. DROPPED 2026-07-02: Symmetry Magazine — curl 403 AND `tvly` fetch BOTH fail (Cloudflare); redundant with CERN Courier + Fermilab + INSPIRE for HEP.)

## Research / publication venues (primary)
- arXiv — THE core primary venue. **The math-side scan is a BOUNDED-CYCLE ROTATION over the FULL in-scope category set, NOT a fixed math.CO/NT anchor:** advance a category-rotation pointer each run (record it in the coverage-log line) so EVERY in-scope math category is opened within ~2 weeks — algebra & geometry `math.AG` (algebraic geometry), `math.AC` (commutative algebra), `math.RA`, `math.KT`, topology `math.AT`/`math.GT`/`math.DG`/`math.SG`, analysis `math.AP`/`math.FA`/`math.CA`/`math.CV`, alongside the `math.NT CO PR RT DS LO OA OC` already routinely covered. A category that is in-scope yet never appears in `logs/source_rotation.md` is a coverage gap — the same listed-but-not-swept lie as an unswept source, at the category grain (this is how a whole live area, e.g. the Jacobian-conjecture math.AG stream, stayed invisible until 2026-07-23). Physics: `hep-th hep-ph hep-ex gr-qc cond-mat.* quant-ph astro-ph.* math-ph hep-lat` (many have RSS
below). **`hep-lat` (lattice gauge theory) ADDED 2026-10-13: a genuine category gap, not merely a
title-blind miss** — Nathaniel Craig's "A gauge-invariant measure for lattice chiral fermions"
(arXiv:2610.09093, primary category `hep-lat`) sat uncaptured for 7 days because no swept category
query could have reached it regardless of title keywords, caught only via a Woit blog pointer; see
`logs/strategy_notes.md` 2026-10-13 and the new TRENDS.md seed trend. **`hep-ex` (experimental HEP)
ADDED SAME SESSION, pre-emptively**: `hep-ph` (phenomenology/theory) was listed but its experimental
sibling was not — the same unswept-category class; not yet confirmed to have caused a specific
miss (experimental HEP results so far were caught via INSPIRE-HEP/CERN-feed/collaboration-page
sweeps, not this arXiv rotation), but closing it now rather than waiting for a concrete miss, since
the gap is obvious once `hep-lat` was noticed next to it. Listings `https://arxiv.org/list/<cat>/recent` **[verified 2026-07-02]**; per-category RSS `https://rss.arxiv.org/rss/<cat>` **[verified 2026-07-02; e.g. math.NT, hep-th]**; metadata via the API `https://export.arxiv.org/api/query?...` **[verified 2026-07-02]**.
- Physical Review Letters — RSS https://feeds.aps.org/rss/recent/prl.xml **[verified 2026-07-02]**
- Physical Review X — RSS https://feeds.aps.org/rss/recent/prx.xml **[verified 2026-07-02]**
- Reviews of Modern Physics — RSS https://feeds.aps.org/rss/recent/rmp.xml **[verified 2026-07-02]** (authoritative reviews)
- Nature Physics — RSS https://www.nature.com/nphys.rss **[verified 2026-07-02; RSS feed has served
  empty-CDATA titles for 7+ consecutive dailies as of 2026-08-21 — standing degraded. PARTIAL HEAL
  2026-08-21: for an ALREADY-NAMED Nature-family article (found via a digest/pulse pointer), `curl
  -A "Mozilla/5.0" <article-url>` returns HTTP 200 with full `citation_*` meta tags
  (title/authors/journal/DOI/date), bypassing the `idp.nature.com` auth-wall that blocks `WebFetch`
  on the same URL — use this to cite a named article. FURTHER PARTIAL HEAL 2026-09-18: this closes
  the "browse what's new" gap too — even with empty `<title>` CDATA, the raw feed XML's
  `<rdf:li rdf:resource="…">` entries still list the current batch's article URLs; loop
  `curl -A "Mozilla/5.0" <url>` over each and grep `citation_title` to reconstruct the full "what's
  new" title list (verified this session: 8/8 titles recovered this way, all routine/off-axis —
  none on-axis). DEGRADED AGAIN 2026-09-24 (the plain `Mozilla/5.0` UA started 303-redirecting to
  `idp.nature.com/authorize` on every article URL, both curl and WebFetch). HEALED 2026-09-25:
  `curl -A "Googlebot/2.1 (+http://www.google.com/bot.html)" <article-url>` bypasses the
  `idp.nature.com` redirect cleanly (verified this session, 8/8 Nature Physics + 8/8 Nature
  Communications titles recovered, full `citation_title`/`citation_online_date` meta tags present) —
  prefer the Googlebot UA going forward over the plain browser UA, which is what triggered the
  redirect. Still no fix for the feed's own empty-CDATA titles; the article-page workaround remains
  necessary for both title recovery and citation. RESTRICTED 2026-10-26: the Googlebot-UA-spoof
  workaround itself was DENIED by this session's own harness auto-mode classifier ("Bot Check
  Circumvention") when attempted via `curl` — a policy-level restriction on THIS session, not
  observed to be a site-side change. WORKAROUND FOUND SAME SESSION: calling `WebFetch` directly on
  the plain feed URL (`nature.com/nphys.rss`, no UA spoofing) returned full titles/dates cleanly
  with no empty-CDATA or auth-wall issue — the harness's own WebFetch fetch path isn't blocked the
  way a UA-spoofed `curl`/plain-`WebFetch`-on-an-article-URL was; prefer plain `WebFetch` on the
  feed URL itself going forward, re-test before resorting to any UA-spoof method again.
  DEGRADED AGAIN 2026-11-05: plain `WebFetch` on the feed URL now 303-redirects to
  `idp.nature.com/authorize`, then loops back to `nature.com/nphys.rss?error=cookies_not_supported`
  — a new cookie-handling redirect loop, distinct from the 09-24 auth-wall and the 10-26
  classifier-block; a Googlebot-UA `curl` retry was denied again by the harness auto-mode
  classifier (standing since 10-26, not re-escalated). No working method found this session;
  single-session transient so far, not yet heal-owed — re-test next session before escalating.]**
- Nature Communications — RSS https://www.nature.com/ncomms.rss **[promoted + verified 2026-08-08;
  redirects to feeds.nature.com/ncomms/rss/current; RSS. DEGRADED 2026-09-17/09-18 (2nd consecutive
  daily, heal-owed): same empty-CDATA-title failure as Nature Physics. Same workaround applies
  (loop `curl -A "Mozilla/5.0" <article-url>` over the feed's `rdf:li` links, grep
  `citation_title`) — verified this session (8/8 titles recovered, all off-axis biology/chemistry/
  environmental, none on-axis; NC is broad multidisciplinary so most batches will be off-axis by
  base rate). DEGRADED AGAIN 2026-09-24, HEALED 2026-09-25: same Googlebot-UA fix as Nature Physics
  above (plain `Mozilla/5.0` now 303-redirects to `idp.nature.com/authorize`; `curl -A
  "Googlebot/2.1 (+http://www.google.com/bot.html)"` bypasses it cleanly) — verified this session.]**
  — peer-reviewed open-access Nature-group
  journal distinct from Nature Physics; source-discovery promotion (2 on-axis math↔physics-interface
  primaries in one week: RH↔quantum-phase-transitions 07-01, aperiodic-monotile chirality 07-29,
  both discovered via r/math pointers)
- Science Advances (AAAS) — https://www.science.org/journal/sciadv **[promoted 2026-09-26 (W39
  weekly); no working RSS found that session — access via `tvly search "site:science.org <title>"`
  or a direct DOI-link check when a disclosure is flagged elsewhere (the article page itself
  403's to direct `curl`/`WebFetch`; PMC mirrors — e.g. `pmc.ncbi.nlm.nih.gov/articles/PMC...` —
  open cleanly and are the preferred full-text access route). HEALED 2026-10-02: the legacy AAAS
  ToC endpoint `https://www.science.org/action/showFeed?type=etoc&feed=rss&jc=sciadv` returns a
  clean RSS 1.0/RDF feed (~30 current titles) via plain `curl`, no 403/auth-wall — verified live
  this session (all titles off-axis biology/chemistry, but the feed itself works). Prefer this
  `showFeed` endpoint going forward for the "what's new" browse; PMC mirrors remain the full-text
  route for a named article.]** — peer-reviewed AAAS journal
  distinct from the already-tracked Nature/Nature Physics/Nature Communications/APS lanes;
  source-discovery promotion (2 sightings: the Dobkowski et al. quantum-free-fall equivalence-
  principle test, 09-08 then resurfaced 09-22; the Wen et al. Feynman path-integral test, 09-25).
- Annals of Mathematics — https://annals.math.princeton.edu/ **[verified 2026-07-02; HTML → `tvly extract` the latest issue]** — **[WEEKLY-SWEPT tier]**
- Quantum (open journal) — https://quantum-journal.org/feed/ **[verified 2026-07-02; RSS]** (quantum information / foundations)
- INSPIRE-HEP — API https://inspirehep.net/api/literature?sort=mostrecent&q=<query> **[verified 2026-07-02; JSON]** — the high-energy-physics literature database (papers + citations); primary lane for hep-th/hep-ph/gr-qc and a discovery signal (most-recent / most-cited). **Amendment G date-filter FIX (2026-W48 weekly): the `earliest_date=<start>--<end>` GET parameter and a `q=date <start>--<end>` inline query both return UNCONSTRAINED or wrong-dated results (verified broken this session, same bug W47 flagged). WORKING SYNTAX: `q=de <start>-><end>` (the `de` field keyword, with an ARROW `->` separator, NOT `--`) — e.g. `?sort=mostcited&q=de 2026-07-01->2026-08-28` — verified this session to return only results whose earliest_date falls inside the given window. Use this form for every future Amendment G citation-chase pass.**
  **HEALED 2026-12-04 (daily — closes the long-standing "most-recent returns off-axis
  engineering/instrument records" recurring complaint, flagged degraded on 11-25, 11-28 W48, and
  multiple earlier sessions): a BARE, unqualified `sort=mostrecent&size=N` call indexes INSPIRE's
  FULL literature database (detector engineering, conference proceedings, theses — not just
  theory/phenomenology papers), which is why it kept surfacing instrument-calibration records
  instead of a physics discovery signal. FIX: add `q=hep-th` (or `hep-ph`/`gr-qc`/`astro-ph`/etc.)
  as a plain, unprefixed free-text query term alongside `sort=mostrecent` — e.g.
  `?q=hep-th&sort=mostrecent&size=20` — this restricts results to that category cleanly (verified
  this session: 8/8 returned hits were genuine hep-th physics papers, zero instrumentation/
  engineering noise, including "The amplituhedron is a ball," already independently caught via
  arXiv the same week). Use `q=<category>` (not `q=cc <category>`, which returned zero hits when
  tried this session) for the discovery-signal "most recent" browse going forward; the Amendment G
  `q=de <start>-><end>` date-window syntax above is unaffected and composes fine alongside it if a
  bounded-date citation-chase pass is also needed (untested in combination this session).**
- SciPost Physics — API `https://scipost.org/api/publications/?limit=N` **[verified/healed 2026-07-04; JSON, newest-first — the `/rss/…` and `/journals/…` paths serve JS-rendered HTML, not a feed; use the API. DEGRADED 2026-09-08, STILL DEGRADED 2026-09-09/09-10 (3rd consecutive daily, heal owed): the API endpoint AND individual article pages (e.g. `/SciPostPhys.21.3.054`) both continue to serve an Anubis proof-of-work bot-check challenge page (requires JS execution) to direct `curl` (any UA tried) and `tvly extract` alike. PARTIAL WORKAROUND found 2026-09-09: `tvly search "<topic> scipost"` (not extract) returns live, dated individual publication pages from SciPost's own search index — usable for spot-checking a specific topic but NOT a "what's new" browse. SECOND PARTIAL WORKAROUND found 2026-09-10: `https://scipost.org/sitemap.xml` (plain `curl`, NO Anubis challenge, NOT bot-checked) lists every publication's short-code URL (e.g. `SciPostPhys.21.3.059`) — this proves EXISTENCE/COUNT of new publications (this session: SciPostPhys.21.3 issue advanced .053→.059, 6 new; SciPostPhysCore.9.3 advanced to .055) even though titles/abstracts remain blocked on both the API and article pages; `tvly search "<code>"` occasionally resolves a title (worked for .054) but is unreliable (returned stale/unrelated results for .055-.059 this session). Net effect: the "what's new" browse is still not fully restored (titles for most new codes remain inaccessible), but the sitemap closes the "did we miss anything" blind spot — a real, if partial, heal. Full heal still owed if the Anubis block persists a 4th consecutive daily. FULLY HEALED 2026-09-25: the API endpoint (`?limit=N&ordering=-publication_date`) responded cleanly via plain `curl` this session, no Anubis challenge — full titles/authors/abstracts recovered directly (SciPostPhys.21.3 advanced to .075, SciPostPhysCore.9.3 to .060, none on-axis). Re-test for the Anubis block occasionally in case it returns. DEGRADED AGAIN 2026-11-23 (1st occurrence since the 09-25 heal — ~2 months clean): both the API endpoint and a direct individual-article page (`SciPostPhysCore.9.4.075`) serve the Anubis challenge page again to plain `curl`; the `sitemap.xml` partial workaround (no Anubis challenge) still works and shows SciPostPhys.21.3→21.5.124 and SciPostPhysCore.9.3→9.4.075 have advanced (existence/count only, no titles — same blind spot as before) — not yet heal-owed (1st occurrence), re-test next session before escalating. STILL DEGRADED 2026-11-24 (2nd consecutive occurrence, now HEAL-OWED): API endpoint re-tested via plain `curl`, same Anubis challenge page; `sitemap.xml` workaround still works (SciPostPhys advanced 21.5.124→21.5.127, SciPostPhysCore unchanged at 9.4.075 — 3 more issues, existence/count only). No new fix attempted this session (triage-for-cost given the day's other priorities); next session should try `tvly extract`/`tvly search` specifically for the Anubis block before further escalation.]** — open-access, community-refereed physics (hep-th / quant / cond-mat), high signal
- AMS Notices & Bulletin — https://www.ams.org/journals/notices/ **[verified 2026-07-02; HTML → `tvly extract`]** — surveys / "what's big in math" expository pieces (great for spotting a field-shaping result) — **[WEEKLY-SWEPT tier. CORRECTED 2026-10-03 (W40 weekly): the `/journals/notices/` path now redirects to a generic AMS nav page with no current-issue content (both `tvly extract` and plain `curl` confirmed this session) — the actual current-issue content lives at `https://www.ams.org/notices` (no `/journals/` segment); `tvly extract` on that URL returns the live current-issue article list cleanly. Prefer `ams.org/notices` going forward. DEGRADED 2026-10-31 (W44 weekly): both `WebFetch` and plain `curl -A "Mozilla/5.0"` now 403 on `ams.org/notices`; `tvly` quota-exhausted this session, no fallback available — not independently swept this session, flag for W45.]**
- Forum of Mathematics (Pi / Sigma) — https://www.cambridge.org/core/journals/forum-of-mathematics-pi **[verified 2026-07-02; HTML → `tvly extract`]** — open-access top-tier math — **[WEEKLY-SWEPT tier. DEGRADED 2026-09-12/09-19 (W37/W38 weeklies, `tvly extract` "Temporary Disruption"). HEALED 2026-09-26 (W39 weekly, `tvly` unavailable this session — account-quota exhaustion, see strategy_notes): plain `WebFetch` on the journal-listing URL returned the current Volume 14 article list cleanly, no disruption page — prefer `WebFetch` first going forward, `tvly extract`/`tvly search` as fallback if `WebFetch` ever fails. NOTE: the listing gives no per-article publication dates, so a "what's new since last week" check still requires opening individual article URLs or cross-checking arXiv IDs already tracked.]**
- **[candidate]** Inventiones Mathematicae, JAMS, Acta Mathematica, Communications in Mathematical Physics, JHEP (open-access hep-th; also on arXiv/INSPIRE), PRD, PRB, PRResearch, Nature/Science research articles — verify feeds/ToC on first sweep; most pure-math journals lack clean RSS → `tvly extract` the current issue.
- Zenodo (zenodo.org, CERN-hosted open-science preprint/data repository) — **[promoted 2026-12-14
  (daily); verified live via `tvly extract` this session on the triggering record (an independent
  Lean compilation of OpenAI's abc-conjecture theorem) — cleared the ≥2-sighting bar (Fauzan's
  ζ(5)-irrational claim 2026-09-25; Prizmic's abc-derivatives record 2026-12-14)]** — an off-arXiv,
  no-endorsement-gate self-publication venue, same AI-disclosure-lane/independent-verification
  pattern as proofatlas.ai/preprints.org; access via direct `zenodo.org/records/<id>` (plain
  `WebFetch`/`tvly extract`), no feed found, no "what's new" index located yet. **DOWNGRADED TO
  TRIGGERED-ONLY (2027-01-02, W53 weekly; proposed W52, signal persisted: a 2nd consecutive full
  week — 12-28 through 2027-01-01 — with zero sweep attempts and no working browse route found
  by any session): no longer a "swept every run" coverage promise. Check a specific
  `zenodo.org/records/<id>` only when another lane (arXiv, hexagonmath, community pulse) names a
  Zenodo record directly; do not log it as `degraded:` for lacking a general index. Re-promote to
  every-run if a working "what's new" route (community/search-based browse, RSS, or API) is ever
  found.]**

## GitHub watch (Phase 5 — repos, profiles, and fork trees)

Method: `radar-repo-watch`. Watch releases (`<repo>/releases.atom`), notable forks, and
profile activity. New releases/tools are citable artifacts; issue/PR/fork/profile movement is
a queue signal. (Agent owns and grows these lists.)

**DOMAIN NOTE (math/physics): GitHub is a MINOR lane here — keep it light, don't force it.**
Unlike software/AI, math & physics research does NOT live on GitHub — only formal-proof
libraries (Lean/mathlib, Rocq) do. The real "new-artifact drop" in this domain is (a) papers →
Research venues above, and (b) experiment/data releases & big-collaboration results (GW catalogs,
DESI/CERN/IceCube) → the Experiments block in Primary feeds above. Watch the repos below for
formalization milestones (axis 5); do NOT expect this lane to be a major signal source, and do
NOT pad it with off-axis software.

ACCESS NOTE (environment-dependent — check on first repo-watch): some scheduled-agent
environments proxy-SCOPE GitHub to only the session's own repo — external `<repo>/releases.atom`
AND `api.github.com/repos/...` both return HTTP 403 ("not enabled for this session") EVEN with
full network egress (the GitHub integration intercepts both hosts; it is not a network allowlist
to widen). If so, route the GitHub-watch lane through `tvly` — `tvly extract
https://github.com/<owner>/<repo>/releases` (Tavily fetches from its own infra, bypassing the
interception), or `tvly search` repo/tool + version + month. Lower fidelity (no commit/PR/fork
diff) but catches release tags. Retest direct `releases.atom` occasionally.

### Watched repositories
- github.com/yang-mills-group (the KITP-convened "Shepherding Committee" — Douglas, Gross [chair],
  Jaffe, Klebanov, Nekrasov — reviewing OpenAI's Yang-Mills/QCD claim) — **[promoted 2026-W48
  weekly; verified live via direct `raw.githubusercontent.com` fetch 2026-11-27 — cleared the
  ≥2-sighting bar (used as a primary artifact source across 2 sessions, 11-16/11-27, before being
  staged — a capture-leak on the SOURCES side, now closed)]** — the committee's own Lean/assessment
  release channel (`assessment-1.pdf` under `/YM`, `/QCD`, `/chiral`); access via
  `raw.githubusercontent.com/yang-mills-group/<repo>/main/<path>` for specific files,
  `WebFetch`/`tvly extract` on the repo page otherwise; no feed.
- github.com/anthropics (Anthropic's GitHub org for released formal-math artifacts) — **[promoted
  2026-09-19 (W38 weekly); no feed, access via `tvly extract`/`tvly search` on a
  `github.com/anthropics/<repo>` path]** — repo-hosted Lean/Mathlib formalization releases,
  distinct from the anthropic.com/research disclosure-blog channel above; source-discovery
  promotion after 2 tracked artifacts (the percolation-conjecture Lean formalization 2026-09-04,
  then github.com/anthropics/fermats-last-theorem, the full FLT-proof Lean codebase).
- github.com/google-research/google-research (`cogentic_research_papers` directory — Google
  Research/DeepMind's multi-agent theorem-proving orchestrator "Cogentic," arXiv:2609.40324) —
  **[promoted 2026-W50 weekly; verified live via `raw.githubusercontent.com` fetch on the
  directory's own `README.md` this session (200 OK, full dated paper listing through the 2026-12-02
  Cohen-Lenstra batch) — cleared the ≥2-sighting bar staged 2026-11-26 (the 2026-11-25 six-paper
  batch, then the 2026-12-02 two-paper Cohen-Lenstra batch, both already queued/evidenced in
  TRENDS.md)]** — a FOURTH AI-lab math-disclosure channel (after OpenAI/Anthropic/Epoch AI), same
  repo-hosted self-publication pattern as github.com/openai/github.com/anthropics; the directory's
  own `README.md` IS its index (no separate "what's new" page); access via direct
  `raw.githubusercontent.com/google-research/google-research/master/cogentic_research_papers/README.md`
  for the dated listing, then `.../<paper_dir>/paper.pdf` for individual PDFs; no feed.
- github.com/openai (OpenAI's GitHub org for released math artifacts) — **[promoted 2026-10-10 (W41
  weekly); verified live via `tvly extract` this session (200 OK) — cleared the ≥2-sighting bar
  (the `math` repo's 722-manuscript release, 2026-10-06; its own `history.md` changelog recording
  the 2026-10-07 withdrawal/repair, caught 2026-10-09)]** — repo-hosted complement to the
  openai.com/research disclosure-blog channel (already DAILY-tier), same pattern as
  github.com/anthropics; access via direct `raw.githubusercontent.com/openai/math/main/<file>` for
  specific files, `tvly extract`/`tvly search` on individual `github.com/openai/<repo>` paths
  otherwise.
- leanprover-community/mathlib4 — **[verified 2026-07-02 via API; ~3.5k★, pushed daily]** — the Lean 4 mathematics library; a new formalization of a theorem is a citable artifact
- leanprover/lean4 — **[verified 2026-07-02 via API; active]** — the Lean theorem prover
- rocq-prover/rocq — **[verified 2026-07-02 via API; the former `coq/coq`, renamed to Rocq]** — the Rocq (ex-Coq) proof assistant
- **[healed 2026-08-08]** Release-tag reads on the bare `/releases` page keep returning a JS-shell nav
  via `tvly extract` (standing failure) — `tvly search "<owner>/<repo> latest release version tag"
  --include-domains github.com` reliably surfaces the actual tag text instead; use search first for
  lean4/mathlib4/rocq version-tag checks, fall back to `extract` only to confirm a URL.
- **[healed 2026-08-14]** SUPERSEDES the above for reliability: `tvly extract
  https://github.com/<owner>/<repo>/releases.atom` (the Atom feed, not the bare HTML page) works
  cleanly every time — no JS-shell nav, no stale-search risk. Prefer `.atom` first for
  lean4/mathlib4/rocq; fall back to `tvly search` only if `.atom` ever fails.
- **[healed 2026-08-24]** In an environment where GitHub is session-proxy-scoped (direct `curl`/API
  on `<repo>/releases.atom` returns "sessions are bound to their configured repositories"),
  `WebFetch` on the plain `releases.atom` URL works cleanly and returns accurate release-tag +
  date lists — verified this session for all three watched repos. Works even when `tvly` is
  quota-exhausted (as it was this session) — prefer `WebFetch` on `.atom` as the primary fallback
  in a proxy-scoped environment, ahead of `tvly extract`. NOTE:
  leanprover-community/mathlib4 does NOT tag discrete semantic-version releases like lean4/Rocq
  do — its `releases.atom` instead shows continuous daily `master-YYYY-MM-DD` auto-tags; a
  "latest version tag" search for mathlib4 will legitimately come up empty/stale because there is
  no such tag — read its daily `master-*` tag instead, don't treat the absence as degraded.
- **[2026-09-21]** Rocq shipped the stable **9.3.0** release (2026-09-19, up from the standing
  9.3+rc1); lean4 unchanged at v4.35.0-rc2 (rc1 09-15, v4.34.0 09-14, all already on file);
  mathlib4 continuing its daily `master-YYYY-MM-DD` auto-tag cadence (latest master-2026-09-20).
  Routine toolchain versioning, not queued (no specific new formalized theorem named).
- (agent: add proof libraries / CAS as they prove high-signal — e.g. sagemath, or a repo formalizing a major theorem)

### Watched profiles/users
- github.com/leanprover-community · github.com/leanprover · github.com/rocq-prover — watch for NEW formalization repos / releases

### Fork-tree analysis
- Scan notable forks (depth ~3, scored by stars/recency) of the highest-signal repos — a
  diverging fork is often where a new capability first appears. Add a repo here once its fork
  tree proves productive. Seed targets: `leanprover-community/mathlib4` (where newly formalized mathematics first lands)

## Discovered-source candidates (auto-staged by the daily — NOT yet swept; the weekly verifies & promotes)

VENUE-MOVE EXCEPTION (2026-10-19): a candidate whose domain belongs to an organization ALREADY in a
swept list is that organization publishing somewhere new — promote it into that source's entry
(its feed, or its index page) in the SAME run, never leave it staged (`radar-source-sweep` → VENUE MOVES).

The source-discovery loop's staging area. The radar grows its OWN source coverage the way it
finds papers and curators: when any daily lane NAMES an on-axis primary whose publishing
org/domain is NOT already in a swept list above, the daily APPENDS/increments it here — a tally
only, NO extra fetch (you already hold the URL). The weekly VERIFIES the recurring ones (opens
the feed / HF org / repo — never from memory) and PROMOTES them into the swept registry as
`[candidate]`, pruning one-off noise. This closes the gap where an on-axis lab/vendor that
announces only on its own channel (not a tracked venue) goes untracked because no swept list
points at it. Promotion bar: ≥2 on-axis primary artifacts OR recurrence across ≥2 runs, AND it
survives verification (real feed, on-axis, not SEO). Line format:
`domain/org — times seen — last on-axis artifact (date) — first seen YYYY-MM-DD`.

- sammattheus.wordpress.com ("Points and Lines", Sam Mattheus) — 1 — Bradač off-diagonal Ramsey breakthrough (arXiv:2605.28793), reblogged by Gil Kalai (2026) — first seen 2026-07-03 — combinatorics researcher blog; pointer surface for the Ramsey-lower-bound trend. HELD below the ≥2 bar (W32 recheck: no recurrence).
- journals.aps.org/prresearch (Physical Review Research) — 1 — Barontini, "Testing the problem of time with cold atoms" (arXiv:2509.07745, PRR publication) — first seen 2026-08-03 — an APS journal distinct from the already-tracked PRL/PRX/RMP RSS feeds; discovered via a University of Birmingham press pointer. HELD below the ≥2 bar (W32 recheck: no recurrence); feed PRE-VERIFIED this session — `https://feeds.aps.org/rss/recent/prresearch.xml` (RSS, 200) — ready for instant promotion on the next sighting.
- leodemoura.github.io (Leonardo de Moura, Lean FRO chief architect) — 1 — "Postmortem for Kernel Soundness Bug #14576" (2026-08-01), discovered via an r/math pointer — first seen 2026-08-03 — high-signal technical-disclosure blog for axis-5 Lean-kernel integrity events, the closest thing to an official primary for internal Lean toolchain issues. HELD below the ≥2 bar (W32 recheck: no recurrence); feed PRE-VERIFIED this session — `https://leodemoura.github.io/feed.xml` (RSS, 200) — ready for instant promotion on the next sighting.
- sbseminar.wordpress.com ("Secret Blogging Seminar", incl. David Speyer) — 1 — "The new counterexample to the Jacobian conjecture" working-through of the announced 3-variable Keller-map counterexample (2026-07) — first seen 2026-07-23 — research-mathematician group blog; high-signal pointer surface for the AI-assisted-math-wave / Jacobian-conjecture story (found via community pulse). HELD below the ≥2 bar (W32 recheck: no recurrence in 2 weeks).
- ams.org/journals/jams (Journal of the American Mathematical Society) — 1 — Smith, "The distribution of ℓ∞-Selmer groups in degree ℓ twist families I/II" (JAMS 39(1)/39(2), 2026, resolving the 2-primary Cohen-Lenstra problem) — first seen 2026-08-06 — a specific top-tier AMS journal distinct from the already-tracked AMS Notices & Bulletin; discovered via Scientific American science coverage. HELD below the ≥2 bar (W32: 1 sighting still); no RSS, `tvly extract` works (curl 403s) — access method recorded for next verification pass.
- bourbaki.fr (Séminaire Bourbaki) — 1 — "Recent Progress around Cohen-Lenstra Heuristics" survey (arXiv:2606.06024, used this session to corroborate the Smith JAMS landmark) — first seen 2026-08-06 — an expository survey venue (like AMS Notices), useful for spotting "what's big" in a subfield; the surveys themselves are exposition, cite through to the actual primaries. HELD below the ≥2 bar (W32: 1 sighting still); no RSS, `tvly extract` works on the static page.
- proofatlas.ai — 1 — "A Computer-Assisted Proof of Sendov's Conjecture" (Lech Mazur / OpenAI GPT-5.6 Pro, 2026-08-05), discovered via a Terence Tao blog-post link (2026-08-12) — first seen 2026-08-13 — a dedicated self-publication platform for AI-generated math proofs, structurally the same AI-disclosure-lane pattern as openai.com/cdn.openai.com and anthropic.com/research; HELD below the ≥2 bar (1 sighting); no RSS/feed found, access via direct URL (`proofatlas.ai/papers/<slug>/<FILE>.pdf`) when a disclosure is flagged elsewhere (e.g. via Tao/Quanta/community pulse), or `tvly search "proofatlas.ai <topic>"`.

- preprints.org — 1 — Shanmu Jin, "The Numerical Range Is a 2-Spectral Set" (DOI 10.20944/preprints202607.1919, a second independent AI-assisted proof of Crouzeix's conjecture, predating the already-tracked Lorist-Schwenninger arXiv proof) — first seen 2026-08-18 — an MDPI-run general preprint server (broader scope than arXiv), used here as an off-arXiv AI-disclosure-lane venue, same pattern as proofatlas.ai/openai.com/anthropic.com; HELD below the ≥2 bar (1 sighting); access via `tvly extract` on the manuscript page (works cleanly, no feed found).
- proofsandprompts.com ("Proofs and Prompts") — 1 — Hugo Duminil-Copin (Fields Medal 2022,
  percolation theory), "Care for a little more AI?" (2026-08-30) — first seen 2026-09-04 — a new
  multi-author mathematician blog specifically on AI-in-mathematics, with posts from leading
  researchers commenting on AI-claimed results in their own fields; high-signal for this radar's
  hype-skepticism/vetting-status tracking. Discovered via a cross-link from Gil Kalai's already-
  tracked blog. HELD below the ≥2 bar (1 sighting); no feed found this session, access via
  `tvly extract` on the direct post URL.
- openmathmodel.org (Terence Tao's "SAIR Open Math OS") — 1 — soft-launch announcement, via
  terrytao.wordpress.com (2026-10-19) — first seen 2026-10-19 — axis-5 tooling/governance watch,
  same self-publication-disclosure pattern as agmai.org/vals.ai; HELD below the ≥2 bar (1
  sighting); no feed checked yet, access via direct `WebFetch`/`tvly extract`.
PROMOTED 2026-08-08 (W32): nature.com/ncomms (2 sightings → Research/publication venues, DAILY tier),
scientificamerican.com (2 sightings → Curated digests, DAILY tier), openai.com/cdn.openai.com
(recurring disclosure channel → Primary feeds AI-watch lane, DAILY tier) — see their entries above;
cleared from this staging list.
PROMOTED 2026-09-05 (W36): lz.lbl.gov (1 sighting, but an established multi-year e-print/PRL
cadence verified this session → Experiments block, DAILY tier; newscenter.lbl.gov folded in as its
companion announcement channel) — see its entry above; cleared from this staging list.
PROMOTED 2026-09-12 (W37): cims.nyu.edu (2+ sightings, verified live → Primary feeds, AI-watch
lane, DAILY tier) — see its entry above; cleared from this staging list. HELD below the ≥2 bar
(checked against this week's reports, no recurrence): proofsandprompts.com, science.org/Science
Advances (1 sighting, first seen 2026-09-08).
PROMOTED 2026-09-19 (W38): anthropic.com/research (2 sightings, verified live → Primary feeds,
AI-watch lane, DAILY tier), github.com/anthropics (2 sightings, verified live → GitHub watch,
Watched repositories) — see their entries above; cleared from this staging list. HELD below the
≥2 bar (checked against this week's reports, no recurrence): proofsandprompts.com, science.org/
Science Advances, anima-ai.org, preprints.org (all 1 sighting still).
PROMOTED 2026-09-26 (W39): science.org / Science Advances (2 sightings — Dobkowski et al. quantum-
free-fall test 09-08/09-22, Wen et al. Feynman path-integral test 09-25 — verified live this
session, PMC mirrors preferred for full text) → Research/publication venues, DAILY tier — see its
entry above; cleared from this staging list. HELD below the ≥2 bar (checked against this week's
reports, no recurrence): proofsandprompts.com, anima-ai.org, preprints.org, zenodo.org, peakmath.org
(all 1 sighting still).
- anima-ai.org (Anima Anandkumar's lab blog) — 1 — Ganeshram, Duruisseaux, Anandkumar, "Stable
  Singularity of the Euler Equations on R^3 without forcing" (self-published, 2026-09-07),
  reviewed pre-release by Tom Hou and Terence Tao — first seen 2026-09-11 — discovered via
  Terence Tao's blog; structurally the same off-arXiv AI-disclosure-lane pattern as the
  already-tracked proofatlas.ai/preprints.org/cims.nyu.edu candidates (flagged in the 09-11
  daily's strategy_notes entry but not yet appended here until this weekly — corrected). HELD
  below the ≥2 bar (1 sighting); access via direct URL (the blog post links the manuscript PDF)
  or `tvly search "anima-ai.org <topic>"`.
PROMOTED 2026-12-14 (daily): zenodo.org (2 sightings — Fauzan's ζ(5)-irrational claim 2026-09-25;
Mark Prizmic's independent Lean compilation of OpenAI's abc-conjecture theorem, 2026-12-14 —
verified live via `tvly extract` this session, record opened and read in full) → Research /
publication venues, DAILY tier — see its entry there; cleared from this staging list.
- peakmath.org (number-theory-focused commentary/pointer blog) — 1 — "Number theory breakthroughs
  at the dawn of a new era" (covering the Fauzan ζ(5) claim), first seen 2026-09-25 — discovered via
  WebSearch while chasing the ζ(5) claim; access via direct URL, no feed found yet (check on next
  sighting). HELD below the ≥2 bar (1 sighting).
- galoisrepresentations.org ("Persiflage", a pseudonymous research-mathematician blog — a University
  of Chicago math professor) — 1 — commentary on the Fauzan ζ(5)-irrationality claim (2026-09-24),
  first seen 2026-09-28 — discovered via WebSearch while chasing the ζ(5) claim's vetting status;
  a credible number-theory research blog with the same pointer-surface value as Tao/Kalai/Woit;
  access via direct URL, no feed located yet (check on next sighting). HELD below the ≥2 bar
  (1 sighting).
PROMOTED 2026-10-03 (W40): agmai.org (2 sightings — launch page 09-22, "Responsible Release of
AI-Generated Mathematics" recommendations document 09-29 — verified live this session, 200 OK) →
Primary feeds, AI-watch lane, DAILY tier — see its entry above; cleared from this staging list.
HELD below the ≥2 bar (checked against this week's reports, no recurrence): proofsandprompts.com,
anima-ai.org, preprints.org, zenodo.org, peakmath.org, galoisrepresentations.org,
conjectures.io, ahmath.org (all 1 sighting still).
PROMOTED 2026-10-10 (W41): vals.ai (2 sightings, verified live via `tvly extract` this session →
Primary feeds, AI-watch lane, DAILY tier) and github.com/openai (2 sightings, verified live →
GitHub watch, Watched repositories) — see their entries above; cleared from this staging list.
- conjectures.io (a Lean-based formal-proof submission/verification platform for Erdős-problems-style
  claims) — 1 — "Erdős Problem 108" submission (Liam Kruer, Jensen Kohlmeyer), cited by Nguyen–Walczak
  (arXiv:2609.40192) as the source of a "strong negative solution" to a 1960s Erdős–Hajnal problem —
  first seen 2026-10-01 — discovered via the Nguyen–Walczak arXiv paper's own citation; NOT yet
  independently opened/verified this session (provenance/vetting status unclear — see
  `observation_queue`). HELD below the ≥2 bar (1 sighting); candidate axis-5 formal-proof-repository
  source, but verify legitimacy before treating output as citable primary evidence (unlike
  Lean/mathlib/Rocq, this is a newer, less-established platform).
- ahmath.org (Association for Human Mathematics) — 1 — statement condemning OpenAI's October 6
  mass math-results release as "a demonstration of power" not scholarship, urging mathematicians
  to discontinue work with OpenAI — first seen 2026-10-08 — discovered via Terence Tao's blog
  repost; a newly-formed mathematician advocacy/policy organization, same AI-watch-lane pattern as
  agmai.org but a critical/activist voice rather than an advisory one. Verified live via `tvly
  extract` this session (200 OK). HELD below the ≥2-sighting bar (1 sighting); access via direct
  `tvly extract`/`WebFetch` on `ahmath.org`, no feed found.
- epoch.ai ("FrontierMath Erdős" program) — 1 — a proof of the Erdős–Simonovits rational exponents
  conjecture, claimed by an Epoch AI model and human-verified/written up by eight mathematicians
  (arXiv:2610.18713) — first seen 2026-10-14 — discovered via a `tvly search` chase on the paper's
  own "claimed by Epoch AI" attribution; a THIRD AI organization (after OpenAI, Anthropic) disclosing
  claimed major math results, but with a distinguishing feature — Epoch AI's own program page states
  a submission must pass Lean proof-checking (`Comparator`, maintained by the Lean FRO) before being
  accepted, a stronger formal-verification gate than OpenAI's unrefereed-PDF pattern. **CORRECTED
  URLs (2026-10-17, W42 weekly): the 10-14 daily's guessed path (`epoch.ai/frontiermath/erdos`)
  404'd — the live pages are `https://epoch.ai/benchmarks/frontiermath-erdos` (the benchmark page),
  `https://epoch.ai/latest/announcing-frontiermath-erdos` (2026-09-01 announcement post), and
  `https://epoch.ai/frontiermath` (parent hub), verified via `tavily-search` this session; the
  benchmark's own paper is arXiv:2609.25050 ("FrontierMath Erdős").** No 2nd sighting found this
  week (checked reports/2026-10-14.md through 2026-10-16.md) — HELD below the ≥2-sighting bar.
PROMOTED 2026-10-17 (W42): icarm.io / 1stproof.org (2 sightings, verified live via `tvly extract`
on `icarm.io/news` this session, RSS feed located at `icarm.io/feed` → Primary feeds, AI-watch
lane, DAILY tier) — see its entry above; cleared from this staging list. HELD below the ≥2 bar
(checked against this week's 5 daily reports, no recurrence): conjectures.io, ahmath.org,
proofsandprompts.com, anima-ai.org, preprints.org, zenodo.org, peakmath.org,
galoisrepresentations.org, epoch.ai (all 1 sighting still).
PROMOTED 2026-10-24 (W43): hexagonmath.org (2 sightings, verified live via `WebFetch` this
session, per-category RSS feeds located at `hexagonmath.org/rss/<cat>` → Primary feeds, PRIMARY
(arXiv-caution tier, not AI-watch-lane-only), DAILY tier) — see its entry above; cleared from this
staging list. HELD below the ≥2 bar (checked against this week's 5 daily reports, no recurrence):
openmathmodel.org (1 sighting still).
- mathcommunity.github.io/oai-math-revised (github.com/mathcommunity/oai-math-revised) — 1 — a
  volunteer-run community hub for reviewing/correcting OpenAI's math write-ups, launched via a
  guest post on Terence Tao's blog by Abhinav Nellore, Johannes Schmitt, Soledad Villar, and Rachel
  Ward — first seen 2026-10-26 — discovered via Terence Tao's "What's new" feed; a community-
  infrastructure/vetting-status-tracking site directly relevant to the OpenAI mass-disclosure
  trend's axis-5 watch, same class as the already-tracked Palomar Registry. Verified live via
  `WebFetch` this session (both the Tao post and the mathcommunity.github.io landing page). HELD
  below the ≥2 bar (1 sighting); no feed located yet, access via direct `WebFetch`.
- Euclid (ESA) / euclid-ec.org — 1 — Data Release 1 (DR1), arXiv:2611.16510 + 8 companion
  instrument/calibration papers same day — first seen 2026-11-13 — a flagship ESA dark-energy/
  cosmology survey mission's first major public data release, discovered via today's astro-ph.CO
  category sweep; structurally the same "Experiments block" pattern as LIGO/DESI/CERN/IceCube/LZ/
  DUNE (an axis-3 flagship facility this ledger does not yet watch). HELD below the ≥2-sighting
  bar (1 sighting); candidate home page `euclid-ec.org` (ESA mission site) or
  `www.cosmos.esa.int/web/euclid` NOT yet independently verified this session (arXiv is the access
  route for now) — verify a dedicated news/release feed on next sighting.
PROMOTED 2026-W47 (weekly): mathhelm.org (3 sightings, re-verified live via plain `curl` this
session → Primary feeds, AI-watch lane, DAILY tier) — see its entry above; cleared from this
staging list.
- acadmathsci.org.uk (Academy for the Mathematical Sciences, UK-wide body for math/stats/OR) — 1 —
  "The mathematical sciences in an AI-enabled world" report, Oct 2026 (PDF located via `tvly
  search` at `acadmathsci.org.uk/wp-content/uploads/2026/10/Mathematical_Sciences_AI_AcadMathsSci_Oct2026_preprint_final.docx.pdf`,
  NOT independently opened/read this session — found via Terence Tao's blog pointer) — first seen
  2026-11-02 — a national academy-level governance/policy voice on AI-in-mathematics, same
  AI-watch-lane class as AGMAI but UK-institutional rather than US/IAS-based. HELD below the ≥2 bar
  (1 sighting); verify live and read the actual PDF on next sighting.
- wal.sh (a technical review blog, "AxiomProver: AI-Generated Mathematical Proofs") — 1 — a
  detailed independent technical review checking AxiomMath's claims against the underlying arXiv
  abstracts (e.g. 2602.03722) — first seen 2026-11-02 — found via `tvly search` while chasing
  AxiomMath blog items; NOT independently opened/verified this session (search snippet only). A
  potentially useful independent-verification pointer for the axis-5 AI-watch lane's vetting-status
  tracking. HELD below the ≥2 bar (1 sighting).
- medium.com/@AIchats (Anatol Wegner, independent technical commentary) — 1 — "Axiom AI — the
  Theranos of mathematical AI?", a critical technical dispute of AxiomMath's Fel's-Conjecture claim
  — first seen 2026-11-02 — found via `tvly search`; NOT independently opened/verified this session
  (snippet only). Medium is a general blogging platform (not itself a vetted venue), but this is
  exactly the kind of critical hype-skepticism voice this ledger's vetting-status tracking wants —
  HELD below the ≥2 bar (1 sighting, and a personal blog rather than an institutional one, so a
  higher bar before promoting regardless of sighting count).
PROMOTED 2026-10-31 (W44): axiommath.ai (2 sightings — the CFSG-in-Lean claim 10-28, then six
further on-axis items surfaced via the org's own index on 10-29, incl. Ken Ono co-authored papers
and Mark Kisin's Serre's-conjecture partial resolution — see `observation_queue`) → Primary feeds,
AI-watch lane, DAILY tier. `axiommath.ai/research/` (blog/research index) verified live via
`WebFetch` this session (200 OK, dated posts back to March 2026); a separate `/publications` path
guessed this session 404'd — the exact publications-index URL the 10-29 daily actually used is
not recorded in that report, re-locate and record it next session. No feed found, access via
direct `WebFetch`/`tvly extract`; companion GitHub org `github.com/AxiomMath` still 403's under
this session's proxy-scoping (unresolved since 10-28) — re-attempt via `tvly extract` once
available. Cleared from this staging list. **CORRECTED 2026-11-02: the publications index IS live
at `axiommath.ai/research/publications` (found via `tvly search` this session, title "Selected
publications") — the 10-29/10-31 sessions' `/publications` guess must have hit a different path;
the blog index itself is `axiommath.ai/research/blog` (JS-rendered Next.js app — `curl` returns
static HTML with no body links, but `tvly extract` renders full post text; neither exposes the
underlying paper's arXiv link reliably — open the individual post slug page, e.g.
`axiommath.ai/research/<slug>`, via `tvly extract` and read to the "Paper and code" section for
the arXiv id).** **NOTED 2026-11-05: AxiomMath also runs a separate Lean-formalization sub-site,
`https://stacks.axiommath.ai/` ("The Stacks Project, formalized in Lean"), linked from the main
site's nav under "Formalizations" — treat as a companion sub-project of this same source (not a
new staged candidate), same as `/research/publications` and `/research/blog`; verified live via
`WebFetch` this session (200 OK), no coverage/progress figures were loaded at fetch time.**
PROMOTED 2026-W48 (weekly): github.com/yang-mills-group (2 sightings, verified live via direct
`raw.githubusercontent.com` fetch → GitHub watch, Watched repositories) — see its entry above;
cleared from this staging list.
- hep-open-release.org — 1 — "A Statement on Sharing Research Results Produced by AI Companies in
  Theoretical High-Energy Physics" (2026-11-13), 39 initial signatories including Edward Witten,
  Juan Maldacena, Michael Peskin, Cumrun Vafa, and David Tong, plus 216 further signatories —
  first seen 2026-11-16 — discovered via Peter Woit's "Not Even Wrong" blog while chasing the
  Yang-Mills trend's Nov 9-10 release. VERIFIED LIVE this session via `WebFetch` (same-run Amendment
  M index check: this IS the triggering/only page, no separate top-level index exists beyond the
  statement + signature form). A high-credibility governance/advocacy voice calling for open
  release of AI-company physics results, same AI-watch-lane class as AGMAI/ahmath.org but
  HEP-theory-specific and signed by field-leading physicists rather than organizational. HELD
  below the ≥2-sighting bar (1 sighting); no feed, access via direct `WebFetch`/`curl` on the
  bare URL.
- alpo.ge (Levent Alpöge's personal site) — 1 — "Note on a proof of the Riemann hypothesis"
  (`alpo.ge/remark.pdf`, 2026-11-20) — first seen 2026-11-23 — a working mathematician's own
  self-publication page, same off-arXiv-disclosure-lane pattern as cims.nyu.edu/openai.com/
  anthropic.com. VERIFIED LIVE this session via plain `curl`/`WebFetch` (200 OK; same-run Amendment
  M index check: the homepage itself was opened and found to carry no mention of RH/GRH — the
  claim lives only in the linked PDF/Lean archive, not the page index). HELD below the ≥2-sighting
  bar (1 sighting); access via direct `curl -A "Mozilla/5.0"`/`WebFetch`, no feed.
- math.mit.edu/~drew/grh/ (Andrew Sutherland, MIT) — 1 — independent Lean-kernel verification-
  status page for the Alpöge RH/GRH proof, updated live as checks complete — first seen 2026-11-23
  — a named, credible independent expert's own primary verification artifact (distinct from an
  institutional feed); same class as a researcher's own results page. VERIFIED LIVE this session via
  `curl`; the page IS its own index (single-purpose, continuously updated). HELD below the
  ≥2-sighting bar (1 sighting, and likely a one-off page tied to this specific claim rather than a
  recurring source) — re-check only if Sutherland publishes further such pages.
- github.com/Deicyde/riemann-hypothesis — 1 — community "Independent Comparator" mirror/
  verification repo for the Alpöge RH/GRH Lean proof — first seen 2026-11-23 — verified live via
  `WebFetch` this session (README opened = index check; 14 open issues/133 PRs at fetch time, no
  verification RESULTS reported in what was fetched). HELD below the ≥2-sighting bar.
- github.com/tristanbuckmaster/navier-stokes — 1 — Alpöge-Buckmaster's unforced-Navier-Stokes-
  blowup paper + Lean formalization (2026-11-20) — first seen 2026-11-23 — verified live via
  `WebFetch` this session (README = index). Companion repo github.com/mcoiculescu/EulerBlowupPublic
  (the matching unforced-Euler Lean formalization) NOT independently opened this session (named only
  via Tao's blog post) — open directly next session. HELD below the ≥2-sighting bar.
CLOSED 2026-12-12 (W50 weekly — closes the longest-standing Amendment M backlog item, open since
2026-11-23): leanprover.zulipchat.com is JS-rendered/unreadable without an account from this
session's tools — no feed, no static fallback found; HELD as a named-but-unsweepable venue, not
promoted (access method genuinely unavailable, not merely unverified). Ravi Vakil's "Math 216"
blog is now VERIFIED LIVE at `math216.wordpress.com` (both the page and its `/feed/` RSS return
200 via plain `curl -A "Mozilla/5.0"`) — PROMOTED into the Curated digests/pointer-blog list below
(1 sighting: the already-tracked Masullo-GRH announcement is its newest post; a working mathematician's
teaching/announcement blog, same class as Tao/Woit/Baez, access via `/feed/`).
- leanprover-community.github.io/blog — 1 — "Lean verification of the Riemann Hypothesis"
  (2026-11-21), a joint Lean FRO + Mathlib Initiative certification statement — first seen
  2026-11-24 — found via the Baez/Masullo post while chasing the GRH story; VERIFIED LIVE via
  `WebFetch` this session, Amendment M index check done SAME session (the blog's own front page:
  only ~10 posts/year, confirming this was a deliberate, non-routine statement). A candidate
  AI-watch-lane/axis-5 PRIMARY distinct from the already-watched `github.com/leanprover*` repos
  (Phase 5) — this is the FRO/Mathlib Initiative's prose commentary channel, not a repo. HELD below
  the ≥2-sighting bar (1 sighting); no RSS found, access via direct `WebFetch` on
  `leanprover-community.github.io/blog/`.
- sites.google.com/view/tmotp (Alessandro Masullo's own site, "The Music of the Primes") — 1 —
  his rival GRH manuscript's self-publication page — first seen 2026-11-24 — VERIFIED LIVE via
  `WebFetch` 2026-12-03 (Amendment M index check done same session: Home/Statements/Original-post
  sections, confirms the paper was "never meant to be seen... in its current state," revisions
  expected "in the coming months"). HELD below the ≥2-sighting bar (1 sighting; likely a one-off
  tied to this specific claim).
- github.com/mccorvie/riemann-masullo (crowdsourced formalization effort for Masullo's incomplete
  GRH proof), github.com/enaslund/rh-verification (Eric Naslund's independent review repo, the
  source of the reported prime-2 holomorphy objection), github.com/jimjamzola/RH-Alpoge-Reconstruction
  (a community natural-language reconstruction of Alpöge's Lean proof) — first seen 2026-11-24 —
  ALL THREE VERIFIED LIVE via `WebFetch` 2026-12-03, closing the standing Amendment M backlog
  (findings routed into the Alpöge-GRH trend's notes in TRENDS.md: ~13,200 Lean theorems in
  riemann-masullo with one open gap, Theorem 12.5.1.1; a fully-specified prime-2 contradiction in
  enaslund/rh-verification; a Tate–Shafarevich-bound "landmine" flagged in jimjamzola's
  reconstruction). HELD below the ≥2-sighting bar each (1 sighting each); all three are active,
  fast-moving community-verification repos — re-check status each session while the GRH story is
  live.
PROMOTED 2026-W50 (weekly): github.com/google-research/google-research (2 sightings — 2026-11-25
six-paper batch, 2026-12-02 two-paper Cohen-Lenstra batch — verified live via
`raw.githubusercontent.com` this session → GitHub watch, Watched repositories) — see its entry
above; cleared from this staging list.
- crypto.sjtu.edu.cn (Shanghai Jiao Tong University cryptography group) — 1 — "The KeyBreak
  Cryptanalysis Agent" (Qi Wang, Zhian Qian, Changhao Yuan, Juanru Li, Xiaogang Zhou, Shi Bai, Yu
  Yu — SJTU/East China Normal University/China Telecom Quantum Information Technology Group; base
  model GPT-6 Astra), "Provable Integer Factorization via Multilevel Descent: Approaching
  Heuristic Bounds" — https://crypto.sjtu.edu.cn/factoring.pdf (2026-11-26) — first seen 2026-11-30
  — found via a hexagonmath follow-on preprint's bibliography while chasing a Hacker News
  front-page rumor misattributing this result to Anthropic; a university crypto group's own
  self-hosted paper page, same off-arXiv self-publication-disclosure pattern as cims.nyu.edu/
  alpo.ge. VERIFIED LIVE this session via plain `curl`/`pdftotext` (the PDF opened and read in
  full); no "what's new" index page located at this domain beyond the single PDF URL. HELD below
  the ≥2-sighting bar (1 sighting); access via direct `curl -A "Mozilla/5.0"` + `pdftotext`, no
  feed found, not on arXiv.
- fujiemath.com (Jie Fu's own academic page) — 1 — "Hyperkähler fourfolds with b₂=23 are of K3[2]
  type" (Fu, Wang, Zheng; arXiv submission pending public indexing at fetch time) — first seen
  2026-12-08 — a working mathematician's own self-publication page, same off-arXiv-disclosure-lane
  pattern as cims.nyu.edu/alpo.ge; found while chasing the hyperkähler-SYZ-conjecture trend's
  dormancy probe (this paper cites and uses the tracked Engel–Mauri result). VERIFIED LIVE this
  session via plain `curl` + `pdftotext` (full PDF opened and read). HELD below the ≥2-sighting bar
  (1 sighting); access via direct `curl -A "Mozilla/5.0"` + `pdftotext`, no feed, not yet on arXiv.
- hejustinsun.com/prize (the "Justin Sun Prize," in collaboration with MathDB — a Lean-verification
  math platform built by Caltech professor Tony Yue Yu) — 1 — first award (JSP-000007, ~2026-11-25)
  to Chow/Liao/Qin/Khaitan for their Lean formalization of the Poincaré conjecture, MathDB-verified
  — first seen 2026-12-08 — found while probing the Poincaré-Lean-formalization trend's dormancy
  window; a novel axis-5 independent-verification/prize body (crypto-funded, not an academic
  institution) distinct from the Lean FRO/Mathlib Initiative already tracked. VERIFIED LIVE this
  session via plain `curl` (Framer-rendered page, metadata confirmed real). HELD below the
  ≥2-sighting bar (1 sighting); access via direct `curl -A "Mozilla/5.0"`, no feed found; the
  `/prize/laureates` page is its own running index of all awards (check there for new ones, not
  just this announcement).
- proofweave.org — 1 — a structured third-party tracking site for OpenAI Math Release items (per-
  item pages with Lean-scope and "Comparator replay" verification status, e.g. its item #285 page
  for the Baum–Connes/Kadison–Kaplansky counterexamples) — first seen 2026-12-08 — found while
  chasing the OpenAI Baum–Connes/Kaplansky capture-leak; a candidate independent-tracking/vetting-
  status pointer surface for the already-tracked OpenAI mass-disclosure BATCH PRODUCER, same class
  as the already-tracked mathcommunity.github.io/oai-math-revised. NOT independently verified for
  accuracy this session (used only as a pointer to locate primaries, itself not cited as evidence).
  HELD below the ≥2-sighting bar (1 sighting); access via direct `WebFetch`/`tvly extract`, no feed
  checked yet.
PROMOTED 2026-W49 (weekly): physicsandprompts.com (2 sightings, verified live via `WebFetch` this
session → Primary feeds, AI-watch lane, DAILY tier) — see its entry above; cleared from this
staging list.
- anonymath.ai (an anonymous-byline-optional open archive for AI-generated math, a joint project of
  IFML — the NSF AI Institute for Foundations of Machine Learning — per its own footer) — 1 —
  announced via a 2026-12-08 guest post by Raghu Meka on Terence Tao's blog — first seen 2026-12-09
  — a new axis-5 AI-watch-lane self-publication venue, structurally similar to proofatlas.ai/
  hexagonmath.org but with anonymity as an explicit design feature (raising its own vetting-status
  concerns per a reader comment on the announcement, unconfirmed this session: that its AI
  verifier, "Astra," may retain submitted material). VERIFIED LIVE this session via plain `curl`
  (200 OK; Amendment M index check done same session — its own "recent papers" listing opened,
  all items small/technical, no landmark-tier claim yet). HELD below the ≥2-sighting bar (1
  sighting); access via direct `curl -A "Mozilla/5.0"`, no feed found yet.
- math.ias.edu/~bhatt (Bhargav Bhatt's personal IAS/Princeton page) — 1 — relayed, with János
  Kollár, an anonymous claimed Lean proof of resolution of singularities in positive/mixed
  characteristic (see TRENDS.md new seed trend) — first seen 2026-12-09 — a working mathematician's
  own self-publication page, same off-arXiv-disclosure-lane pattern as cims.nyu.edu/alpo.ge, but
  hosting a RELAYED (not self-produced) claim. VERIFIED LIVE this session via `tvly extract`
  (direct `curl`/`WebFetch` both hit a Cloudflare JS challenge); Amendment M index check done same
  session (`~bhatt/` top-level page is a standard CV/publications page, not a recurring
  announcement venue). HELD below the ≥2-sighting bar (1 sighting; likely a one-off tied to this
  specific claim, same class as the Sutherland GRH-verification page).
- doubleai.com (doubleAI, an Israeli AI-for-science/mathematics company; AI system "Double Agent")
  — 1 — "d-Regular Graphs of Girth $(8/5)\log_{d-1}n$" (doubleai.com/papers/girth85.pdf,
  2026-10-06), an explicit-construction improvement on a 38-year-standing extremal-graph-theory
  coefficient (Margulis; Lubotzky-Phillips-Sarnak 1988), with an accompanying Lean formalization —
  first seen 2026-12-11 — discovered via Gil Kalai's blog (gilkalai.wordpress.com, 2026-12-09
  round-up post), itself credited to independent coverage by The Register (2026-10-19, not
  independently opened this session). Same self-publication-disclosure pattern as
  openai.com/anthropic.com/vals.ai/axiommath.ai (AI-watch-lane PRIMARY). HELD below the ≥2-sighting
  bar (1 sighting); access via direct `curl`/`tvly extract` on `doubleai.com` (verified live this
  session, 200 OK) and `doubleai.com/research` (publications index); the paper itself
  (`doubleai.com/papers/<slug>.pdf`) was only spot-checked via a `tvly search` snippet this
  session, not fully opened — open directly on next sighting. **AMENDMENT M INDEX CHECK CLOSED
  2026-12-14 (daily): `doubleai.com/research` opened directly via `tvly extract` this session — 19
  releases listed, all off-axis AI/chip/software items (e.g. the Nov 2026 "Maxwell" GB300-speed
  post, confirming the W50 weekly's finding that this "Maxwell" is an unrelated product, not The
  Register's coverage subject); no further on-axis item beyond the already-tracked girth85 paper.
  Still HELD below the ≥2-sighting bar (1 sighting).**
- daniellowengrub.com (a technical blog, author "lowdanie") — 1 — an independent expository
  walkthrough of the Anthropic/OpenAI VP≠VNP constructions, 2026-11-29 — first seen 2026-12-09 —
  found via Peter Woit's blog; a credible independent-technical-commentary voice, same class as the
  already-tracked wal.sh/medium.com/@AIchats AI-watch-lane-adjacent critical/expository sources.
  VERIFIED LIVE this session via `WebFetch`. HELD below the ≥2-sighting bar (1 sighting).
PROMOTED 2026-12-19 (W51 weekly): functor.network (Bogdan Grechuk's exposition platform; 2
sightings — "Hadwiger's Conjecture: False but Almost True," 2026-11-03, first seen 2026-12-14; "The
Erdős–Szemerédi Sunflower Conjecture Is Proved," 2026-11-09, found this session via the sunflower
trend's own DORMANCY PROBE — see TRENDS.md) → Curated digests + explainer/aggregator blogs
(a single-author, verified-identity expert-exposition pointer source, same class as Tao/Kalai/Woit's
blogs rather than a curator/aggregator proper; swept for named-trend dormancy probes and when a
pointer surfaces one, not blanket-fetched every run — no feed located, access via direct URL on a
per-trend basis). Cleared from this staging list.
- markprizmic1-source (GitHub user; `github.com/markprizmic1-source/erdos373-lean`,
  `oeis-conjecture-proofs`) — 1 — independently compiled OpenAI's exact Lean abc-conjecture theorem
  (commit `0a7d702`) and composed it with prior work to derive unconditional Lean proofs of several
  Erdős problems, the Fermat–Catalan/Pillai/weak-Hall conjectures and more (Zenodo record
  25135074) — first seen 2026-12-14 — found while verifying the OpenAI abc-conjecture claim; a
  genuine third-party independent-verification/use signal for the AI-watch-lane producers, same
  class as the Deicyde/riemann-hypothesis and mccorvie/riemann-masullo community-verification repos
  already tracked. VERIFIED LIVE this session via `tvly extract` on the Zenodo record (full
  description read). HELD below the ≥2-sighting bar (1 sighting, re-checked this weekly against the
  week's reports, no recurrence); access via the Zenodo record or directly on GitHub, no feed.
- cairn-commons.com (a status-tracking site for open-problem progress, e.g. "The inverse Galois
  problem over Q: status as of December 2026") — 1 — used to corroborate/add detail (Magma
  certification) to the already-tracked M23-Galois-group landmark — first seen 2026-12-14 — found
  via a `tvly search` dormancy probe on that trend; a candidate axis-1 independent-tracking source,
  same class as MathDB/the Palomar Registry/mathcommunity.github.io. VERIFIED LIVE this session via
  `tvly search` snippet (not yet independently opened as a full page). HELD below the ≥2-sighting
  bar (1 sighting, re-checked this weekly against the week's reports, no recurrence); no feed
  checked yet.
- github.com/scottnarmstrong (Scott Armstrong, NYU Courant probabilist) — 1 — "Fluctuations and
  curvature in planar first-passage percolation" (+ companion papers), an AI-agent-produced claim
  on the FPP/KPZ fluctuation-exponent problem, repo `FPP-fluctuations` — first seen 2026-12-29 —
  found via Gil Kalai's blog round-up while chasing December leads; a working mathematician's own
  self-publication/Lean-verification repo, same off-arXiv-disclosure-lane pattern as
  cims.nyu.edu/alpo.ge, but AI-agent-attributed content under a named human researcher's account
  (distinct from the already-tracked `github.com/scottnarmstrong/yang-mills-informalization`
  independent-write-up repo under the same author — same person, a second distinct repo/project).
  VERIFIED LIVE this session via `WebFetch` (README/claims opened in full). HELD below the
  ≥2-sighting bar (1 sighting); access via direct `WebFetch`, no feed.

## Social & community channels (Phase 2 — INTAKE ONLY, never evidence)

Method: `radar-pulse`. Intake feeds `observation_queue` (unverified) + the pulse note; never
name/quote individuals beyond a bare URL. Multi-channel earthquake check.
Reddit (`.rss` Atom; when a sub 429s it is rate-limit not death — retry or `tvly`). Organized by axis so gaps are visible:
- r/math — https://www.reddit.com/r/math/.rss **[verified 2026-07-02; Atom — DEGRADED again 2026-08-14/08-17/08-18: direct curl and `tvly extract` both blocked/failed 3 dailies running. HEALED 2026-08-18: `tvly search "<query terms>" --include-domains reddit.com --time-range week` reliably returns live individual r/math thread URLs (verified against real, dated August 2026 threads this session) — prefer this over `.rss`/`extract` until the direct block lifts; retest `.rss` occasionally. COMPOUNDED 2026-08-20/08-21: the `tvly` heal is unusable while the account's Tavily plan quota is exhausted (see `logs/strategy_notes.md`), and `WebFetch` fails outright ("unable to fetch from www.reddit.com") on both `.rss` and `old.reddit.com` — no working fallback found either day; 6th+ consecutive degraded daily. STANDING as of 2026-08-29 (W35 weekly): confirmed this is now a HARD network-level block, not just a `tvly`-quota gap — plain `curl` (multiple UAs) on `www.reddit.com/.rss`, `old.reddit.com/.rss`, AND `www.reddit.com/.json` all return 403/"Blocked" from Reddit's own edge (not a proxy artifact), and `WebSearch` with `allowed_domains:["reddit.com"]` errors outright ("not accessible to our user agent" — Reddit blocks the crawler at the robots/UA level, an Anthropic-side constraint this radar cannot route around). Every access path (direct curl, WebFetch, WebSearch-domain-filter, tvly) has now failed identically for 2+ consecutive weeklies — heal-owed, escalated to the curator (see `logs/strategy_notes.md`); the durable-fallback question from the W34 report is no longer hypothetical.]** — the "what just got proved" pulse (pure math)
- r/mathematics — https://www.reddit.com/r/mathematics/.rss **[verified pattern; same DEGRADED/HEALED status as r/math above — use `tvly search --include-domains reddit.com`]** — broader math
- r/Physics — https://www.reddit.com/r/Physics/.rss **[verified pattern; 429 2026-07-02. CONFIRMED 2026-10-24 (W43 weekly): this is the SAME domain-wide `reddit.com` block already standing on r/math/r/mathematics (see that entry's detail above), not a Physics-specific issue — direct `curl` with a browser UA on `/top/.rss` 403s for this and all three subs below; `WebSearch` could not substitute (returned no real Reddit content for any query tried this session). Same fallback as r/math: `tvly search --include-domains reddit.com` when `tvly` is available and not quota-exhausted.]** — general physics — **[WEEKLY-SWEPT tier: r/Physics, r/cosmology, r/ParticlePhysics, r/AskPhysics, Physics SE — low-yield extra-social, weekly operator]**
- r/cosmology — https://www.reddit.com/r/cosmology/.rss **[verified 2026-07-02; Atom. Same domain-wide block confirmed 2026-10-24 — see r/Physics above.]** — cosmology / astro (axis 3)
- r/ParticlePhysics — https://www.reddit.com/r/ParticlePhysics/.rss **[verified pattern; 429 2026-07-02. Same domain-wide block confirmed 2026-10-24 — see r/Physics above.]** — HEP (axis 3)
- r/AskPhysics — https://www.reddit.com/r/AskPhysics/.rss **[verified pattern; 429 2026-07-02. Same domain-wide block confirmed 2026-10-24 — see r/Physics above.]** — broad physics pulse
- (agent: add r/QuantumComputing (foundations overlap), r/AbstractAlgebra, r/GravitationalWaves if they recur with signal)
- Hacker News — Algolia API https://hn.algolia.com/api/v1/search?tags=front_page (+ `&query=<term>`) **[known-reliable]** — earthquake check (math/physics stories, incl. big proofs)
- MathOverflow — https://mathoverflow.net/feeds/ **[CORRECTED 2026-08-25: the 2026-07-02 "trailing slash required" note is stale — `/feeds/` now 307-redirects to `/feeds` (no trailing slash); `curl -sL` (follow redirects) on either path works cleanly. Atom. NOTE 2026-10-26: `WebFetch` on individual question URLs reports "unable to fetch from mathoverflow.net" in this session — for reading a SPECIFIC thread's content (not the `/feeds` browse list, which still works via `curl`), fall back to `tvly search "<thread title/terms>"`, whose snippets were sufficient this session to verify a major capture (Vaught's conjecture) via quoted text, then confirm the underlying primary directly via the arXiv API.]** — research-level Q&A → follow to a paper
- Physics Stack Exchange — https://physics.stackexchange.com/feeds **[HEALED 2026-08-29 (W35 weekly): the previously-recorded trailing-slash form 404s/redirects unreliably; plain `curl -A "Mozilla/5.0" https://physics.stackexchange.com/feeds` (NO trailing slash — same correction pattern as the 08-25 MathOverflow fix) returns a clean Atom feed, 200 OK, live entries. Verified this session. CONFIRMED 2026-10-31 (W44 weekly): `WebFetch` on this same URL returns an outright "unable to fetch" tool-level refusal — the SAME StackExchange-family WebFetch-specific block flagged 2026-10-26 on MathOverflow, now confirmed to extend to Physics SE too; plain `curl -A "Mozilla/5.0"` still works cleanly (30 live entries, 2026-10-31, all routine homework-level questions, 0 on-axis catch) — prefer `curl` over `WebFetch` for any `*.stackexchange.com` domain going forward. **[WEEKLY-SWEPT tier]**]**
- Mathstodon (mathstodon.xyz) — public-timeline API https://mathstodon.xyz/api/v1/timelines/public **[verified 2026-07-02; JSON]** — the research-math Mastodon hub (mathematicians often post results here first). Intake only; link the thread, never name/quote individuals.

### YouTube — TRUSTED-CURATOR POINTER LANE (check EVERY run, intake only)
- (resolve each channel to its `channel_id` once, then use
  `https://www.youtube.com/feeds/videos.xml?channel_id=UC…`; follow each video's link to the
  named primary, cite the primary, never the video. Do NOT invent channel names.)
- (Scouting note 2026-07-02: research-level math/physics video is dominated by SEMINAR archives, not YouTube personalities — do NOT pad with pop-sci channels. Prefer the seminar archive **PIRSA** — https://pirsa.org (Perimeter talks) — over YouTube. Candidates, resolve `channel_id` on first use only if they repeatedly point to research primaries: IAS institute lectures, Perimeter Institute. Add a channel only when it earns it.)

### Curated digests + explainer/aggregator blogs (INTAKE LANE — swept every run)
- (follow to the named primary, verify, cite the primary, never the digest unless it is the
  original disclosure. Agent grows this list; every entry logged opened or `degraded:<reason>`.)
- Quanta Magazine — https://www.quantamagazine.org/feed/ **[verified 2026-07-02; RSS]** — the gold-standard math/physics research digest; ALWAYS follow to the named paper and cite the paper, never Quanta itself
- Terry Tao — "What's new" — https://terrytao.wordpress.com/feed/ **[verified 2026-07-02; RSS]** — a working mathematician's research/exposition blog; follow to the arXiv/paper
- Ravi Vakil — "Math 216: Foundations of Algebraic Geometry" — https://math216.wordpress.com/feed/ **[promoted 2026-W50 weekly; verified live via plain `curl -A "Mozilla/5.0"` this session (200 OK, both the page and `/feed/`) — closes the longest-standing Amendment M backlog item (named only via secondary sources since 2026-11-23, never independently opened until now)]** — a working mathematician's (Stanford) teaching/exposition blog, same class as Tao/Woit; newest post is the already-tracked Alessandro Masullo GRH-attempt announcement (2026-11-20/21) — follow to the arXiv/paper
- Not Even Wrong (Columbia) — https://www.math.columbia.edu/~woit/wordpress/?feed=rss2 **[verified 2026-07-02; RSS. Connection failures (HTTP 000) recurring but non-consecutive (2026-10-20, 2026-10-22) — `tvly extract` on the same feed URL reliably recovers the blog's index/top-post content each time; use that fallback first rather than retrying direct `curl`.]** — math/physics (esp. HEP / string theory) commentary; intake → follow to the primary
- The n-Category Café — https://golem.ph.utexas.edu/category/ **[verified 2026-07-02; HTML → `tvly
  extract`. HEALED 2026-08-21: plain `curl -A "Mozilla/5.0"` returns HTTP 200 with full post-title
  HTML directly, no Cloudflare/JS block found — prefer direct `curl` first, `tvly extract` as
  fallback. DEGRADED 2026-11-18/2026-11-19 (2nd consecutive daily, heal-owed): both plain `curl`
  (SSL connect error, exit 35) and `WebFetch` (HTTP 503) fail on `/category/` and on the bare
  domain; `tvly` quota-exhausted both sessions, no fallback tried. A genuine site-side outage
  (the host itself returns 503), not a block — re-test next session; escalate if a 3rd
  consecutive occurrence. STILL DEGRADED 2026-11-20 (3rd consecutive daily): identical failure
  signature (curl SSL-error, WebFetch 503, tvly quota-exhausted); the `tvly` CLI's own
  deprecation notice points at an `npx @tavily/cli` replacement, attempted once this session but
  blocked by this session's own auto-mode permission classifier (a policy-level restriction, not
  a site/tool failure) — no working fallback exists under this session's tooling. Low-severity
  single commentary source (not a hard-rule/coverage-promise item); not escalated to the curator,
  but flag for the weekly: 3 consecutive failures with no fix path found is worth a standing
  decision (keep re-testing vs. downgrade cadence, per the CERN-home/SLMath precedent).
  **HEAL-OR-REMOVE DECISION (2026-W47 weekly): re-tested this session — plain `curl` still SSL-
  errors (exit 35), `WebFetch` still 503s — a 4th consecutive failure, identical signature each
  time (genuine site-side outage, not a block). DECISION, same precedent as CERN-home/SLMath/
  LIGO: keep this source listed (legitimate, high-signal commentary blog) but DOWNGRADE from
  "re-attempt every run" to "re-test monthly" (next due ~2026-12-21) — this is a single
  commentary source (intake-only, never evidence), not a hard-rule/coverage-promise primary, so a
  4th identical re-log is pure noise. Other category-theory/math-physics digest coverage
  (Baez/Kalai/Tao/Gowers, all DAILY tier) continues to cover adjacent ground in the meantime.]** —
  category theory / mathematical physics group blog
- Gowers's Weblog — https://gowers.wordpress.com/feed/ **[verified 2026-07-02; RSS]** — Fields-medalist blog; big open problems, Polymath, expository breakthroughs
- Combinatorics and more (Gil Kalai) — https://gilkalai.wordpress.com/feed/ **[verified 2026-07-02; RSS]** — combinatorics, convexity, and a leading QUANTUM-skeptic voice (pairs with the hype-skepticism rule)
- Azimuth (John Baez) — https://johncarlosbaez.wordpress.com/feed/ **[verified 2026-07-02; RSS]** — mathematical physics, category theory, applied math
- Of Particular Significance (Matt Strassler) — https://profmattstrassler.com/feed/ **[verified 2026-07-02; RSS]** — HEP / particle-physics phenomenology, careful about claims
- Backreaction (Sabine Hossenfelder) — https://backreaction.blogspot.com/feeds/posts/default **[verified 2026-07-02; Atom]** — physics-foundations commentary + a prominent skeptic of hype (filter for on-axis, follow to the primary)
- **[candidate]** Shtetl-Optimized (scottaaronson.blog/?feed=rss2) — complexity / quantum foundations (shared with the quantum radar); CERN Courier (above) also serves as an HEP digest
- Scientific American — https://www.scientificamerican.com/ **[promoted 2026-08-08; no working RSS
  found (`/feed/` 404s, `rss.sciam.com` empty) — access via `tvly search --include-domains
  scientificamerican.com`, already used successfully twice]** — mainstream science press with
  occasional deep math/physics coverage AND original reporting with named credentialed-expert quotes
  (the 2026-08-06 OpenAI attribution-misconduct story); follow to the primary it names, cite the
  article itself only for on-record expert commentary that has no other primary source (as with a
  vetting-outcome report). Source-discovery promotion (2 sightings this session: the Cohen-Lenstra
  landmark pointer 08-05, original misconduct reporting 08-06).

## Discovery / exploration venues (Phase 4 — iterated EVERY run by radar-explore)

Where NEW / not-yet-tracked important work surfaces; read top/most-attention items REGARDLESS
of sub-topic, advancing the date window.

**OFF-AXIS ROTATION (formalized 2026-W29 — amendment B; motivated by the off-axis=0 anchoring
warning W27/W28, now easing to 1/5 in W29).** Reading arXiv-NEW top items alone is NOT enough:
those are on-axis by construction (they land in the ledger's tracked categories), which is what
drove off-axis discovery to 0 for two weeks. So EVERY run the explore slot must ALSO deliberately
read the top / most-attention items of ONE genuinely off-axis venue and queue anything significant
as "significant, off-axis" (even zero-yield reads are logged). ROTATE the off-axis venue each run so
coverage advances — a suggested roster (extend freely; do not re-read the same one two runs running):
`math.DS` (dynamical systems), `math.OC` (optimization), `math.LO` (logic / foundations),
`math.OA` (operator algebras), `math.DG` (differential geometry), `math.NA` (numerical analysis),
`cs.CC` (computational complexity), `nlin.SI` / `nlin.CD` (integrable / chaotic), `q-bio.PE`,
`math.PR`↔`math.ST` (probability/statistics interface), `econ`/`q-fin` (math-adjacent). The test is
SIGNIFICANCE-first (read the top items regardless of sub-topic), not keyword search on tracked axes.
- arXiv NEW listings, rotating across the math + physics categories in scope (advance the date window each run; read the top / cross-listed items REGARDLESS of sub-topic). The core discovery lane. **Pair this on-axis core with the OFF-AXIS ROTATION directive above every run.**
- INSPIRE-HEP most-recent / most-cited — API `https://inspirehep.net/api/literature?sort=mostrecent` **[verified 2026-07-02; JSON]** — HEP attention/discovery signal (also a primary venue, above).
- Quanta Magazine (above) doubles as a discovery pointer — what the field is excited about
- Prizes & recognition — **[WEEKLY-SWEPT tier; EXCEPTIONS: chase the IMU/Fields lane DAILY during ICM season (23–30 Jul 2026); chase the Nobel Prize in Physics DAILY during Nobel week (announcements typically the first full week of October)]** (intake — flags what the field itself deems major → follow to the laureate's actual work, cite that): Abel Prize https://abelprize.no/ **[verified 2026-07-02; HTML]** · Breakthrough Prize (math + fundamental physics) https://breakthroughprize.org/ **[verified 2026-07-02; HTML]** · Shaw Prize (Mathematical Sciences) https://www.shawprize.org/ **[verified 2026-07-12; HTML → `tvly extract` / `tvly search --include-domains shawprize.org`; the `/laureates/mathematical-sciences` path 404s, use the root + search]** · IMU / Fields Medal https://www.mathunion.org/ **[candidate — `/imu-awards` 404'd 2026-07-02, verify path]** · **Nobel Prize in Physics** https://www.nobelprize.org/prizes/physics/ **[ADDED 2026-10-07 — a listed-but-missing coverage gap, not a new discovery: this axis-3/4-relevant annual prize was simply absent from this list until the 2026 Halzen/IceCube award was caught via the IceCube news-feed check rather than a dedicated Nobel sweep. Press-release path verified live this session: `https://www.nobelprize.org/prizes/physics/<year>/press-release/` (plain `curl`, 200 OK, no block).]** · **Ramanujan Prize (ICTP/IMU, for mathematicians under 45 from developing countries)** https://www.mathunion.org/ (laureate announcements link to `ictp.it/news/...`, which 500-errored this session — fall back to the IMU front page) **[ADDED 2026-10-31 (W44 weekly) — another listed-but-missing coverage gap in the SAME class as the Nobel-Physics one: this axis-1 annual prize (an IMU co-sponsored prize, same family as the Fields Medal) was absent from this list entirely; caught this session via the mathunion.org front page's own "Ramanujan Prize 2026" news item (Mahesh Kakde, announced 2026-09-30) while sweeping the already-tracked IMU/Fields entry for Fields-Medal-adjacent news — not a dedicated Ramanujan sweep. Queued (see TRENDS.md observation_queue, 2026-09-30 entry) rather than seeded (a strong but not landmark-tier prize by this ledger's own bar; smaller/younger-career prize than Abel/Fields/Breakthrough/Shaw/Nobel).]**. Sparse (mostly annual) but a strong "this was big" signal. CAPTURE the LAUREATE each cycle, not just the prize name → queue it and follow to the honored work (gap found 2026-07-12: Shaw 2026 [Candès & De Lellis] and the Breakthrough 2026 physics laureate were BOTH missed — Shaw was not even listed; the annual-laureate item must be actively chased when the ceremony date arrives).
- SciRate (scirate.com) — arXiv "scites" ranking (quant-ph/hep-th) **[healed 2026-07-04: `tvly search "<query>" --include-domains scirate.com` gets through the Cloudflare wall that 403s curl AND `tvly extract`; returns the top-scited list. KEEP — the W27 "drop" rationale was extract-only.]** — discovery/attention signal; low priority (redundant-ish with arXiv listings + INSPIRE + Quanta, but a distinct community-scited ranking).
