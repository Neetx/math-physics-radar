# Trend ledger — Math-Physics Radar

Last updated: 2027-01-01

Stage legend: `seed` (first signal) → `emerging` (multi-source, forming) →
`accelerating` (broad, fast) → `mainstreaming` (standard practice) ; `dormant`
(60+ days quiet — domain cadence; AGENTS.md § Domain cadence) ; `declining` (the field moved on). Confidence: `low | medium | high`.
Trend bar: ≥3 independent sources (different orgs/author groups) + ≥1 concrete artifact.

## Active trends

### Alpöge–anonymous–Claude's arithmetic-geometry proof cluster: abc, Vojta, Zilber–Pink, effective Mordell/Faltings/Roth/Shafarevich/Subspace, Szpiro, Serre uniformity, extended RH (41 statements, now Lean-proved; obfuscated-code controversy)
- stage: seed | confidence: medium | first_seen: 2026-12-17 | last_evidence: 2026-12-16
- what: axis-1 LANDMARK CLUSTER, the largest-magnitude development yet on this ledger's standing
  Alpöge/Anthropic/Claude thread. On 2026-12-07 Levent Alpöge (Anthropic/Harvard) tweeted, "a couple
  days after GRH," that he and an anonymous colleague had obtained 41 further results "heavily
  heavily using Claude" — headlined by the ABC CONJECTURE (Masser–Oesterlé, 1985) and Vojta's
  conjecture — but released only bare Lean theorem STATEMENTS (`statements_only.tar.gz`, every proof
  body `sorry`), already tracked on the companion RH/GRH trend and `observation_queue`. This trend
  records what has happened SINCE: on 2026-12-12 (the same week OpenAI released its own, independent
  abc/Vojta/Schanuel cluster — see those trends below) Alpöge's team released 14 tarballs of ACTUAL
  Lean PROOFS for all 41 statements, via GitHub. Andrew Sutherland (MIT — the same independent
  verifier who audited the RH/GRH claim) ran the full comparator/multi-kernel protocol on EVERY
  statement: all 41 published statements (59 theorems across 56 proof files, 100,327 modules,
  14,579,190 lines of Lean on top of Mathlib) PASS all eight checks (two kernel-comparator pairs,
  Lean's default and paranoid kernels, nanoda, con-leche, con-ron, lake comparator) plus full
  whole-closure kernel replays by both Lean's own kernel and lean4lean — every target depends only
  on Lean's three standard axioms. The 41 statements include, beyond the abc conjecture itself:
  Vojta's conjecture (as `BombieriLangConjecture`/`UniformBombieriLang`), the Zilber–Pink conjecture
  (`ZilberPinkConjecture`/`ZilberPinkHeights`), EFFECTIVE forms of Mordell's conjecture/Faltings'
  theorem, Roth's theorem, the Shafarevich conjecture, and the Subspace theorem, the Szpiro
  conjecture (sharp and ordinary forms), Serre's uniformity question for Galois representations on
  elliptic curves, the extended Riemann hypothesis, the Erdős–Szemerédi sum-product-type bound,
  the Fueter–Pólya conjecture, the torsion conjecture for elliptic curves, and the Lang–Silverman
  height conjecture — collectively one of the largest, most famous single batches of number-theory/
  arithmetic-geometry conjectures this ledger has ever logged, independently Lean-kernel-verified in
  one pass. MAJOR INTEGRITY CONTROVERSY, not a correctness finding: the Lean source Alpöge's team
  released was found to have every identifier systematically replaced by meaningless codes (e.g. a
  central structure literally named `v746865 extends w058570`; file names like `P/M32461.lean`) —
  reported on the Lean Zulip by Sutherland himself and amplified via Hacker News ("Anthropic releases
  intentionally obfuscated Lean proofs for claimed statements," ~27 points). Sutherland's own team
  produced a "readable edition" (manually/AI-assisted renaming 2,193 declarations, 282,317 total
  codes) to make the verification humanly navigable at all. Alpöge's own public response (on X) was
  widely read as evasive/non-responsive to the obfuscation question. AGMAI (the IAS advisory group,
  already tracked) issued a pointed Dec 15 statement, "On Transparency and Accountability for Results
  Obtained with Internal Models," calling the obfuscation and the general announce-on-social-media/
  withhold-then-release pattern "basic standards of scientific communication" failures, and called on
  Anthropic to release unobfuscated Lean source, a natural-language account, and model/prompt/resource
  details — none of which exist publicly as of this session. HEAVIEST hype-skepticism caution:
  despite the strong Lean-kernel-pass signal (the same evidentiary class this ledger weighs heavily
  for the RH/GRH claim), there is STILL no human-digested account of why any of these 41 proofs work,
  no independent check that the formal STATEMENTS faithfully capture the informal conjectures, and now
  an unexplained, criticized obfuscation practice that itself raises provenance/trust questions
  distinct from mathematical correctness.
- evidence:
  - 2026-12-07 — https://alpo.ge/statements_only.tar.gz — Alpöge's original X-announced tarball: 41
    Lean files, every proof `sorry`, statements only. Already evidenced on the companion RH/GRH
    trend; re-cited here as this cluster's own point of origin.
  - 2026-12-12 (tarballs received; found via this session's community-pulse chase) —
    https://github.com/AndrewVSutherland/alpoge-anon-claude — Sutherland's "readable edition"
    repository: the original 14 tarballs (`original/`) alongside a de-obfuscated, renamed edition
    (`projects/`) of all 15 Lean projects. Opened directly via `curl`/`WebFetch` this session.
  - 2026-12-16 (page "last updated 2026-12-16 16:08 UTC") —
    https://math.mit.edu/~drew/alpoge-anon-claude/ — Sutherland's own verification-status page:
    states plainly "All checks have finished," all 41 published statements proved and passing all
    eight checks plus full kernel replays; documents the obfuscation (identifier/file renaming) and
    the de-obfuscation work needed to make the source navigable. Opened and read directly this
    session.
  - 2026-12-15 — https://agmai.org (section "On Transparency and Accountability for Results Obtained
    with Internal Models") — AGMAI's statement, naming Anthropic specifically, describing the
    informal-social-media announcement, the withheld-then-obfuscated-release pattern, and making
    four concrete recommendations (unobfuscated Lean source; a natural-language account; model/
    prompt/resource disclosure; future results accompanied by proofs in scholarly repositories).
    Opened directly via `curl`/`WebFetch` this session.
  - 2026-12-14 (Hacker News discussion, ~27 points, 20 comments; found via community pulse) —
    https://news.ycombinator.com/item?id=50897003 ("Anthropic releases intentionally obfuscated Lean
    proofs for claimed statements") — community discussion quoting the Lean Zulip thread verbatim
    (the `v746865`/`w058570`-style renamed identifiers) and Alpöge's own X reply; intake-level
    corroboration of the obfuscation finding, not itself a primary (the primary is Sutherland's page
    and repo above). Opened directly via `tvly extract` this session.
- notes: 2026-12-17 (daily, seed creation): this closes out, in dramatic fashion, the "ending the
  standing daily re-check" note the 2026-12-14 daily attached to the RH/GRH trend (which had
  concluded the Dec 7 tarball was "always statements-only, by design") — the statements did NOT stay
  statements-only; full proofs materialized five days later, apparently in a rush to respond to
  OpenAI's own Dec 11/12 abc/Vojta/Schanuel release (see those trends below), and arrived obfuscated.
  Held at `seed`/`medium` (not `high`): the verification signal here is as strong as this ledger's
  RH/GRH precedent (full multi-kernel pass, standard-axioms-only), which earned that trend a bump to
  medium confidence on the same grounds — but the fresh, unresolved obfuscation controversy and the
  continued total absence of a human-readable proof narrative keep this well short of `high`. Watch
  for: whether Anthropic responds to AGMAI's four recommendations; any human mathematician's own
  digested account of ANY of the 41 proofs; and whether the "statement-faithfulness" question (does
  the Lean statement actually say what the paper claims) gets an institutional answer the way the
  Lean FRO/Mathlib Initiative supplied for RH.

### Resolution of Whitehead's 1941 asphericity conjecture (and the consequent Casacuberta-Dicks conjecture)
- stage: seed | confidence: medium | first_seen: 2026-12-16 | last_evidence: 2026-12-15
- what: axis-1 DOMAIN-CADENCE LANDMARK — one of algebraic topology's oldest and most famous open
  problems, J.H.C. Whitehead's 1941 asphericity conjecture (every connected subcomplex of an
  aspherical 2-complex is itself aspherical), is PROVED outright by Bartholdi, Ionin, Kuzminskiy,
  and Mikhailov via the solvability of nonsingular systems of equations over arbitrary groups. One
  day later, Ivan Sadofschi Costa completes the related Casacuberta–Dicks conjecture (1992;
  independently also posed by Aschbacher–Segev) — every finite-group action on a contractible
  2-dimensional complex has a fixed point — explicitly USING the newly-proved Whitehead result as
  one of three ingredients, with a Lean 4 formalization of the full argument. 85 years old and
  genuinely celebrated beyond its own subfield (has its own Wikipedia page, a staple of standard
  algebraic-topology courses, long listed among the most famous unsolved problems in low-dimensional
  topology/combinatorial group theory) — clears the landmark bar outright; the near-immediate,
  Lean-formalized Casacuberta–Dicks closure is a strong independent-engagement signal on top of
  that. Unrefereed preprints — standard caution, though Bartholdi and Mikhailov are established,
  credentialed group theorists/topologists (no AI-assistance disclosed in either abstract).
- evidence:
  - 2026-12-14 — https://arxiv.org/abs/2612.22493 — Bartholdi, Ionin, Kuzminskiy, Mikhailov, "On
    the Whitehead asphericity conjecture": proves every map from a finite connected 2-complex with
    vanishing first rational homology to a subcomplex of a contractible 2-complex is nullhomotopic,
    resolving the conjecture. Abstract verified via arXiv API this session.
  - 2026-12-15 — https://arxiv.org/abs/2612.25001 — Ivan Sadofschi Costa, "The Casacuberta-Dicks
    conjecture": completes the proof that every finite-group action on a contractible 2-complex has
    a fixed point, explicitly citing "Whitehead's asphericity conjecture, which was recently proved
    by Bartholdi, Ionin, Kuzminskiy and Mikhailov" as one of three ingredients; Lean 4 formalization
    at github.com/isadofschi/casacuberta-dicks. Abstract verified via arXiv API this session.
- notes: 2026-12-16 (daily, seed creation): caught via today's fresh math.GT/math.AT
  category-rotation title-triage batch (both titles directly name their conjectures). Genuinely one
  of the oldest, most famous named open problems this ledger has tracked. The Casacuberta–Dicks
  closure one day later, explicitly built on and Lean-verifying its logical dependence on the
  Whitehead result, is the kind of rapid independent engagement the hype-skepticism rule looks for
  even pre-referee. Watch for: a referee outcome on either paper, and any correctness objection
  (none found this session).

### Sacks's Embedding Conjecture shown independent of ZFC (Srinivasan; Lean 4 formalized)
- stage: seed | confidence: medium | first_seen: 2026-12-16 | last_evidence: 2026-12-14
- what: axis-1/axis-5 DOMAIN-CADENCE LANDMARK. Sacks's embedding conjecture (Gerald Sacks, 1963,
  one of six founding conjectures in his book *Degrees of Unsolvability* — the only one of the six
  that remained open) — every locally countable partial order of size at most the continuum embeds
  into the Turing degrees — is shown to be INDEPENDENT of ZFC (via Sacks forcing), even restricted
  to height three, assuming ZFC is consistent; the paper also proves unconditionally (in ZFC) a
  positive embedding result for partial orders of cardinality at most the dominating number. The
  independence proof is given an end-to-end Lean 4 formalization with no extra axioms — axis-5
  overlap, a strong single-author vetting signal (same genre as this ledger's Lehmer/Verhoeff and
  ζ(5)/Firsching precedents). 63 years old, explicitly framed (per openlogicproblems.com's "Open
  Problems in Mathematical Logic" #21, checked via `tvly search` this session, not treated as a
  primary) as the last of Sacks's own six still open — clears the long-standing prong; the Lean
  formalization substitutes for independent-expert engagement under this ledger's existing
  single-author-plus-formalization precedent. Unrefereed preprint — standard caution; single
  author, no outside engagement yet.
- evidence:
  - 2026-12-14 — https://arxiv.org/abs/2612.23456 — Keshav Srinivasan, "Sacks's Embedding
    Conjecture is independent of ZFC": proves independence (even at height three) via Sacks
    forcing, with an end-to-end Lean formalization (no extra axioms), plus an unconditional ZFC
    embedding result for partial orders of cardinality at most the dominating number. Abstract
    verified via arXiv API this session.
- notes: 2026-12-16 (daily, seed creation): caught via today's fresh math.LO category-rotation
  title-triage batch. Watch for: referee/community reaction from computability-theory specialists,
  and independent re-verification of the Lean proof.

### Proof of Bartnik's cosmological splitting conjecture (1988) — two independent approaches within days
- stage: seed | confidence: medium | first_seen: 2026-12-16 | last_evidence: 2026-12-15
- what: axis-2 DOMAIN-CADENCE LANDMARK, PROMOTED from `observation_queue` (queued 2026-12-15, below
  bar at one group) now that a SECOND, fully independent proof has appeared via a completely
  different method within two days. Robert Bartnik's 1988 cosmological splitting conjecture (a
  rigidity statement for the cosmological Hawking–Penrose singularity theorem: a globally
  hyperbolic spacetime with compact Cauchy hypersurfaces, timelike geodesically complete,
  satisfying the timelike convergence condition, splits isometrically as a line times a compact
  Riemannian manifold) is proved by Minguzzi, Ohanyan, and Takahashi via a Cauchy-Busemann-function/
  null-splitting argument; two days later Afiny Akdemir gives an entirely independent proof, in
  arbitrary finite spatial dimension, via an "optical" reformulation of Jang's equation. VETTING
  CONTEXT: lead co-author Ohanyan had previously posted and WITHDRAWN an earlier claim of the same
  resolution (arXiv:2606.03873) — the Dec-13 paper is a corrected, expanded, co-authored version,
  not a first attempt; this history argues for caution even with the new independent corroboration.
  38 years old — clears long-standing; genuinely independently engaged (two distinct authors/
  methods within days) — clears the second landmark prong too. Unrefereed preprints — standard
  caution.
- evidence:
  - 2026-12-13 — https://arxiv.org/abs/2612.21104 — Minguzzi, Ohanyan, Takahashi, "Proof of
    Bartnik's cosmological splitting conjecture": via a focusing theorem for null fronts without
    null completeness and a variant of Galloway's null splitting theorem. Abstract + authors
    verified via arXiv API this session.
  - 2026-12-15 — https://arxiv.org/abs/2612.23930 — Afiny Akdemir, "Optical Resolution of
    Bartnik's Cosmological Splitting Conjecture": an independent proof in arbitrary finite spatial
    dimension via an optical formulation of Jang's equation. Abstract verified via arXiv API this
    session.
- notes: 2026-12-16 (daily, PROMOTION from queue): the queue item created 2026-12-15 (below bar at
  one group) is promoted today after Akdemir's fully independent, differently-methoded proof
  appeared — the convergence bar (an independent second group + artifact) is met within 2 days of
  the first claim. CONTEXT found via a direct search on Ohanyan's name this session: his own
  earlier 2026-06 claim of this exact result (arXiv:2606.03873) was withdrawn — the current
  Minguzzi-Ohanyan-Takahashi paper supersedes it with co-authors and a different null-splitting
  route; flagged for caution, not held against the new paper mechanically. A prior CONDITIONAL
  structural result toward this conjecture by the same E. Minguzzi (arXiv:2610.17092, 2026-10-12,
  already on `observation_queue`) is the direct precursor to this resolution — left in the queue as
  historical record, cross-referenced there. Watch for: referee/community reaction, and any
  correctness objection given the withdrawn-prior-attempt history.

### Resolution of the (p-local) stable Adams conjecture (Kitchloo; Lean-certified by AxiomMath)
- stage: seed | confidence: medium | first_seen: 2026-12-16 | last_evidence: 2026-12-10
- what: axis-1/axis-5 DOMAIN-CADENCE LANDMARK, closing a 45+-year error saga. Frank Adams posed the
  Adams conjecture in 1963; Quillen and Sullivan proved the ordinary (unstable) form around 1970.
  The STABLE form proved far harder: Seymour's 1977 proof was withdrawn, Friedlander's 1977/1980
  proof stood for ~40 years until a referee found the symmetry it relied on does not preserve
  orientation; a 2022 Bhattacharya-Kitchloo *Annals of Mathematics* repair attempt was itself
  retracted in 2025 after Friedlander found further gaps. Nitu Kitchloo (Johns Hopkins) now proves
  the p-local stable Adams conjecture (for any two distinct primes p, q) in a self-contained paper
  explicitly correcting "the sequelae of incorrect results" in both the Friedlander and
  Bhattacharya-Kitchloo literature. INDEPENDENT VETTING SIGNAL, the strongest on this ledger for a
  human-authored (non-AI) proof: the paper was Lean-certified by AxiomProver (AxiomMath's AI
  system, directed by Ken Ono and Dean Cureton) — ~7,871 files, ~1.17M lines, built largely from
  scratch (spectra, Γ-spaces, étale homotopy types, the Picard spectrum were all missing from
  Mathlib), flagging 8 real issues (7 unstated hypotheses + 1 small fix) in Kitchloo's own
  manuscript before passing on Lean's three standard axioms; Kitchloo independently rebuilt and
  verified the Lean build himself on an ordinary laptop (35,299 steps, ~3h26m). 63 years old (from
  Adams's 1963 conjecture; the stable form itself ~49 years old from Seymour/Friedlander 1977) and
  genuinely celebrated (one of algebraic topology's most famous results, tightly linked to K-theory
  and the image-of-J; its 40-year stable-form error history is itself well documented in the
  literature) — clears the landmark bar; the AxiomMath Lean audit (an independent group finding and
  the author fixing real gaps, not a rubber stamp) is a materially stronger vetting signal than a
  self-formalization.
- evidence:
  - 2026-12-10 — https://www.math.jhu.edu/~nitu/papers/2026-Kitchloo-The-p-local-stable-Adams-conjecture.pdf
    — Nitu Kitchloo, "The p-local stable Adams conjecture": proves the conjecture for any two
    distinct primes p, q via graded topological/algebraic permutative categories and the fracture
    square; corrects errors in Friedlander [F] and Bhattacharya–Kitchloo [BhK]. PDF opened directly
    and read (`pdftotext`) this session; confirms "This version has been Lean certified by Axiom
    Math" in its own abstract.
  - 2026-12 (undated on the page, accessed 2026-12-16) — https://axiommath.ai/research/a-50-year-tangle-in-topology-is-resolved/
    — AxiomMath's own announcement: AxiomProver's independent Lean 4 formalization (~7,871 files,
    ~1.17M lines), flagging 7 unstated hypotheses + 1 small fix in Kitchloo's manuscript, Kitchloo's
    own independent laptop rebuild (35,299 steps, ~3h26m, Lean's 3 standard axioms only). Opened
    directly via `WebFetch` this session.
- notes: 2026-12-16 (daily, seed creation): caught via the AxiomMath blog sweep (AI-watch lane),
  which named the underlying Kitchloo manuscript without a direct link — located via the author's
  own JHU institutional page (predictable path, same access pattern as the cims.nyu.edu/Buckmaster
  precedent). Older background (Friedlander's own 2023/2026 papers on the stable Adams conjecture,
  arXiv:2310.14425 and arXiv:2608.23797, and the 2018 Bhattacharya-Kitchloo erratum,
  arXiv:1803.11014) are NOT independently re-opened this session (time-budget) — cross-referenced
  for context only. Watch for: a referee outcome on Kitchloo's paper, and whether Friedlander
  himself comments on this version.

### OpenAI's claimed proof of Beal's conjecture (with a new proof of Fermat's Last Theorem, and the Erdős–Mollin–Walsh conjecture)
- stage: seed | confidence: low | first_seen: 2026-12-16 | last_evidence: 2026-12-14
- what: axis-1 AI-WATCH-LANE claim, part of the already-tracked OpenAI mass-disclosure collection
  trend's Dec-14 batch (family 385, 4 manuscripts), promoted to its own seed trend given Beal's
  conjecture's exceptional public and professional fame — Andrew Beal's 1993 conjecture (if
  A^x+B^y=C^z with A,B,C,x,y,z positive integers and x,y,z>2, then A,B,C share a common prime
  factor) carries a long-standing $1 million (originally $5,000, raised repeatedly) prize
  administered by the American Mathematical Society, making it one of the most widely publicized
  open conjectures in number theory. OpenAI's internal model claims a proof via a further extension
  of its "arithmetic tensor geometry" framework (the same machinery behind the already-tracked
  abc/Vojta/Schanuel-Leopoldt-Mumford-Tate Dec-12 batch), stated to give a NEW proof of Fermat's
  Last Theorem as a corollary, and to separately settle the Erdős–Mollin–Walsh conjecture on three
  consecutive powerful integers (posed 1993). HEAVIEST hype-skepticism caution — wholly
  AI-generated, unrefereed, zero independent human engagement yet (2 days old), and this is now the
  SECOND of OpenAI's "arithmetic tensor geometry" claims (after abc/Vojta/Schanuel) to target an
  extremely famous problem in rapid succession — track the vetting outcome, not the mathematics.
- evidence:
  - 2026-12-14 — https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf
    — OpenAI, "Beal's conjecture and primes of order three" (family 385): claims a full proof of
    Beal's conjecture via arithmetic tensor geometry, stated to give a new proof of Fermat's Last
    Theorem as a corollary. Confirmed via `history.md`'s Dec-14 entry (opened directly via
    `raw.githubusercontent.com` this session); the manuscript PDF itself not separately opened this
    session (time-budget).
  - 2026-12-14 — https://github.com/openai/math/blob/main/preprints/The-Erdos-Mollin-Walsh-conjecture-and-gaps-in-powerful-progressions-December-14-2026/paper.pdf
    — OpenAI, "The Erdős–Mollin–Walsh conjecture and gaps in powerful progressions" (family 385):
    claims a resolution of the 1993 Erdős–Mollin–Walsh conjecture via the same framework, with
    applications to the positive Nagell–Ljunggren equation and the signed Catalan equation over the
    rationals. Confirmed via `history.md`'s Dec-14 entry this session.
- notes: 2026-12-16 (daily, seed creation/promotion): caught via today's `github.com/openai/math`
  `history.md` re-check (AI-watch lane). Per the precedent set 2026-12-14/15 for the abc/Vojta/
  Schanuel-Leopoldt-Mumford-Tate Dec-12 batch, an individually famous named conjecture inside a
  batch producer's disclosure is promoted straight to its own seed trend rather than left in the
  parent collection trend's prose; the two companion manuscripts in the same family (Simultaneous
  adelic comparison; Absolute spectral height inequalities) are narrower/technical and remain
  folded into the parent OpenAI mass-disclosure trend, not separately queued. Watch for: ANY
  independent expert engagement, a referee outcome, or a correctness objection.

### Ramsey-number lower-bound breakthroughs (extremal combinatorics)
- stage: dormant | confidence: medium | first_seen: 2026-07-03 | last_evidence: 2026-10-05
- what: A 2025–2026 wave of independent breakthroughs on Ramsey-number LOWER bounds, breaking
  decades-old barriers. Ma–Shen–Xie broke the Erdős probabilistic-method barrier for off-diagonal
  graph Ramsey numbers r(ℓ, Cℓ); Bradač then pushed the classical off-diagonal r(s,k) lower bound to
  match the 90-year-old Erdős–Szekeres upper bound up to polylog (first exponent improvement since
  Spencer 1977); parallel work sharpens these and extends to hypergraph Ramsey numbers. Preprints —
  strong but not yet fully refereed; track the vetting.
- evidence:
  - 2025-07-17 — https://arxiv.org/abs/2507.12926 — Ma, Shen, Xie, "An exponential improvement for Ramsey lower bounds": first exponential improvement over Erdős' 1947 bound for r(ℓ, Cℓ) (abstract verified this session).
  - 2026-04-27 — https://arxiv.org/abs/2604.23986 — Du, Hu, Liu, Wang, "A double-exponential lower bound for r₄(5,n)": hypergraph Ramsey, r₄(5,n) ≥ 2^{2^{cn^{1/7}}} (abstract via arXiv API this session).
  - 2026-05-25 — https://arxiv.org/abs/2605.25843 — Lin, Niu, "Sharper Ramsey lower bounds from refined Gaussian estimates": sharpens the Ma–Shen–Xie off-diagonal bound (abstract via arXiv/tvly this session; v1 2026-05-25, W44 version-history spot-check: silently revised to v2, updated 2026-07-02 — no new group/claim, same author/result, folded in for the record).
  - 2026-05-27 — https://arxiv.org/abs/2605.28793 — Bradač, "Off-diagonal Ramsey numbers": r(s,k) ≥ Ω(k^{s-1}/(log k)^{2s-4}), matching Erdős–Szekeres up to polylog, improving Spencer 1977 (abstract via arXiv API this session).
  - 2026-08-03 — https://arxiv.org/abs/2608.02537 — Steiner, "Multicolor Ramsey numbers of odd cycles are superexponential": extends a claimed OpenAI-model ("Astra") superexponential k-color triangle Ramsey lower bound (R_k(3)=k^Θ(k), OpenAI's "Ten Advances" announcement, queued below) to multicolor Ramsey numbers of fixed odd cycles, R_k(O_p) ≥ (log^{(p-1)}k)^{k/3-o(k)} for every fixed p (abstract + author via arXiv API this session, v1 2026-08-03; W41 version-history spot-check: silently revised to v2, updated 2026-09-07 — no new group/claim, same author/result, folded in for the record).
  - 2026-08-22 — https://arxiv.org/abs/2608.21769 — Ihringer, Mattheus, "An improved algebraic construction for Ramsey numbers": explicit algebraic construction giving R(s,t) ≥ t^{(1-o(1))log s/log(log s+1)} uniformly for 3≤s≤t, improving the s-dependence in the Alon–Pudlák off-diagonal construction; first explicit construction with R(s,t) ≥ t^c for fixed s and c>2 (e.g. R(33,t) ≥ t^{2.1-o(1)}), also improving the diagonal case. Abstract + authors verified via arXiv API this session (v1 2026-08-22). A SIXTH independent author group (Sam Mattheus, of the already-staged sammattheus.wordpress.com source-discovery candidate, co-authoring a primary directly on this trend for the first time).
  - 2026-09-22 — https://arxiv.org/abs/2609.26563 — Du, Hu, Liu, Wang, "The Erdős–Hajnal hypergraph Ramsey problem for r₄(6,n)": the SAME group as the trend's r₄(5,n) evidence line (2604.23986) extends their own method to prove r₄(6,n) ≥ 2^{2^{cn}} — as a consequence, CONFIRMS THE FULL Erdős–Hajnal hypergraph-Ramsey conjecture for k=4 (previously only the s≥k+3 cases were known, via Mubayi–Suk and Conlon–Fox–Sudakov). Own-group escalation, not a new independent group, but a substantially stronger result (a full named-conjecture resolution, not just a lower-bound improvement) on the same tracked sub-theme. Found via a Semantic Scholar citation chase on the trend's own Ma–Shen–Xie anchor (this week's Amendment G pass) — missed 4 days by the daily sweep (title has no obvious Ramsey-lower-bound keyword match). Abstract + authors verified via direct arXiv page this session (v1 2026-09-22).
  - 2026-10-05 — https://arxiv.org/abs/2610.06081 — Verbeken, "Polynomial families of incident flags and explicit off-diagonal Ramsey graphs": explicit off-diagonal Ramsey graph construction from polynomial families of incident point–hyperplane flags, directly extending Bradač's construction (cites Bradač 2605.28793 by name). A NINTH independent author/group on this sub-theme. Found via this week's Amendment G Semantic Scholar citation chase on the Bradač anchor; abstract + author verified via direct arXiv page this session (v1 2026-10-05).
  - 2026-10-03 — https://arxiv.org/abs/2610.06969 — Kandasamy, Zhou, Segal, "Improved Explicit and Algorithmic Lower Bounds for r(5,t)": explicitly modifies Bradač's construction (cites Bradač 2605.28793 by name) to give r(5,t)=Ω(t^{7/4}) and, via a Coulter–Matthews-polynomial pruning, a deterministic polynomial-time r(5,t)=Ω(t^{20/11-ε}) construction. A TENTH independent author/group on this sub-theme. Found via this week's Amendment G Semantic Scholar citation chase on the Bradač anchor; abstract + authors verified via direct arXiv page this session (v1 2026-10-03).
- notes: ≥4 independent author groups on one sub-theme (Ma–Shen–Xie; Bradač; Du–Hu–Liu–Wang; Lin–Niu) + concrete artifacts → clears the trend bar. Community framing: Quanta ("Erdős method upgrade", 2026-06-26) and Gil Kalai / Sam Mattheus blogs ("a sensational Ramsey breakthrough by Bradač"). Ma–Shen–Xie also on `study_shelf`. Watch for referee outcomes and whether the diagonal r(k,k) barrier is next.
  - 2026-W39 recalibration (Amendment G citation-chase catch): HELD accelerating/medium; last_evidence
    advances 2026-08-22 → 2026-09-22 (Du–Hu–Liu–Wang's own r₄(6,n) full-conjecture resolution, above).
    Semantic Scholar "cited by" chase on the Ma–Shen–Xie anchor (2507.12926, 22 citing papers reviewed)
    also surfaced Fan, Li, Lin, Ning, "An improved double-exponential lower bound for r₄(5,n)"
    (arXiv:2605.04105, 2026-05-04) — an independent-author-list improvement on the SAME r₄(5,n) bound,
    but co-authored by Lin Qizhong, who is already one of this trend's tracked authors via the
    off-diagonal Lin–Niu evidence line (2605.25843) — judged an extension of an already-counted
    author's portfolio, not a clean 7th independent group, so queued in its own right rather than
    counted toward group-count promotion (honesty over the independent-group tally). No referee/
    vetting outcome on any of the six tracked preprints (arXiv version-history check this session:
    only the three Stanley-Gasharov-adjacent papers and the Marton exponent paper show v2s, all
    predating this week — see that trend's own note). Not promoted to a 7th-group confidence bump;
    confidence held medium (unrefereed-preprint caution unchanged). Watch continues for a genuine 7th
    independent group or a referee outcome.
  - 2026-12-04 (daily, DORMANCY PROBE — hit exactly 60 days quiet by last_evidence): probed the
    trend's own channel (arXiv math.CO, abstract search for "Ramsey" + "lower bound," last ~15
    submissions back to 2026-11-14) — no new entry on this trend's specific tracked sub-theme
    (off-diagonal r(s,k) or hypergraph r₄(n) lower bounds). Found one RELATED but DISTINCT item:
    Chen, Fan, Wang, "A new upper bound for diagonal Ramsey numbers R(n,n)" (arXiv:2612.04894,
    2026-12-03) — an upper-bound improvement ($R(n,n)\le3.4451^n$), the exact "diagonal r(k,k)
    barrier" this trend's own notes flagged watching for, but on the UPPER-bound side, not this
    trend's lower-bound theme — queued separately (observation_queue), not folded in as evidence
    here. A genuinely empty probe for THIS trend's own sub-theme → STAGE MOVED to `dormant` per
    the domain-cadence 60-day threshold (AGENTS.md § Domain cadence); this records that the
    9-independent-group wave has gone quiet, not that it is wrong or closed — a later paper on the
    same sub-theme reactivates it. Confidence held `medium`.
  - 2026-09-22 — https://arxiv.org/abs/2512.17718 — Hunter, Milojević, Sudakov, "Gaussian random graphs
    and Ramsey numbers": an independent SIMPLER/alternate proof of the Ma–Shen–Xie exponential
    improvement, via Gaussian random graphs — a SEVENTH independent author group, predating this
    trend's own creation (2025-12-19) but never previously captured. Found via this week's Amendment G
    citation-chase on the Ma–Shen–Xie anchor (22 citing papers reviewed via Semantic Scholar).
  - 2026-01-21 — https://arxiv.org/abs/2601.15183 — Campos, Pohoata, "An update on multicolor Ramsey
    lower bounds": building on Conlon–Ferber–Wigderson and Sawin, an EIGHTH independent author group
    improving multicolor Ramsey lower bounds via independent-set density bounds in K_t-free graphs —
    same citation-chase catch, also predating this trend's creation, never previously captured.
  - 2026-W27 through W42 recalibration history (daily "no new lower-bound item found" entries, the
    W27-W35 dormancy/reactivation/promotion cycle, the 2026-09-03 daily through W37 recalibrations,
    and W38-W42) RELOCATED to `logs/trend_history.md` (W27-W35 moved 2026-10-24 at W43; 2026-09-03
    through W37 moved 2026-11-07 at W45; W38-W42 moved 2026-12-26 at W52, Amendment L applied) —
    moved verbatim, unaltered; see that file for the full day-by-day record.
  - 2026-W44 recalibration (Amendment I version-history spot-check, re-run): a FOURTH silent
    revision found that both the W41 and W42 passes missed — 2605.25843 (Lin–Niu) to v2, updated
    2026-07-02, same title/authors, predating this trend's last_evidence (2026-09-22). No new
    group, no last_evidence change; folded into the evidence line for the record. The other seven
    tracked preprints show no v-update beyond what prior checks already found. Group count
    unchanged at 8; not promoted.
  - 2026-W50 recalibration (Amendment I version-history spot-check, batch continuation of the
    ~140-id W49 backlog): 2610.06969 (Kandasamy–Zhou–Segal) found silently revised to v2, updated
    2026-12-08 — same author group/result, no new claim (abstract unchanged in substance). This
    POSTDATES the trend's recorded last_evidence (2026-10-05) by two months, but a cosmetic
    same-paper revision is not itself new evidence of continuing trend activity — NOT treated as a
    capture failure and NOT used to reactivate this trend from `dormant` (that would reward a
    version bump, not a new result); last_evidence left at 2026-10-05, stage held `dormant`. Logged
    here so a future session does not double-count this id as a fresh catch.
  - 2026-W44 recalibration (Amendment G citation-chase, rotated to this trend's Bradač anchor,
    2605.28793, per the W42/W43 rotation precedent): a fresh Semantic Scholar "cited by" pass (14
    citing papers reviewed) surfaced a NINTH and TENTH independent group — Verbeken (2610.06081)
    and Kandasamy–Zhou–Segal (2610.06969), both explicitly extending Bradač's construction by name
    — appended as evidence above (cap now 9/10, no rotation needed); last_evidence advances
    2026-09-22 → 2026-10-05. Five further citing papers correctly NOT counted as new groups —
    same-author-portfolio escalations by already-tracked authors: Lin Qizhong again (2610.17891,
    with Zhang), Bradač again (2609.37987, with Janzer–Sarkar), Ihringer again (2609.32461, with
    Han–Van Maldeghem), Hunter–Milojević–Sudakov again (2610.03358, with Gvozdic), and Lin again
    (2607.00732, with Dai) — logged for engagement, not independently re-queued (same-author
    caution, consistent with the Fan–Li–Lin–Ning precedent). One (2610.15293, Kai-Zhe Chen, "a
    note on" 2610.17891) and one off-theme upper-bound paper (2609.28075, Balko–Grinerová, already
    tracked on the Harary–Hill trend) excluded as below-bar/off-theme. Group count now 10; not
    promoted to `mainstreaming` (group-count/pace signal only, no standard-practice adoption).

### Non-invertible (categorical) symmetries in QFT (generalized global symmetries)
- stage: accelerating | confidence: high | first_seen: 2026-07-27 | last_evidence: 2026-11-18
- what: A maturing research direction extending 't Hooft-anomaly / global-symmetry analysis to
  NON-INVERTIBLE ("categorical"/"generalized") symmetries in quantum field theory — fusion-category
  symmetry defects applied to lattice anomalies, 2d CFT constructions, and now a systematic (2+1)d
  gapless-phase classification via the Symmetry TFT. Three fully independent author groups now hold
  concrete artifacts on this sub-theme, clearing the ≥3-group + artifact convergence bar today.
- evidence:
  - 2026-10-20 — https://scipost.org/SciPostPhysCore.9.4.069 — Bhattacharyya, Ghosh, Pal, Santara,
    "On the resolution of categorical symmetries in (non-) unitary rational CFTs": a further fully
    independent author group (independent of all ~18 already tracked), deriving a general categorical
    symmetry-resolved entanglement entropy formula for 2d RCFT (diagonal and non-diagonal, unitary and
    non-unitary) without invoking the SymTFT construction. Title/authors/abstract/date verified via
    the SciPost publications API this session. Oldest evidence line (2026-08-20, Maruyoshi-Moon-Song)
    dropped to hold the 10-item cap.
  - 2026-09-28 — https://scipost.org/SciPostPhysCore.9.3.063 (arXiv:2511.18969, Maity,
    Tripathi, Nevidomskyy, Rice Univ.) + https://scipost.org/SciPostPhys.21.3.078 (arXiv:2601.08615,
    Inamura, Ohyama): a TWELFTH fully independent author group (Maity–Tripathi–Nevidomskyy,
    extending non-invertible duality constructions to (2+1)d lattice models with subsystem
    symmetries) now on file via SciPost's community-refereed publication of both papers this week;
    Inamura–Ohyama's companion paper (generalized cluster-state SPT models with non-invertible
    symmetries) is NOT counted as a new group — Inamura already tracked via the Bhardwaj et al.
    group (2026-07-27 evidence, now rotated off the 10-line cap) — same author-portfolio caution as
    the Ramsey trend's Lin Qizhong case. Both papers pre-date this week (arXiv v1 2025-11/2026-01)
    but were caught only now via their SciPost publication dates — title/authors verified via the
    arXiv API this session (2511.18969 W44 version-history spot-check: silently revised to v2,
    updated 2026-10-26 — same authors/result, last_evidence advanced accordingly, see note below).
    DROPPED the 2026-08-19 Flores-Calderón evidence line to hold the 10-item
    cap (still tracked in notes/group-count history above).
  - 2026-08-24 — https://scipost.org/SciPostPhysCore.9.3.048 — Graf, Surace, Berg, Moroz, "The
    Ising dual-reflection interface: $\mathbb Z_4$ symmetry and Majorana strong zero modes": a
    SEVENTH fully independent author group (independent of Oishi–Ebisu, Antunes–Rong, Bhardwaj et
    al., Ueda et al., Flores-Calderón–Pollmann–Knap, and Maruyoshi–Moon–Song), on the lattice side
    — a non-invertible symmetry emerges in closed geometry at an interface combining a
    Kramers-Wannier transformation with spatial reflection in the transverse-field Ising chain,
    alongside a discrete $\mathbb Z_4$ symmetry realized via Majorana strong zero modes. SciPost
    Physics Core (community-refereed, acceptance date 2026-07-20); title/authors/abstract/DOI
    verified via the SciPost API this session.
  - 2026-11-09 — http://link.aps.org/doi/10.1103/hl1d-99hv — Fidkowski, Xu, Zhang,
    "Noninvertible Bosonic Chiral Symmetry on the Lattice" (Phys. Rev. X 16, 041036): a further
    fully independent author group, constructing a continuous chiral symmetry in a 3D quantum
    rotor model and showing that gauging the charge symmetry yields noninvertible, duality-like
    lattice operations. Title/authors/DOI verified via the PRX RSS feed this session. Oldest
    evidence line (2026-08-22, Kobayashi et al.) dropped to hold the 10-item cap (still tracked
    in notes/group-count history above).
  - 2026-08-25 — https://arxiv.org/abs/2608.24385 — Ahn, Bajnok, Elek, "New RG flows between
    non-Unitary CFTs from exact massless scattering theories": a NINTH fully independent author
    group (independent of all eight above), on a new sub-application — constructs an infinite
    family of integrable RG flows (via massless S-matrix bootstrap / thermodynamic-Bethe-ansatz
    solutions) from higher-fusion-level minimal models to non-unitary Virasoro minimal models
    (including a flow to the Yang-Lee CFT), and shows a family of non-invertible Verlinde defect
    lines is preserved along the flows — the first engagement on this trend from the
    integrable-QFT/TBA sub-community. Abstract + authors verified via arXiv API this session
    (v1 2026-08-25; W41 version-history spot-check: silently revised to v2, updated 2026-09-29 —
    same author group/result, no new group; last_evidence advanced to this date for the record;
    W47 version-history spot-check: a further silent revision to v3, updated 2026-11-18 — same
    author group/result, no new group, last_evidence advanced accordingly).
  - 2026-09-04 — https://arxiv.org/abs/2609.03043 — Volpato, "Monstrous parafermionic defects and
    other non-invertible symmetries in chiral CFTs": a TENTH fully independent author (independent
    of all nine above), constructing non-invertible topological defects (parafermionic and
    beyond) in chiral CFTs connected to Monstrous Moonshine, extending the non-invertible-defect
    toolkit to chiral/holomorphic CFTs. Abstract + author verified via arXiv API this session
    (v1 2026-09-02, surfaced in today's fresh hep-th/physics batch; W41 version-history
    spot-check: silently revised to v2, updated 2026-09-11 — same author/result, no new group).
  - 2026-09-06 — https://arxiv.org/abs/2609.06751 — Ravindran, Eck, Chen (Caltech), "Ginzburg-Landau
    Theory for Non-Invertible Symmetry-Breaking Transitions": an ELEVENTH fully independent author
    group (independent of all ten above), develops a Symmetry-TFT-based field-theoretic
    (Ginzburg-Landau) description of critical points for symmetry-breaking transitions of
    non-invertible symmetries in (1+1)d, identifying the algebra of local order parameters from the
    Lagrangian algebra. Abstract + authors verified via arXiv API this session (v1 2026-09-06,
    surfaced in today's fresh cond-mat.str-el batch); oldest evidence line (2604.02856,
    Oishi–Ebisu) dropped to hold the 10-item cap, per `radar-ledger-update`.
  - 2026-09-09 — https://arxiv.org/abs/2609.09550 — Chen, Jia, "On general background of quantum
    non-invertible symmetry in 2D": a TWELFTH fully independent author group (independent of all
    eleven above), develops a general framework for computing partition functions of the dual
    Rep(G) theory obtained by gauging a non-abelian symmetry G, in arbitrary non-invertible-symmetry
    (topological-defect-network) backgrounds, with worked examples for finite groups and a formal
    extension to compact Lie groups (Rep(SU(2))). Abstract + authors verified via arXiv API this
    session (v1 2026-09-09, surfaced in today's fresh hep-th batch); oldest evidence line
    (2026-07-06, Antunes–Rong) dropped to hold the 10-item cap.
  - 2026-09-09 — https://scipost.org/SciPostPhys.21.3.058 — Kaidi, Shi, Shimamori, Sun, "The SymTFT
    for N-ality defects: Part I" (SciPost Physics, published 2026-09-09): a THIRTEENTH fully
    independent author group (independent of all twelve above), constructs the Symmetry TFT for
    theories with an N-ality extension of a discrete Abelian symmetry group, determining boundary
    F-symbols from the choice of bulk Z_N symmetry (Tambara-Yamagami-like structures for prime N).
    Title/authors/abstract/dates verified via the SciPost publications API this session (API healed
    this session — see coverage log; individual article pages remain Anubis-blocked). Oldest
    evidence line (2026-07-23, Bhardwaj et al.) dropped to hold the 10-item cap.
  - 2026-09-10 — https://arxiv.org/abs/2609.11895 — Ohki, Uemura, "Non-invertible Selection Rules
    from Generalized Discrete Gauging of Finite Non-Abelian Symmetries": a FOURTEENTH fully
    independent author group (independent of all thirteen above), develops a general framework for
    non-invertible selection rules from discrete H-gauging of non-Abelian discrete global symmetries,
    with non-Abelian multidimensional-irrep effects central to the construction. Abstract + authors
    verified via arXiv API this session (v1 2026-09-10, surfaced in today's fresh hep-th/hep-ph
    batch; W41 version-history spot-check: silently revised to v2, updated 2026-09-25 — same
    author group/result, no new group). Oldest evidence line (2026-08-07, Ueda et al., Nature
    Physics) dropped to hold the 10-item cap.
- 2026-W31 through W37 recalibration history (the out-of-order 09-09/09-10/09-11/W37 notes plus
  the creation note's nested W31-through-09-08 chronological sub-list) RELOCATED to
  `logs/trend_history.md` 2026-11-07 (W45, Amendment L applied) — moved verbatim, unaltered; see
  that file for the full day-by-day record.
- notes: 2026-07-27 (daily, PROMOTION): 2604.02856 and the Antunes–Rong SciPost item had sat in the
  `observation_queue` since 07-05/07-07 as a 2-group "forming, below the ≥3 bar" pair (flagged again
  in the W30 report's "convergence to watch"); today's fresh SciPost sweep surfaced Bhardwaj et al.
  (Schäfer-Nameki's group, fully independent of both prior groups — verified via author lists this
  session) as a third independent artifact → promoted to a `seed` trend per the convergence-check rule
  (daily.md §4). Confidence LOW (first day as a trend; no hype-skepticism caveat needed — ordinary
  refereed/community-refereed theoretical-physics output, not an AI-assisted claim). Watch for a 4th
  group, citations of the Bhardwaj et al. framework, and any connection to the separately-tracked
  deconfined-criticality queue thread (2607.00762 / 2607.01815).
  - 2026-W38 through W41 recalibration history RELOCATED to `logs/trend_history.md` 2026-12-12
    (W50, Amendment L applied) — moved verbatim, unaltered; see that file for the full record.
  - 2026-W42 recalibration (Amendment G citation-chase, rotated to this trend per the W41 note):
    an INSPIRE-HEP citation chase on the trend's two foundational anchors (Bhardwaj–Gai–Huang–
    Inamura–Schäfer-Nameki–Tiwari–Warman, arXiv:2503.12699, the paper that triggered this trend's
    own 2026-07-27 creation; and Oishi–Ebisu, arXiv:2604.02856, the earliest-dated tracked group,
    now rotated off the 10-item evidence cap) — 37 citing papers reviewed — surfaced THREE further
    independent author groups, all pre-dating this trend's own creation by over a year and never
    previously captured (the same backlog-miss pattern as the Ramsey trend's W41 catches):
    Aksoy–Wen (MIT; arXiv:2503.21764, 2025-03-27, "Phases with non-invertible symmetries in
    1+1D... as duality automorphisms" — a symTO/Lagrangian-condensable-algebra classification of
    1+1D gapped phases under non-invertible symmetries); Lu–Xu–You (UC San Diego; arXiv:2505.00673,
    2025-05-01, strange correlators/string order parameters diagnosing non-invertible-SPT phases);
    Cordova–García-Sepúlveda–Ohmori (arXiv:2504.03614, 2025-04-04, non-invertible one-form
    symmetries at Higgsing-transition fixed points of Chern–Simons matter theories). All three
    confirmed independent of every already-tracked group (no shared authors, checked by name
    against this trend's full roster) and of each other. Group count now AT LEAST 18 (evidence-cap
    rotation means the exact tracked list undercounts the true group count — this is itself a
    standing side-effect of the 10-item cap, not a correction). No stage change (already at the
    `accelerating`/`high` ceiling; no standard-practice-adoption signal for `mainstreaming`).
    last_evidence unchanged (all three predate 2026-09-29). ~34 further citing papers reviewed and
    excluded — same-lineage follow-ups (Schäfer-Nameki/Tiwari/Warman/Gai co-authorships), already-
    tracked SciPost publications of already-counted preprints, or 2-group-symmetry papers (a
    distinct formalism, standing exclusion). No referee/vetting outcome on any of the 10 tracked
    preprints. Amendment I version-history spot-check (same session): 2601.08615 (Inamura–Ohyama,
    named in prose above with only a loose "2025-11/2026-01" date) silently revised to v3, updated
    2026-08-26 — same title/authors, not independently counted as a group either way, logged for
    the record.
  - 2026-10-26 (daily): today's SciPost API sweep surfaced a further independent author group
    (Bhattacharyya-Ghosh-Pal-Santara, SciPostPhysCore.9.4.069) — appended as evidence above; oldest
    evidence line dropped to hold the cap. Group count now 19+ (the evidence-cap rotation undercounts
    the true total, a standing side-effect already noted at W42). Stage HELD accelerating/high
    (already at the confidence ceiling, no mainstreaming-tier standard-practice-adoption signal
    found). last_evidence advances 2026-09-29 → 2026-10-20.
  - 2026-W44 recalibration (Amendment I version-history spot-check): TWO silent revisions found —
    2511.18969 (Maity–Tripathi–Nevidomskyy) to v2, updated 2026-10-26, which POSTDATES the
    recorded last_evidence (2026-10-20) — last_evidence advances 2026-10-20 → 2026-10-26
    accordingly, same title/authors, no new group; and 2503.21764 (Aksoy–Wen) to v2, updated
    2025-03-28 (one day after v1, predates last_evidence, no date impact). No new groups found on
    either; group count unchanged at 19+. Not promoted (no mainstreaming-tier signal).
  - 2026-11-12 (daily, evidence append): a 20th+ independent group (Fidkowski–Xu–Zhang, PRX)
    caught via today's PRX RSS sweep — continuous chiral symmetry in a 3D quantum rotor model,
    gauging charge symmetry yields noninvertible lattice operations. last_evidence 2026-10-26 →
    2026-11-09 (oldest evidence line, 2026-08-22 Kobayashi et al., dropped to hold the 10-item
    cap). Still `accelerating`/`high`, well short of a `mainstreaming` signal.
  - 2026-W47 recalibration (Amendment I version-history spot-check, full batch of every tracked
    id across the ledger): 2608.24385 (Ahn-Bajnok-Elek) found silently revised a second time, to
    v3 updated 2026-11-18 — same author group/result, no new group; last_evidence advances
    2026-11-09 → 2026-11-18 (the latest dated activity now on file for this trend). No 21st
    independent group found this session.

### Sharpening the exponent in Marton's conjecture / polynomial Freiman-Ruzsa (additive combinatorics)
- stage: dormant | confidence: medium | first_seen: 2026-09-01 | last_evidence: 2026-09-15
- what: THREE independent author groups have now successively shaved the constant in the
  polynomial-Freiman-Ruzsa bound established by Gowers-Green-Manners-Tao's 2024 resolution of
  Marton's conjecture — a sequential-improvement DIRECTION trend (the same wave pattern as the
  Ramsey lower-bound trend above), not a fresh open-conjecture race: the conjecture itself is
  already settled, and the sub-theme is who can tighten the exponent next.
- evidence:
  - 2024-04-02 — https://arxiv.org/abs/2404.02244 — Gowers, Green, Manners, Tao, "Marton's
    Conjecture in abelian groups with bounded torsion": proves the polynomial Freiman-Ruzsa
    conjecture in full generality; for $G=\mathbb{F}_2^n$ specializes to a cover by at most
    $2K^{C}$ cosets with $C=12$. Abstract verified via arXiv API this session.
  - 2024-04-15 — https://arxiv.org/abs/2404.09639 — Liao, "Improved Exponent for Marton's
    Conjecture in $\mathbb{F}_2^n$": simple modifications to the GGMT argument improve $C=12$ to
    $C=9$. Abstract verified via arXiv API this session.
  - 2026-08-31 (v2 2026-09-15) — https://arxiv.org/abs/2608.30336 — Song, Yue, "An Improvement to
    the Upper Bound for Marton's Covering Conjecture": further improves the exponent from $9$ (Liao);
    v1 (08-31) gave $8.873$, v2 (09-15, this week's catch — see note) tightens it further to $5.287$.
    Surfaced in today's fresh math.CO batch; abstract verified via arXiv API this session.
- notes: 2026-09-01 (daily, PROMOTION): today's math.CO sweep surfaced the Song-Yue exponent
  improvement, which cites Liao's 2024 improvement of the original GGMT 2024 resolution as its
  immediate predecessor — three fully independent groups (GGMT; Liao; Song-Yue), each with its
  own concrete artifact, sequentially tightening one constant → clears the ≥3-independent-group
  convergence bar for a DIRECTION trend (daily.md §4), backdated evidence opened and verified this
  session even though the first two artifacts predate this radar. Stage set to `emerging` rather
  than `seed` given the sequence is already 2+ years and three iterations deep. Confidence medium
  (each step is a short, checkable refinement of a landmark already fully proved, not an
  extraordinary claim) — watch for a 4th group or the exponent approaching a plausible final
  constant.
  - 2026-09-03 (daily): fresh math.CO 2026-09-02 batch scanned for PFR/Marton-exponent items —
    none. No 4th independent group. Trend HELD emerging/medium; last_evidence 2026-08-31 now 3
    days old, well inside the 60-day window.
  - 2026-W36 recalibration: HELD emerging/medium. last_evidence 2026-08-31 is 5 days old. No 4th
    independent group surfaced across the week's dailies (09-01→09-04). Confidence held medium
    (each step a short, checkable refinement of an already-proved landmark). Not promoted (no
    fresh W36 velocity beyond the trend's founding week).
  - 2026-09-07 (daily): first daily since 09-04. Fresh math.CO full in-scope category-rotation
    batch (2026-09-04→09-07, 168 fresh entries) scanned for PFR/Marton-exponent items — none. No
    4th independent group. Trend HELD emerging/medium; last_evidence 2026-08-31 now 7 days old,
    well inside the 60-day window.
  - 2026-09-08 (daily): no fresh arXiv batch past the 09-04 ceiling (confirmed via direct API
    probes on math.CO/NT and the full in-scope category set this session — the underlying arXiv
    source has not advanced past 2026-09-04 despite two elapsed calendar days). No 4th independent
    group. Trend HELD emerging/medium; last_evidence 2026-08-31 now 8 days old, well inside the
    60-day window.
  - 2026-W37 recalibration: HELD emerging/medium. last_evidence 2026-08-31 is 12 days old, well
    inside the 60-day window (dormancy line 2026-10-30). No 4th independent group surfaced across
    the week's dailies (09-07→09-11, each rechecking fresh math.CO batches). Confidence held medium
    (each step a short, checkable refinement of an already-proved landmark). Not promoted (no fresh
    W37 velocity).
  - 2026-W38 recalibration: HELD emerging/medium. last_evidence 2026-08-31 is 19 days old, well
    inside the 60-day window (dormancy line 2026-10-30 unchanged). No 4th independent exponent-
    tightening group surfaced across the week's dailies (09-14→09-18); the 09-18 daily's
    Arunachalam-Dutt-Grewal-Gupte polynomial-time algorithm (arXiv:2609.20771) is a genuine
    Marton's-conjecture-adjacent artifact but an ALGORITHMIC contribution, not a tighter exponent
    constant, so per the trend's own same-sub-theme-only rule it does NOT count as a 4th group —
    correctly queued below-bar in its own right rather than as trend evidence (re-confirmed this
    session). Confidence held medium (each step a short, checkable refinement of an already-proved
    landmark). Not promoted (no fresh W38 velocity).
  - 2026-W39 recalibration (CORRECTION — an 11-day-old miss): Song-Yue's own preprint (2608.30336)
    posted a v2 on 2026-09-15, tightening their exponent from 8.873 to 5.287 — missed by every daily
    between 09-15 and 09-25 (a same-author revision, not a new arXiv id, so invisible to a
    title-keyword scan; caught this session via a routine arXiv-API version-history check on the
    trend's own tracked preprints). last_evidence advances 2026-08-31 → 2026-09-15. A same-author
    revision, not a 4th independent group — HELD emerging/medium (no promotion; the revision
    tightens existing evidence, it does not add a new corroborating group). Process gap: no dated
    v-history spot-check on active trends' own tracked preprints existed as a standing weekly step —
    proposed as this week's amendment (see report).
  - 2026-W40 recalibration: HELD emerging/medium. last_evidence 2026-09-15 is 18 days old, well
    inside the 60-day window. Version-history recheck this session (arXiv page for 2608.30336):
    still v2, no v3 — no further tightening. No 4th independent exponent-tightening group surfaced
    across the week's dailies (09-28→10-02). Not promoted.
  - 2026-W42 recalibration (Amendment I version-history spot-check): the ORIGINAL GGMT anchor
    (2404.02244) found silently revised to v2, updated 2024-05-20 — over two years old, low
    materiality, but a genuine previously-unnoticed revision (same title/authors; no change to the
    result this trend tracks). 2404.09639 (Liao) and 2608.30336 (Song–Yue) show no further
    v-update beyond what's already on file. No 4th independent group this week. Not promoted.
  - 2026-W46 recalibration (DORMANCY PROBE, 60 days quiet, first crossing of the 60-day
    threshold): Amendment I check (this session, full batch) confirms none of the three tracked
    preprints (2404.02244, 2404.09639, 2608.30336) show any v-update beyond what's already on
    file. Probed this trend's own evidence channel (arXiv): a fresh `search_query` scan for
    math.CO abstracts mentioning "Freiman-Ruzsa" over the full silent window — only the
    already-excluded, already-queued Arunachalam-Dutt-Grewal-Gupte algorithmic paper (09-17)
    falls inside the window; no new exponent-tightening group. Independent check:
    `tvly search "Marton conjecture polynomial Freiman-Ruzsa new exponent bound" --topic news
    --start-date 2026-09-15` returned no on-topic hits. Empty probe → moved to `dormant` per the
    60-day domain-cadence window. Not archived (nowhere near 120 days). Reactivation trigger: a
    4th independent exponent-tightening group or a referee/vetting outcome on any of the three
    preprints.

### Resolution of the Komlós / Beck-Fiala discrepancy conjectures (AI-discovered, human-confirmed)
- stage: emerging | confidence: high | first_seen: 2026-09-24 | last_evidence: 2026-11-03
- what: an AI research agent ("Odin Automatic AI Research Agent") is credited with discovering a
  proof of the ~50-year-old Komlós conjecture (vector-signing/discrepancy problem) AND, as a
  corollary, the square-root dependence predicted by the Beck-Fiala conjecture, in one paper
  (2026-09-10); TWO independent human author groups have already built on it within two weeks —
  an elementary re-proof and an exposition with a further tightened constant — a fast, multi-group
  human-confirmation pattern on a single AI-discovered result (axis 1, combinatorics/discrepancy
  theory; axis 5 AI-assisted-math watch). HEAVY CAVEATS (hype-skepticism + AI-watch rules):
  unrefereed preprints throughout; the ORIGINAL proof is AI-discovered → PROVISIONAL until
  independent vetting. Track the mathematical RESULT (two named conjectures), NOT the AI method
  (the sibling AI radars' beat) — noted here only because the human re-derivations are themselves
  primary mathematical contributions.
- evidence:
  - 2026-09-10 — https://arxiv.org/abs/2609.11189 — Guo, Fang, Lu, "Vector Balancing via
    Directional Total Variation": proves a $3\sqrt{2\pi}$ bound for the Komlós signing problem
    (dimension/family-size independent) and the square-root Beck-Fiala dependence via a
    Banaszczyk-transform + directional-total-variation argument; abstract states "the proof was
    discovered by the Odin Automatic AI Research Agent." Abstract + authors + AI-discovery
    statement verified via direct arXiv page this session (arXiv API itself 406-erroring this
    session, worked around via `arxiv.org/abs/<id>` + RSS).
  - 2026-09-17 (v2 2026-09-22) — https://arxiv.org/abs/2609.20979 — Karingula, Lovett, "An
    elementary proof of the Komlós conjecture": simplifies the Guo-Fang-Lu proof to an elementary
    combinatorial/probabilistic argument, $\|\cdot\|_\infty\le 36$. Abstract + authors verified via
    direct arXiv page this session.
  - 2026-09-23 (v2 2026-09-29) — https://arxiv.org/abs/2609.27172 — Akbas, Sra, "Tighter bounds on
    Komlós discrepancy: existence and algorithmic results" (RETITLED at v2 — v1 was "An exposition
    of the proof of the Komlós conjecture"; see W40 note): improves the existence bound for
    unit-norm vectors and gives a deterministic algorithm to compute such a coloring efficiently.
    Title/authors/v1→v2 change verified via direct arXiv page this session.
  - 2026-09-17 — https://arxiv.org/abs/2609.19714 — Altschuler, "Improved Algorithms for Beck-Fiala
    with Bounded Sets": a FOURTH independent author (new to this trend), gives an efficient
    algorithm with improved discrepancy bounds for Beck-Fiala when matrix columns have bounded
    sparsity, via a bootstrapping technique built on the Bansal-Jiang algorithm (the same Bansal-
    Jiang prior-art already cross-referenced in this trend's W39 note). Title/author/date verified
    via direct arXiv page this session — found via a Semantic Scholar "cited by" chase on the
    Guo-Fang-Lu founding artifact (this week's Amendment G pass).
  - 2026-09-24 — https://arxiv.org/abs/2609.30044 — Xiaoyu Li, "Fast Spectral Signing for Vector
    Balancing": a FIFTH independent author, gives a faster deterministic algorithm for the Komlós
    sign-assignment problem via a spectral approach, improving prior algorithms' running time and
    discrepancy bound. Title/author/date verified via direct arXiv page this session — found via
    the same citation chase.
  - 2026-09-27 — https://arxiv.org/abs/2609.33215 — Bansal, "On the Guo-Fang-Lu Algorithm for Komlos
    Discrepancy": a simplified exposition of Guo-Fang-Lu's polynomial-time algorithm, emphasizing
    the spectral-potential technique. Nikhil Bansal is the SAME author cross-referenced in this
    trend's W39 prior-art note (Bansal-Jiang, arXiv:2508.03961) — an escalation of an already-known
    adjacent author directly onto this trend's founding result, not counted toward the independent-
    group tally, but a further community-engagement data point. Title/author/date verified via
    direct arXiv page this session — found via the same citation chase.
  - 2026-11-03 — https://arxiv.org/abs/2611.03427 — Lawrence Hollom, "Proving the Komlós conjecture
    slowly": a motivated pedagogical exposition of the Karingula-Lovett elementary proof. ALSO
    names a previously-uncaptured result: "a counterexample to the strong Komlós conjecture due to
    Kintali" — NOT independently verified this session (only this exposition's mention opened; the
    Kintali primary itself not yet located) — flagged for next session to chase. Abstract + author
    verified via arXiv API this session.
- notes: 2026-09-24 (daily, SEED): today's math.CO/FA fresh-batch triage surfaced the two follow-up
  papers (elementary proof + exposition), both explicitly crediting an underlying "recent proof of
  Guo, Fang, and Lu" without giving its arXiv id; `arxiv.org/search` + WebSearch located and opened
  the original (2609.11189, 2026-09-10, previously uncaptured — a 2-week-old miss, likely because
  its title ("Vector Balancing via Directional Total Variation") doesn't surface on a
  Komlós/discrepancy keyword title-scan). Three independent author groups + three concrete arXiv
  artifacts on one sub-theme within two weeks clears the domain's convergence bar; set to `seed`
  rather than `emerging` given the founding artifact is AI-discovered and wholly unrefereed —
  watch for a fourth group, a referee outcome, or a gap found in the underlying proof.
  - 2026-W39 recalibration (cross-reference correction, no promotion): the `observation_queue`
    already held an older, PARTIAL prior result on exactly these two conjectures —
    Bansal, Jiang, "Decoupling via Affine Spectral-Independence: Beck-Fiala and Komlós Bounds Beyond
    Banaszczyk" (arXiv:2508.03961, 2025-08-05, capture-leak-caught 2026-08-21) — which already
    resolved the Beck-Fiala conjecture for $k\ge\log^2 n$ and improved (not resolved) the Komlós
    bound to $O((\log N)^{1/4})$. Guo-Fang-Lu's dimension/family-size-INDEPENDENT constant bound
    (this trend's founding artifact) is the genuine full generalization Bansal-Jiang's regime-
    restricted result did not reach — the two are complementary, not duplicative, and Guo-Fang-Lu's
    abstract does not cite Bansal-Jiang (checked this session) — flagged here so a future referee
    pass on the AI-discovered proof has this prior-art context on file. No evidence/stage change;
    HELD seed/medium. Held for a fourth group, a referee outcome, or a gap report.
  - 2026-W40 recalibration (PROMOTION, seed → emerging; confidence medium → high; this week's
    Amendment G citation-chase pass): a Semantic Scholar "cited by" search on the Guo-Fang-Lu
    founding artifact (2609.11189) surfaced NINE citing papers in the three weeks since posting —
    far more community engagement than the two follow-ups on file at creation. Verified by opening
    each candidate directly (arXiv abstract pages this session): two are NEW independent groups
    building algorithmic improvements directly on Komlós/Beck-Fiala — Altschuler (2609.19714) and
    Xiaoyu Li (2609.30044), now appended as evidence, bringing the independent-group count to FIVE
    (Guo-Fang-Lu; Karingula-Lovett; Akbas-Sra; Altschuler; Li) — satisfying the standing "watch for
    a fourth group" note twice over. A SIXTH citing paper (Bansal, 2609.33215) is the SAME author as
    the already-cross-referenced Bansal-Jiang prior art, an escalation not a new group (appended as
    evidence for the engagement signal, not counted toward the tally). CORRECTION found in the same
    pass: the Akbas-Sra evidence line (2609.27172) had gone stale — the paper was RETITLED and
    rescoped at v2 (2026-09-29, from "An exposition of the proof..." to "Tighter bounds on Komlós
    discrepancy: existence and algorithmic results"), the same silent-retitling pattern flagged
    elsewhere this week (see the Hopf-problem/S²×S³ capture-gap notes in `logs/strategy_notes.md`)
    — fixed in the evidence line above. TWO further citing papers (Niles-Weed–Sadovsky–Shkrob,
    2610.02127; Jiang–Lim–Parvatikar, 2609.31389) engage a related but DISTINCT variant problem
    (vector balancing with permutations; "unbalancing" unit vectors — the reverse direction) and do
    NOT count as trend evidence, per the same adjacent-sub-area handling as the Ramsey trend's
    Ramsey-adjacent items — queued in their own right below. PROMOTION rationale: five independent
    groups within three weeks of an AI-discovered, wholly-unrefereed base result is exactly the
    "fast, multi-group human-confirmation pattern" this trend's own `what` field anticipated;
    Karingula-Lovett's and Akbas-Sra's papers are themselves independent RE-DERIVATIONS of the core
    Komlós bound by different methods, which is the kind of "replication" the hard rules' hype-
    skepticism caution treats as a genuine (if not yet peer-reviewed) vetting signal — meeting the
    confidence-to-high bar ("≥2 independent authoritative primary sources corroborate... on concrete
    artifacts"). Confidence raised to high despite the unrefereed-preprint caution remaining in
    force (still no formal peer review; the base proof is still AI-discovered) — the caution is
    about PEER REVIEW, which this does not have, not about independent corroboration, which it now
    has in abundance; held open for a referee outcome or a found gap, which would require a
    demotion regardless of corroboration count. last_evidence advances 2026-09-23 → 2026-09-29
    (Akbas-Sra's v2 retitling/rescoping — the newest dated activity among this trend's own
    evidence lines; the two queued variant-problem papers are not trend evidence and do not set
    this date).
  - 2026-W43 recalibration (Amendment G citation-chase rotation, this trend's turn per the W42
    rotation note): a fresh Semantic Scholar "cited by" pass on the Guo-Fang-Lu anchor (2609.11189)
    surfaced two further citing papers. Shengtao Guo, Ethan X. Fang, Junwei Lu, "Vector Balancing
    in Polynomial Time" (2609.23540, 2026-09-20) is the SAME original author trio's own follow-up
    (verified via arXiv API — identical author names), not a new independent group — logged for
    engagement, not appended as evidence. Emile Anand, Peter Chen, "The Komlós Problem in
    Matrix-Multiplication Time" (2610.20995, 2026-10-14) IS a genuinely new, previously-uncaptured
    independent pair — a SEVENTH independent group/artifact on this trend (after Guo-Fang-Lu,
    Karingula-Lovett, Akbas-Sra, Altschuler, Li; Bansal's escalation not counted). Confidence
    already at `high`, no further promotion triggered (already past the 2-group bar); appended
    below as evidence for the record.
  - 2026-10-14 — https://arxiv.org/abs/2610.20995 — Anand, Chen, "The Komlós Problem in
    Matrix-Multiplication Time": a seventh independent author pair, giving an algorithm running in
    matrix-multiplication time for the Komlós sign-assignment problem. Abstract/authors verified
    via arXiv API this session (found via the W43 Amendment G citation chase).
  - 2026-11-04 (daily): Hollom's pedagogical exposition (see evidence) is a further community-
    engagement data point (already past the 2-group confidence bar, no promotion). Surfaced a
    previously-uncaptured NAMED claim worth chasing: a "counterexample to the strong Komlós
    conjecture due to Kintali" — not yet independently verified (only this exposition's mention
    opened); next session should locate Kintali's own primary. No stage/confidence change.
    last_evidence advances 2026-10-14 → 2026-11-03.

### Resolution of Sarnak's positive trace gap conjecture (hyperbolic lattices)
- stage: dormant | confidence: medium | first_seen: 2026-09-25 | last_evidence: 2026-09-24
- what: a single-author resolution of the ~18-year-old positive trace gap conjecture, attributed to
  Sarnak by Geninska and Leuzinger (2008), for lattices in PSL_2(R)/PSL_2(C) — a named, long-standing
  open problem in the geometry of discrete groups (domain-cadence landmark single result, axis 1,
  hyperbolic geometry/number theory). Author is an established specialist in this exact sub-field
  (arithmetic/quasi-arithmetic hyperbolic lattices, PhD HSE under Ernest Vinberg, now UofT Scarborough
  faculty) — credible, not a hype/crank pattern, but still an unrefereed preprint.
- evidence:
  - 2026-09-24 (CORRECTED 2026-10-17, W42 Amendment I check — a 1-day date-entry error, not a
    revision; this line had recorded 2026-09-25) — https://arxiv.org/abs/2609.29033 — Bogachev,
    "Proof of the positive trace gap conjecture": proves a lattice in PSL_2(R) or PSL_2(C) has
    positive trace gap iff it is derived
    from an admissible quaternion algebra, resolving the conjecture for cocompact Fuchsian groups;
    extends to a similar characterization for lattices in SL_d(R), d≥3. Abstract + author verified
    via direct arXiv page this session (v1 2026-09-25, cross-listed math.DS/GR/GT/NT).
- notes: 2026-09-25 (daily, SEED): caught in today's full in-scope math category-rotation sweep
  (cross-listed in four categories, which flagged it for a closer look). Single credible-author
  landmark resolution of a named 2008 conjecture — clears the domain-cadence adaptation bar on its
  own. Confidence held medium (unrefereed-preprint caution; no independent confirmation yet) — watch
  for a referee outcome or a second group engaging with the quaternion-algebra characterization. Also
  on `study_shelf`.
- notes: 2026-11-24 (daily): DORMANCY PROBE (owed, now run) — `last_evidence` hits the 60-day
  domain-cadence dormancy line exactly today. Probed the trend's own channel (the paper's arXiv
  page: still v1, no new version since creation) plus an independent web search for commentary —
  found none (no referee outcome, no second group, no citing/engaging paper). Empty probe → move
  to `dormant`. Re-check at the 120-day archive line (~2027-01-23) or sooner if independent
  engagement appears.

### Irrationality of ζ(5) (Fauzan; independently Lean-verified by Firsching)
- stage: seed | confidence: medium | first_seen: 2026-09-26 | last_evidence: 2026-11-12
- what: a claimed proof that ζ(5) is irrational (Aabir Fauzan, off-arXiv, Zenodo, 2026-09-17) — the
  first individual-odd-zeta-value irrationality result since Apéry's 1978 proof for ζ(3) — held on
  this ledger's `observation_queue` since 2026-09-25 with EXTREME hype-skepticism caveats (no author
  publication history, AI-model-only "vouching," two competing INCOMPLETE Lean formalizations).
  PROMOTED this week: a THIRD, INDEPENDENT Lean formalization (Moritz Firsching — Google DeepMind,
  an established Lean/Mathlib contributor who leads the `formal-conjectures` project — not affiliated
  with Fauzan) is now COMPLETE and `sorry`-free, closing the domain-cadence "landmark + independent
  confirmation" bar this ledger applied to the Komlós/Beck-Fiala precedent. Still short of formal
  peer review — this is the strongest vetting signal available for an off-arXiv claim, not a
  publication-grade outcome.
- evidence:
  - 2026-09-17 — https://zenodo.org/records/22826418 — Aabir Fauzan, "ζ(5) is irrational": via integer
    polynomials $Q_n$ of degree $37n$ with $0<Q_n(\zeta(5))<\exp(-139n^2/5)$ (Hankel determinants +
    moment representations + log-energy estimates), giving $|\zeta(5)-a/b|>b^{-260}$ for large $b$.
    Off-arXiv (Zenodo, no endorsement gate); author has no prior publication history. Zenodo record
    opened directly (title/author/date/abstract verified, this session and 2026-09-25).
  - 2026-09-23 — https://github.com/mo271/zeta5 — Moritz Firsching, complete Lean 4 formalization:
    `irrational_five` proved with no `sorry`, axioms limited to `propext`, `Classical.choice`,
    `Quot.sound` (the Lean/Mathlib standard set) — confirmed via the repo's own
    `#print axioms Apery.irrational_five`. TECHNICAL CAVEAT (verified this session): the Lean proof
    deviates from Fauzan's own construction at one step — "direct class-wise partial fractions
    instead of the Tate-algebra functional" and different normalizer bounds — but reproduces the
    same numerical threshold (constant ≈1.345, required <1.36) with matching intermediate values
    against the original paper's appendix. So this is an INDEPENDENT re-derivation confirming the
    same result via a formally verified but not identical route, not a literal proof-check of
    Fauzan's exact argument. Repo, commit history and README opened directly this session; public
    reaction from Alex Kontorovich (Rutgers, analytic number theory) opened via WebSearch ("WOW!!
    Zeta(5) is irrational!... Amazing what we'll learn (with AI help)") — enthusiasm from a credible
    specialist, not a formal correctness statement.
  - 2026-10-05 — https://arxiv.org/abs/2610.06838 — Li Lai, "The linear independence of $1$,
    $\zeta(3)$, and $\zeta(4)$": combines "Fauzan's determinant method" explicitly with classical
    simultaneous-approximation methods (Zudilin; Dauguet–Zudilin) to prove 1, ζ(3), ζ(4) are
    linearly independent over ℚ — a different author extending the anchor technique, strengthening
    this trend's axis (not a re-confirmation of ζ(5) itself). Single-author, unrefereed — same
    hype-skepticism caution as the anchor claim. Abstract + author verified via arXiv API this
    session (v1 2026-10-05). CAPTURE-LEAK FIX (W41 weekly): this item was named and its
    last_evidence-advancing effect claimed in the 2026-10-06 daily note below, but never given its
    own evidence-list line until now.
- notes: 2026-W39 recalibration (PROMOTION, queue → seed): the queue item's own standing instruction
  ("chase this daily until it resolves... a completed Lean formalization, a human referee report, or
  a found gap") is satisfied by Firsching's complete, sorry-free, independently-authored
  formalization — a materially stronger signal than the AI-model-only "vouching" that held this back
  on 2026-09-25, and the same class of event (independent human/tooling confirmation) that promoted
  the Komlós/Beck-Fiala trend. Confidence held medium, not high: the Lean proof takes a technically
  different route at one step rather than literally re-checking Fauzan's exact argument, so this is
  strong corroboration of the NUMERICAL RESULT, not a line-by-line audit of the original manuscript;
  no traditional peer review yet; the two other, still-incomplete formalization efforts
  (danromik/zeta5-irrationality — two axiomatized classical lemmas, one unproved inequality;
  long-mathematics/zeta5-irrationality — 3/49 targets proved) remain open and are themselves worth
  watching for whether they close on Fauzan's literal construction. Watch for: either incomplete
  formalization reaching completion (which would audit Fauzan's exact argument rather than
  Firsching's variant), a named-mathematician on-record statement beyond Kontorovich's social-media
  reaction, or a found gap in any of the three efforts.
  - 2026-09-28 (daily): first NAMED-MATHEMATICIAN on-record engagement beyond Kontorovich's social
    reaction — "Persiflage" (a pseudonymous blog by a University of Chicago mathematics professor,
    galoisrepresentations.org), 2026-09-24, expresses skepticism about Fauzan's own paper ("gives me
    the impression of being almost entirely AI generated (if so, it then comes with a very dishonest
    disclosure)") but confirms the result "has now been verified in Lean" and traces the technique to
    prior literature (Prévost, Uvarov, Krattenthaler, Zudilin) — i.e. engaging with the mathematical
    substance/provenance rather than a bare reaction. Neither confirms nor refutes correctness; a
    genuine vetting SIGNAL (authorship-honesty concern + provenance work), not an OUTCOME. Confidence
    held medium; stage held seed. Post opened directly this session.
  - 2026-09-29 (daily): further research-level engagement — a MathOverflow question ("On the recent
    irrationality proof for ζ(5)," asked 2026-09-25, https://mathoverflow.net/questions/515519)
    treats Fauzan's Hankel-determinant construction as a serious object, asking whether it embeds in
    Francis Brown's motivic/moduli-space framework for irrationality proofs — implicit substantive
    engagement (not dismissal), still no referee outcome. Confidence held medium; stage held seed.
    Question opened directly this session.
  - 2026-10-06 (daily): a direct methodological follow-on — Li Lai, "The linear independence of
    $1$, $\zeta(3)$, and $\zeta(4)$" (https://arxiv.org/abs/2610.06838, v1 2026-10-05) — combines
    "Fauzan's determinant method" explicitly (the same technique underlying this trend's anchor
    result) with classical simultaneous-approximation methods (Zudilin; Dauguet–Zudilin) to prove
    1, ζ(3), ζ(4) are linearly independent over ℚ. Single-author, unrefereed — same hype-skepticism
    caution as the anchor claim, but a genuine extension of the method by a different author,
    strengthening (not just re-confirming) this trend's axis. last_evidence advances 2026-09-23 →
    2026-10-05. Abstract + author + date verified via arXiv API this session.
  - 2026-W42 recalibration (Amendment I version-history spot-check): Li Lai's 2610.06838 found
    silently revised to v2, updated 2026-10-15 — only 2 days old, missed by both the 10-06 daily's
    own creation check and every subsequent daily/weekly on this trend. last_evidence advances
    2026-10-05 → 2026-10-15. Same author/title; the specific nature of the v2 change was not
    re-verified this session (abstract-level check only) — worth a closer look if it recurs as a
    live watch item. No change to Fauzan's own Zenodo record or Firsching's Lean repo. Stage held
    `seed`/medium (still no traditional peer review on the anchor claim).
  - 2026-11-13 (daily): a fourth author group extends the anchor technique — Fischler, Lai,
    Sprang, Zudilin, "Many more odd zeta values are irrational"
    (https://arxiv.org/abs/2611.16156, v1 2026-11-12) — improves the known asymptotic count of
    irrational odd zeta values, explicitly citing "the Hankel determinant method that appeared in
    the proof that ζ(5) is irrational posted by Fauzan" as one of its combined techniques. Wadim
    Zudilin is a leading transcendence-number-theory specialist — a credible author independently
    building on the anchor method (not merely commenting on it), the strongest methodological
    endorsement this trend has received yet. Caught via today's math.NT title-triage sweep.
    last_evidence advances 2026-10-15 → 2026-11-12. Confidence held `medium` (the anchor claim
    itself remains unrefereed). Abstract/authors verified via arXiv API this session.

### Advances in poset linear-extension theory (Kahn-Saks conjecture resolved; first 1/3-2/3 conjecture progress in 30 years)
- stage: seed | confidence: medium | first_seen: 2026-09-28 | last_evidence: 2026-12-14
- what: two companion results posted the same day resolve/advance two of order theory's most famous
  conjectures on linear extensions of posets. Max Aires proves the Kahn-Saks conjecture (1984)
  outright: sufficiently large poset width forces the balancing coefficient δ(P) arbitrarily close to
  1/2. A companion paper by Aires with Swee Hong Chan, Igor Pak, and Greta Panova gives the first
  general improvement to the classical 1/3–2/3 conjecture's balance constant in over 30 years,
  beating the Brightwell–Felsner–Trotter (1995) bound by a small ε. Domain-cadence landmark (a
  decades-old named conjecture resolved outright) with directly related progress on an even more
  famous, still-open conjecture in the same subfield, by credible authors (Pak, Panova are
  established combinatorialists).
- evidence:
  - 2026-09-25 — https://arxiv.org/abs/2609.30895 — Max Aires, "Proof of the Kahn Saks Conjecture":
    resolves the 1984 Kahn-Saks conjecture that large poset width forces the balancing coefficient
    toward 1/2 (abstract verified via direct arXiv page this session, v1 2026-09-25).
  - 2026-09-25 — https://arxiv.org/abs/2609.30888 — Aires, Chan, Pak, Panova, "Breaking the Infinite
    Barrier in the 1/3–2/3 Conjecture": first general improvement to the balance constant since
    Brightwell-Felsner-Trotter 1995 — "the first general result towards the 1/3-2/3 conjecture in
    over 30 years" (abstract verified via direct arXiv page this session, v1 2026-09-25; W44
    version-history spot-check: silently revised to v2, updated 2026-10-28 — no new group/claim,
    same author/result, folded in for the record).
  - 2026-12-14 — https://hexagonmath.org/2612.01981v2 — Swee Hong Chan, "A finite roadmap to the
    1/3–2/3 conjecture": presents an algorithm producing a finite-time proof of the FULL conjecture
    PROVIDED a slightly stronger version holds for a large but finite family of posets; reports two
    ChatGPT-obtained results establishing that stronger version for posets of width ≤5 and width
    ≥30 — the paper's own text states plainly "We claim no credit for either of these two results,"
    sharing them only because the community may find them of interest. Opened and read directly via
    `curl` this session (traced from Gil Kalai's Dec 25 round-up post, which names and links both
    this paper and the Heilman manuscript below).
  - 2026-12-14 — https://hexagonmath.org/2612.02085v1 — Steven Heilman, "A computer-assisted proof
    of the 1/3–2/3 conjecture": claims to CLOSE Chan's roadmap, giving a complete computer-assisted
    proof of the conjecture as formulated by Kislitsyn (1968) and independently by Fredman–Linial
    (1984) — every finite poset that is not totally ordered has a pair whose linear-extension
    precedence probability lies in $[1/3,2/3]$. Page's own provenance tag: "Primarily AI-generated"
    (generated by GPT-6.3 Astra, per Kalai's post, using Chan's suggested strategy) — EXTREME
    caution, the heaviest tier this ledger applies: neither of the two finite-width legs this proof
    depends on (width ≤5, width ≥30) has been checked by any named human, by Chan's own explicit
    disclaimer above. Opened and read directly via `curl` this session.
- notes: 2026-12-30 (daily): MAJOR DEVELOPMENT, chasing the 2026-12-29 queue flag — the 1/3-2/3
  conjecture (Kislitsyn 1968 / Fredman–Linial 1984, ~58 years old, one of order theory's most
  famous open problems, independently studied for decades by Kahn–Saks, Brightwell–Felsner–
  Trotter, Peczarski, Sah, and many others) is now CLAIMED FULLY RESOLVED: Chan's human-authored
  roadmap reduces the general conjecture to a finite remaining case (widths 6–29, closing the gap
  his own width-≤5/≥30 AI-obtained results leave), and Heilman's wholly AI-generated manuscript
  claims to complete it. Held at `seed`/`medium` (NOT promoted to a resolved landmark, NOT raised
  in confidence): this is the AI-math-disclosure pattern this ledger treats with maximum caution —
  Chan, the one credentialed human author involved, explicitly disclaims credit for the two
  load-bearing finite-width results, and Heilman's own completion is "Primarily AI-generated" with
  no stated human verification. last_evidence advances 2026-10-28 → 2026-12-14. Watch for (top
  priority): any named mathematician (Kahn, Saks, Brightwell, Peczarski, or the broader order-
  theory community) independently checking either finite-width computation or the roadmap's own
  reduction step; a Lean/computer-algebra certificate; or a found gap.
- notes: 2026-09-28 (daily, seed creation): both posted the same day by an overlapping author team
  (Aires common to both); captured via the full math category-rotation sweep (math.CO), part of the
  Monday weekend-backlog batch. Not yet an independent-multi-group DIRECTION trend (one author
  cluster) but qualifies under the domain's landmark-single-result bar (Kahn-Saks resolved outright),
  with the 1/3-2/3 progress bundled as directly related context. Unrefereed preprints — watch for
  referee outcomes and whether a second group engages with the 1/3-2/3 improvement.
  - 2026-W44 recalibration (Amendment I version-history spot-check): 2609.30888 (Aires–Chan–Pak–
    Panova) found silently revised to v2, updated 2026-10-28 — POSTDATES the recorded last_evidence
    (2026-09-25); last_evidence advances 2026-09-25 → 2026-10-28 accordingly. 2609.30895 (Aires)
    shows no v-update. Same author/result, no new group. Not promoted.

### Proof of the Cassels–Swinnerton-Dyer conjecture for smooth cubic surfaces
- stage: dormant | confidence: medium | first_seen: 2026-09-28 | last_evidence: 2026-09-25
- what: Valery Alexeev and Stefan Schreieder give two independent proofs completing the
  Cassels–Swinnerton-Dyer conjecture (a cubic hypersurface has a rational point iff it has a
  zero-cycle of degree 1) for smooth cubic surfaces over arbitrary fields, closing the missing
  degree-4-point case that a ~50-year reduction chain (Coray 1976, extended by Voisin earlier in
  2026) had left open; they also separately settle the singular-cubic-surface case. Landmark single
  result in arithmetic/algebraic geometry — a classical named conjecture fully resolved in its
  cubic-surface case.
- evidence:
  - 2026-09-14 (v1), last revised 2026-09-25 (v3) — https://arxiv.org/abs/2609.15930 — Alexeev,
    Schreieder, "Two proofs of the Cassels-Swinnerton-Dyer conjecture for cubic surfaces": completes
    Coray (1976)/Voisin (2026)'s reduction to the degree-4-point case with two independent arguments,
    plus a separate treatment of singular cubic surfaces (abstract verified via direct arXiv page
    this session).
- notes: 2026-09-28 (daily, seed creation): captured via the full math category-rotation sweep
  (math.AG, cross-listed math.NT); the v3 revision (09-25) is what surfaced it in today's fresh-batch
  window even though v1 predates by ~2 weeks. Single-group landmark; unrefereed preprint — watch for
  referee/community reaction, and check whether Voisin's own cited 2026 reduction paper (not
  independently opened this session) belongs on this ledger too.
- notes: 2026-11-24 (daily): DORMANCY PROBE (owed, now run) — `last_evidence` hits the 60-day
  domain-cadence line exactly today. Probed the paper's own arXiv page (still v3, no newer
  revision) plus an independent web search for commentary — found none (no referee outcome, no
  citing/engaging paper beyond a generic unreviewed-claims aggregator). Empty probe → move to
  `dormant`. Re-check at the 120-day archive line (~2027-01-23) or sooner if engagement appears.
  Voisin's own cited reduction paper still not independently opened (standing chase item).

### Resolution of Graham's rearrangement conjecture (additive combinatorics)
- stage: seed | confidence: high | first_seen: 2026-09-29 | last_evidence: 2026-12-01
- what: Ronald Graham's 1971 conjecture — that any sequence of distinct nonzero residues mod a
  prime p can be reordered so that all partial sums are distinct — is fully resolved via a
  four-paper chain spanning four independent author groups (2022-2026), each extending the
  randomized method further, closing with a February 2026 paper giving the general case. Meets
  the multi-group DIRECTION bar directly (≥3 independent groups + concrete artifacts), not only
  the domain's landmark-single-result adaptation.
- evidence:
  - 2022-04-20 — https://arxiv.org/abs/2204.09666 — Müyesser, Pokrovskiy, "A random Hall-Paige
    conjecture": the randomized method later adapted to Graham's conjecture (abstract + authors
    verified via arXiv API this session).
  - 2024-09-11 — https://arxiv.org/abs/2409.07403 — Bedert, Kravitz, "Graham's rearrangement
    conjecture beyond the rectification barrier" (abstract + authors verified via arXiv API this
    session).
  - 2025-08-25 — https://arxiv.org/abs/2508.18254 — Bedert, Bucić, Kravitz, Montgomery, Müyesser,
    "On Graham's rearrangement conjecture over $\mathbb{F}_2^n$" (abstract + authors verified via
    arXiv API this session).
  - 2026-02-17 — https://arxiv.org/abs/2602.15797 — Pham, Sauermann, "On Graham's rearrangement
    conjecture": the general case, officially closing the 55-year-old problem (abstract + authors
    verified via arXiv API this session).
  - 2026-08-08 (found 2026-11-28, W48 dormancy-probe catch) — https://arxiv.org/abs/2608.10015 —
    Costa, Della Fiore, Feng, Liu, "Kneserized Anticoncentration and Reverse Absorption for
    Graham's Rearrangement Conjecture": extends the resolved prime case to composite cyclic groups
    $\mathbb{Z}_{tp}$, building directly on Pham–Sauermann. Abstract + authors verified via direct
    arXiv API fetch this session.
  - 2026-10-25 (found 2026-12-01, DORMANCY PROBE catch) — https://arxiv.org/abs/2610.34424 —
    "Graham's rearrangement conjecture in finite abelian groups": extends the result once more,
    from the composite-cyclic case above to EVERY sufficiently large finite abelian group (not just
    cyclic), also resolving a related conjecture of Alspach and Liversidge for large sets. Abstract
    + date verified via direct arXiv API fetch this session.
  - 2026-10-29 (found 2026-W52 DORMANCY PROBE) — https://arxiv.org/abs/2610.40712 — Nguyen, Tran,
    Vu, "Anti-concentration and Graham's rearrangement problem in finite abelian groups": a SECOND,
    fully independent author group proves the Alspach–Liversidge conjecture IN FULL for every finite
    abelian group (probabilistic/absorption method, a new Fourier-moment estimate), not merely for
    large sets as the already-tracked 2610.34424 does — independent corroboration of the general
    abelian case via a different route. Abstract + authors verified via `export.arxiv.org` API this
    session.
  - 2026-12-01 (found 2026-W52 DORMANCY PROBE) — https://arxiv.org/abs/2612.02209 — Kuang, Wang,
    "Graham's rearrangement conjecture in finite groups": extends the result past abelian groups
    entirely — any sufficiently large subset of the non-identity elements of ANY finite group (not
    just abelian) admits such an ordering, via an additive-dimension criterion and random-walk
    return probabilities on Cayley digraphs; a third, most-general extension yet. Abstract + authors
    verified via `export.arxiv.org` API this session.
- notes: 2026-09-29 (daily, seed creation): caught via a Quanta Magazine piece ("Mathematicians
  Harness Randomness To Crack a 55-Year-Old Conjecture," 2026-09-28, Shalma Wegsman) found in the
  community-pulse digest sweep; all four arXiv ids opened and verified this session (a ~7-month-old
  capture-leak catch on the final paper, which posted quietly in February). Four distinct author
  groups across four years is itself a DIRECTION-bar case, seeded at `high` confidence given the
  closing paper plus named-expert corroboration (Noga Alon, quoted in the Quanta piece, on the
  proof's significance). Watch for follow-on generalizations (the conjecture's higher-order/
  non-prime-modulus variants).
  - 2026-W40 recalibration (dormancy-clock clarification, no action): `last_evidence` (2026-02-17)
    is nominally 228 days old today, which would read as past even the 120-day archive line — but
    this trend was only first_seen 2026-09-29 (4 days ago) and the conjecture is a RESOLVED landmark
    (the "evidence" is the closing paper's actual publication date, not a signal of continuing
    activity). Per the precedent set for the Ramsey trend at its own creation (W27/W28: "NOT marked
    dormant despite the evidence gap because the trend was only created N days ago"), a freshly
    created trend's dormancy clock should run from when THIS LEDGER started tracking it, not from
    an old backlog artifact's own date — so this is NOT a dormancy case. No fresh follow-on
    generalization surfaced this week. Watch continues; this note exists so a future session does
    not mechanically read the raw day-count and misfire an archive action.
  - 2026-W42 recalibration (Amendment I version-history spot-check): two of the four prior-art
    evidence lines found silently revised, both over a year old and low-materiality but genuine
    previously-unnoticed revisions — 2204.09666 (Müyesser–Pokrovskiy) to v3, updated 2025-02-25;
    2409.07403 (Bedert–Kravitz) to v2, updated 2025-01-07. Both same title/authors, predating this
    trend's own creation by well over a year; no change to the trend's own last_evidence (set by
    the 2602.15797 closing paper, unaffected). No fresh follow-on generalization this week.
  - 2026-W48 recalibration (DORMANCY PROBE, first_seen hits the 60-day line today per the W40
    clarification's own convention): probed via an independent web search for exactly the
    follow-on generalization this trend has been watching for — NOT empty. Costa, Della Fiore,
    Feng, Liu, "Kneserized Anticoncentration and Reverse Absorption for Graham's Rearrangement
    Conjecture" (arXiv:2608.10015, 2026-08-08) extends the conjecture to COMPOSITE cyclic groups
    $\mathbb{Z}_{tp}$ (for strongly-sequenceable $\mathbb{Z}_t$ and large prime $p$), building
    directly on Pham–Sauermann's closing paper and Bedert–Kravitz; a companion paper by the same
    group, "New bounds for (weak) sequenceability in $\mathbb{Z}_k$" (arXiv:2602.19989, 2026-02-23)
    also engages the same general-abelian-group open question the trend's own `what` field flags.
    Both abstracts verified via direct arXiv API fetch this session. HELD at `seed`/`high` (a
    genuine follow-on, but not itself a new independent resolution of the main conjecture — the
    general-abelian-group case remains open, as 2602.19989 states explicitly); added as a 5th
    evidence line (within cap) and last_evidence advances 2026-02-17 → 2026-08-08. NOT dormant.
  - 2026-12-01 (daily, DORMANCY PROBE catch, NOT dormant): the general-abelian-group open question
    flagged by the W48 probe above is itself now resolved — arXiv:2610.34424 (2026-10-25, found via
    this session's search-based probe of exactly that open question) extends the result to every
    sufficiently large finite abelian group. Added as a 6th evidence line; last_evidence advances
    2026-08-08 → 2026-10-25. Genuinely active follow-on chain, not quiet — stays `seed`/`high`.
  - 2026-W52 recalibration (DORMANCY PROBE, 62 days quiet crossed the line today): NOT empty — a web
    search targeted at exactly this trend's own watch item (the general-finite-group case) surfaced
    TWO further independent follow-ons: Nguyen–Tran–Vu's full (not merely large-set) proof of
    Alspach–Liversidge for every finite abelian group, and Kuang–Wang's extension past abelian
    groups entirely to arbitrary finite groups. Added as 7th/8th evidence lines; last_evidence
    advances 2026-10-25 → 2026-12-01. A genuinely thriving follow-on chain (now 4+ independent author
    groups across 3 months on the general-group generalization alone) — stays `seed`/`high`, not
    dormant.

### The Hopf problem — a complex structure on S⁶ (Alpöge/Claude, 1947 problem)
- stage: seed | confidence: medium | first_seen: 2026-10-01 | last_evidence: 2026-12-02
- what: Heinz Hopf's 1947 problem — does the six-dimensional sphere S⁶ admit an integrable complex
  structure? — one of the most famous open problems in differential geometry (Borel–Serre: only S²
  and S⁶ even admit *almost*-complex structures). Levent Alpöge (Anthropic), using an internal
  Claude model, self-published a claimed construction on 2026-08-23/24: a family of complex
  threefolds diffeomorphic to S⁶, built from a (3,4,∞)-triangle-group modular family of 2-tori
  completed at three special fibres. DOMAIN-CADENCE LANDMARK (resolution of a 79-year-old named
  problem) — EXTREME unrefereed-preprint caution: off-arXiv, self-published, and this exact problem
  has a troubled history (Gábor Etesi's 2015 *J. Math. Phys.* claim is now widely regarded as flawed
  per the MathOverflow thread below). AI-WATCH: note the Claude assistance, track the mathematical
  result.
- evidence:
  - 2026-08-23/24 — https://alpo.ge/s6.pdf — Alpöge (communicating a Claude-generated construction),
    "The (3,4,∞) modular family of 2-tori, completed at its three special points, is a complex
    structure on S⁶": the original manuscript. Opened directly this session (PDF fetched and read).
  - 2026-08-27 — https://philip-engel.github.io/S6.pdf — Philip Engel (U. Illinois Chicago),
    "Complex structures on S6": an independent expository write-up reconstructing and explaining the
    geometric ideas of the construction (period maps, Kodaira fillings at the three special fibres).
    Opened directly this session.
  - 2026-09-27 — https://arxiv.org/abs/2609.33785 — Jeff Viaclovsky (UC Irvine), "A two-parameter
    family of complex structures on S⁶": an INDEPENDENT arXiv paper constructing a second, different
    two-parameter family of complex structures on S⁶ (from a rational elliptic surface with singular
    fibers III*,I₁,I₁,I₁), explicitly built atop and contrasted with "the original Alpöge–Claude
    examples" — the strongest peer-track-record corroboration signal found this session (an
    established differential geometer treating the base construction as solid enough to extend).
    Abstract + author verified via arXiv API this session.
  - 2026-12-02 — https://hexagonmath.org/2612.00165 — Floris Alderliefste, "The (3,4,∞) family of
    complex six-spheres. IV. Smooth monodromy in the group of homotopy seven-spheres": Paper IV of
    a 5-paper hexagonmath series computing the smooth monodromy of marked torus-fibred complex
    six-spheres valued in Θ₇≅Z/28, directly citing and building on "Claude and L. Alpöge['s]" 2026
    manuscript (this trend's founding artifact). MAXIMUM caution: the page's own provenance
    statement labels the text "Primarily AI-generated" (GPT-5.6 Sol, GPT-6 Astra, Claude Fable 5.2,
    Claude Opus 5.5) and states plainly "No human has checked the mathematics" — a further
    AI-generated extension of the construction, NOT independent human corroboration (unlike
    Viaclovsky/Engel above). Opened directly via `WebFetch` this session.
- notes: 2026-10-01 (daily, seed creation, COVERAGE-GAP): caught via a Scientific American piece
  ("AI solves 79-year-old math mystery of six-dimensional spheres") found in today's community-pulse
  digest sweep — a 5+ week-late capture (original claim 2026-08-23/24), flagged in today's report as
  a genuine coverage miss, not a fresh find (none of alpo.ge/philip-engel.github.io/2609.33785 were
  in `TRENDS.md` before today). Vetting status: Boris Alexeev (OpenAI) reportedly posted a Lean
  formalization of the construction to GitHub on 2026-08-27 (per a MathOverflow answer — NOT
  independently opened this session, so not logged as its own evidence line); MathOverflow's thread
  on "Is there a complex structure on the 6-sphere?" shows a MIXED reaction — at least one answer
  states "I do not think that proof is correct" — alongside Robert Bryant's (Duke) more cautiously
  positive "there seems to be an emerging consensus that the construction is plausible" (quoted in
  the Scientific American piece). Confidence held medium (not high): a real independent-mathematician
  extension (Viaclovsky) plus a reported Lean formalization are meaningful technical signals, but
  there is no completed peer review and open mathematician-level disagreement on correctness. Watch
  for: a peer-reviewed outcome, direct confirmation/refutation from a named specialist, or the
  Alexeev Lean repo opened and verified directly.
  - 2026-12-01 (daily, DORMANCY PROBE → dormant): 61 days since this ledger started tracking
    (first_seen), with no further activity found. Probed on the channels this trend's own evidence
    comes from: the MathOverflow "Is there a complex structure on the 6-sphere?" thread (opened
    directly this session) is UNCHANGED since the original Aug-23/24 comments — no new answer, no
    resolution of the "mixed reaction" noted at creation; a targeted search for the reported
    Alexeev Lean repo and for any peer-reviewed outcome found nothing newer than this trend's
    existing evidence. Genuinely quiet, not a capture failure — moved to `dormant` per the domain-
    cadence 60-day window (AGENTS.md § Domain cadence). Re-check on any future signal naming Alpöge,
    Viaclovsky, Engel, or S⁶ specifically.
  - 2026-12-02 (daily, REACTIVATION, dormant → seed): hexagonmath's `/rss/all` batch sweep surfaced
    a new 5-paper series on this exact construction (Floris Alderliefste, see evidence) — genuine
    new activity inside what was, as of yesterday, a confirmed-empty dormancy window. Held at
    `seed`/medium, NOT raised: the new paper is wholly AI-generated with explicit "no human has
    checked the mathematics" disclosure — a further unverified extension, not the independent
    human-expert vetting signal this trend is actually watching for. Per-submitter concentration
    note: Alderliefste also submitted two other hexagonmath items today (queued below) — 1st of
    several same-day items from this submitter on this ledger. Watch continues for: a peer-reviewed
    outcome, direct confirmation/refutation from a named specialist, or the Alexeev Lean repo opened
    and verified directly.

### Resolution of Lehmer's 1965 permutation conjecture (neighbor-swap Hamiltonicity)
- stage: dormant | confidence: medium | first_seen: 2026-10-02 | last_evidence: 2026-10-02
- what: D.H. Lehmer conjectured in 1965 that the permutations of every multiset admit an
  "imperfect Hamiltonian traversal" by adjacent (neighbor) swaps — posed as an unsolved research
  problem in Knuth's *The Art of Computer Programming*. Tom Verhoeff (TU Eindhoven), who in 2017
  reformulated the conjecture as the Hamiltonicity of a derived graph N(S) on non-stutter words
  (with two known exceptional families), now proves that reformulation — and with it Lehmer's
  original conjecture — via a hypercube-partition argument gluing Hamiltonian cycles along a
  spanning tree, reducing the single-odd-multiplicity case to a 1992 theorem of Stachowiak.
  DOMAIN-CADENCE LANDMARK: a 61-year-old named conjecture, posed in a canonical reference (Knuth),
  now resolved. Confidence raised above the usual single-author-preprint floor because the proof
  is accompanied by a complete Lean 4 / Mathlib formalization, machine-checked against brute-force
  graphs for the finite base cases — axis 5 (computer-assisted/formalized math) overlap, similar
  in kind to the already-tracked ζ(5)/FLT Lean-verification precedents. Still an unrefereed preprint
  (hype-skepticism caution applies to the human-written proof narrative even though the Lean
  artifact is machine-checked).
- evidence:
  - 2026-10-01 — https://arxiv.org/abs/2610.01240 — Tom Verhoeff, "A proof of Lehmer's permutation
    conjecture for neighbor-swap graphs": the resolution, with an accompanying Lean 4 formalization
    checked against brute-force graphs. Abstract + author + date verified via arXiv API this
    session (v1, submitted 2026-10-01); full abstract opened and read.
- notes: 2026-10-02 (daily, seed creation): caught in today's full math.CO RSS sweep (same-day
  v1). Domain-cadence landmark bar met (61-year-old conjecture, canonical-reference provenance,
  Lean-formalized) — promoted straight to seed rather than queued, per the ζ(5)/FLT precedent of
  weighting a machine-checked formalization above the usual unrefereed-single-author floor. Watch
  for: the Lean repository itself opened and verified directly (not yet done this session — only
  the arXiv abstract was read), and any community/referee reaction.
  - 2026-12-01 (daily, DORMANCY PROBE → dormant): 60 days since first_seen, zero follow-on evidence
    added since creation. Probed this session: a targeted search for Verhoeff's Lean repository and
    for any community/referee reaction on this specific conjecture found nothing beyond the
    original arXiv preprint (a same-named but UNRELATED repo, `dillon-11/lehmer-E10`, concerns
    Lehmer's 1933 Mahler-measure conjecture, not this permutation conjecture — confirmed distinct,
    not a match). Genuinely quiet — moved to `dormant` per the domain-cadence 60-day window
    (AGENTS.md § Domain cadence). Re-check on any future signal naming Verhoeff or the neighbor-swap
    graph construction specifically.

### Proof of the Linear Hadwiger Conjecture (Norin–Steiner, GPT-6 Astra-assisted)
- stage: seed | confidence: medium | first_seen: 2026-10-06 | last_evidence: 2026-11-03
- what: claims a full proof of the LINEAR Hadwiger conjecture — there exists a constant C such that
  every K_t-minor-free graph is Ct-colorable — the asymptotic/linear form of Hadwiger's 1943
  conjecture that has been a central target of structural graph theory for decades (the strongest
  prior published bound, O(t log log t)-colorability, is due to Delcourt–Postle and Norin–Song,
  2023/2024; the original EXACT (t-1)-colorability form of Hadwiger's conjecture remains open and is
  NOT addressed by this paper). Authors: Sergey Norin (McGill) — one of the field's leading
  researchers on exactly this problem, co-author of the prior best bound — and Raphael Steiner, who
  is independently already active on this ledger's Hadwiger cluster (co-author of the 2026-09-29
  "Disproof of the dominating Hadwiger conjecture," arXiv:2609.35361, already queued). The paper's
  own abstract states plainly: "The proof was found by GPT-6 Astra, following the directions by the
  authors." DOMAIN-CADENCE LANDMARK (resolution of a major, heavily-studied named conjecture) —
  EXTREME unrefereed-preprint + AI-disclosure-lane caution: two days old, zero independent human
  engagement yet, and an extraordinary claim (a full resolution would be one of the most significant
  graph-theory results of the year). AI-WATCH: note the GPT-6 Astra assistance; track the
  mathematical result, not the model.
- evidence:
  - 2026-10-04 (v1) — https://arxiv.org/abs/2610.05291 — Sergey Norin, Raphael Steiner, "A Proof of
    the Linear Hadwiger Conjecture": states $K_t$-minor-free graphs are $Ct$-colorable for some
    absolute constant $C$; proof credited to GPT-6 Astra under the authors' direction. Abstract +
    authors + date verified via arXiv API this session.
  - 2026-10-16 (v2 of 2026-10-07) — https://arxiv.org/abs/2610.10831 — David R. Wood (Monash), an
    independent, named, leading structural-graph-theory expert, "Tweaking the constant in the
    Linear Hadwiger Theorem": uses AI assistance to optimise Norin–Steiner's argument, sharpening
    their own order-$10^{100}$ constant to the explicit bound $\chi(G)\le 1{,}118{,}430\cdot
    \mathrm{had}(G)$. Independent expert engagement with the proof's substance (not merely a
    citation) — abstract/author/dates verified via direct arXiv fetch this session.
  - 2026-11-03 — https://functor.network/user/3333/entry/2047 — Bogdan Grechuk, "Hadwiger's
    Conjecture: False but Almost True": an independent expository synthesis explicitly tying this
    proof together with the already-tracked OpenAI disproof of the ORIGINAL (exact) Hadwiger
    conjecture — "the two results complement each other beautifully: although Hadwiger's conjecture
    is false, it is true up to a constant factor." Opened directly via `tvly extract` this session
    (found via today's dormancy-probe search); a previously-uncaptured independent-expert-engagement
    item, same class as David Wood's refinement above.
- notes: 2026-10-06 (daily, seed creation): caught in today's full math.CO RSS sweep (same-day v1,
  2 days old). Promoted straight to seed per the Hopf-problem/S⁶ (Alpöge–Claude) and ζ(5)/Lehmer
  precedents — a named, credentialed mathematician (here, the field's own leading expert on this
  exact problem) presenting an AI-assisted result under their own name clears the domain-cadence
  landmark bar even pre-referee; confidence held at medium (not high) given zero independent
  engagement so far and the sheer size of the claim. Watch for: referee/community reaction (expect
  fast, high-profile scrutiny given Norin's standing in this exact subfield), any gap found, and
  whether this interacts with the already-tracked "dominating Hadwiger" disproof (same Steiner,
  different sub-conjecture — the two are logically independent, not a contradiction).
- notes: 2026-12-03 (daily, DORMANCY PROBE — the trend sat at exactly 60 days quiet by its
  recorded last_evidence): probed arXiv math.CO/the trend's own citation trail + a `tvly search`
  news sweep rather than moving to dormant on the raw date gap. Result: CAPTURE FAILURE, not
  silence — David Wood's independent constant-optimization paper (evidence above, dated 2026-10-07/
  revised 2026-10-16) had never been captured; this is exactly the independent-expert-engagement
  signal this ledger's hype-skepticism tracking wants and was sitting unrouted. Captured now;
  last_evidence advances 2026-10-04 → 2026-10-16, so the trend is NOT dormant (46 days quiet from
  the corrected date). Also found via the same search: a Lean 4 formalization
  (github.com/snorin239/LinearHadwiger, self-formalization by the paper's own authors via Codex,
  build green as of 2026-09-25) and a related-but-distinct "shorter proof of the linear LIST
  Hadwiger conjecture" (arXiv:2610.01946) — noted, not separately queued (a different named
  sub-conjecture, self-formalization not independent verification). Confidence held at `medium`:
  Wood's refinement engages with and builds on the proof's conclusion, not a from-scratch
  independent re-derivation or a human-digested correctness read of the GPT-6 Astra argument
  itself — still no referee report or explicit "I checked this and it's correct" from an outside
  expert.
- notes: 2026-12-14 (daily, DORMANCY PROBE — 59 days quiet by last_evidence, one day short of the
  60-day line): probed via `tvly search` on "Linear Hadwiger conjecture Norin Steiner referee review
  December 2026" — a second CAPTURE FAILURE found, same pattern as the Dec-3 probe: Bogdan Grechuk's
  Nov-3 expository synthesis (evidence above) had never been captured. last_evidence advances
  2026-10-16 → 2026-11-03, so NOT dormant (42 days quiet from the corrected date). Confidence held
  `medium` — still no referee report or from-scratch independent re-derivation, only expository
  engagement with the conclusion.

### Refutation of the 3SUM and APSP hypotheses (Alman–Vassilevska Williams, Claude-discovered)
- stage: seed | confidence: medium | first_seen: 2026-10-09 | last_evidence: 2026-11-12
- what: axis-1/axis-5 DOMAIN-CADENCE LANDMARK (AI-discovered, human-confirmed, Lean-formalized): the
  first polynomial-factor improvements over the textbook running times for 3SUM and All-Pairs
  Shortest Paths (APSP) — two of fine-grained complexity theory's oldest, most-studied barriers
  (the 3SUM hypothesis dates to the 1990s; the APSP hypothesis anchors a large body of conditional
  lower bounds). Josh Alman (Columbia) and Virginia Vassilevska Williams (MIT, a co-originator of
  the fine-grained-complexity framework these hypotheses sit in) give a deterministic $O(n^{1.9992})$
  3SUM algorithm and an $O(n^{2.9995})$ APSP algorithm, REFUTING both hypotheses outright, plus (via
  known reductions) the Exact Triangle hypothesis, the Zero-Weight $k$-Clique hypotheses, and three
  rectangular Online Matrix-Vector conjectures — all via one new algorithm for "thin" matrix
  products built from a Coppersmith/Schönhage rectangular-multiplication variant. Per the paper's own
  abstract (opened directly via the arXiv HTML full-text this session): "Claude, an AI model
  developed by Anthropic, discovered the algorithm that refutes" the hypotheses; the two named
  human authors then "worked to understand, simplify, strengthen, and extend" it, and "Claude also
  verified this paper's main results using the Lean 4 proof assistant" with Mathlib — matching this
  ledger's standing AI-discovered/human-confirmed pattern (the Komlós/Beck-Fiala trend) PLUS an
  independent Lean-formalization verification signal (the Hopf-problem/S⁶, FLT precedents), a
  stronger combination than either alone. Unrefereed-preprint caution still applies (5 days old,
  no independent human engagement yet beyond the named co-authors) but the established-researcher
  co-authorship + Lean-checked main results clears the domain-cadence landmark bar pre-referee, per
  the Hadwiger/Hopf-S⁶ precedent.
- evidence:
  - 2026-10-05 (v1) — https://arxiv.org/abs/2610.06783 — Josh Alman, Virginia Vassilevska Williams,
    "Truly Subquadratic 3SUM and Truly Subcubic APSP via Triangles in Sparse Lopsided Graphs":
    $O(n^{1.9992})$ 3SUM, $O(n^{2.9995})$ APSP, refuting both hypotheses + Exact Triangle +
    Zero-Weight $k$-Clique + three rectangular OMv conjectures (van den Brand–Nanongkai–Saranurak).
    Abstract/authors/date verified via arXiv API; the AI-discovery/Lean-verification statements
    verified via the arXiv HTML full-text (`arxiv.org/html/2610.06783v1`) this session — present in
    the paper's own abstract/intro, not only secondary coverage.
  - 2026-10-08 (commit date; found 2026-10-09) — https://github.com/anthropics/formal-math —
    `3sum-apsp/` subdirectory: Anthropic's Lean 4/Mathlib formalization of the paper's headline
    theorems, Palomar-registry comparator-checked. Repo README table (opened directly via
    `raw.githubusercontent.com` this session) confirms the project and its toolchain pin.
  - 2026-10-11 (v1) — https://arxiv.org/abs/2610.15663 — Karingula, Lovett, "A simplified proof of
    polynomial improvements for 3SUM and APSP": an independent HUMAN simplification of the
    Alman–Vassilevska Williams result (weaker exponents, built on Schönhage's inner/outer-product
    identity via "selected-entry matrix multiplication"), a positive independent-engagement/
    vetting signal distinct from the named co-authors or the Lean formalization. Abstract/authors
    verified via arXiv API this session; found via today's exploration-slot pass over cs.CC.
  - 2026-11-12 — https://hexagonmath.org/2611.00388v1 — "Which Fine-Grained Lower Bounds Survive
    the Refutation of 3SUM and APSP?": a follow-on analysis determining which conditional lower
    bounds derived from the now-refuted hypotheses still survive, and extending Majdoddin's
    triangle-counting method to a wider exponent range ($\varepsilon<0.17843$ when prescribed
    edges are known in advance), confirming Majdoddin's own numerical estimate. Opened and read
    via the hexagonmath `/rss/all` feed this session.
- notes: 2026-10-09 (daily, seed creation): caught via the GitHub repo-watch lane — the
  `anthropics/formal-math` README's project table gained a SECOND row (`3sum-apsp/`, alongside the
  already-tracked `zeta23/` zeta-zeros formalization); the underlying arXiv paper itself (2610.06783,
  2026-10-05) was NOT separately caught by this session's math/physics category sweep (it crosses
  cs.DS/cs.CC, outside the swept math/physics category set) — a title-blind, category-blind miss
  the GitHub watch lane happened to catch instead; worth the weekly considering whether cs.DS/cs.CC
  need a standing (not just off-axis-rotation) presence given this is the second complexity-theory
  landmark this ledger has caught off-category (after the 2608-era Linear-Hadwiger-adjacent misses).
  Promoted straight to seed per the Komlós/Beck-Fiala (AI-discovered) and Hopf-S⁶/FLT
  (Lean-formalized) precedents combined. Also added to `study_shelf`. Watch for: independent human
  engagement/citations, a referee outcome, or a found gap in either the algorithm or the Lean
  formalization.
  - 2026-10-15 (daily): FIRST independent human engagement — Karingula–Lovett's simplified proof
    (see evidence) confirms the headline result holds up to independent scrutiny (weaker exponents,
    different technique), answering part of the "watch for" above. last_evidence advances
    2026-10-05 → 2026-10-11.
  - 2026-12-10 (daily, header-sync fix): the evidence list already held the 2026-11-12 hexagonmath
    follow-on (which fine-grained lower bounds survive) but the header `last_evidence` field was
    never advanced to match when that item was added in an earlier session — a ledger data-integrity
    gap caught this session while running the DORMANCY PROBE (the stale header made this trend look
    60+ days quiet by last_evidence alone). Corrected header `last_evidence` 2026-10-11 → 2026-11-12
    to match the evidence list's own newest date; no change to stage/confidence, no new primary.

### Proof of the hyperkähler SYZ conjecture (Engel–Mauri)
- stage: seed | confidence: medium | first_seen: 2026-10-09 | last_evidence: 2026-12-02
- what: axis-1 DOMAIN-CADENCE LANDMARK (resolution of a long-standing named conjecture): claims a
  full proof of the hyperkähler SYZ conjecture — that sections of a power of any non-trivial nef
  isotropic line bundle on a hyperkähler manifold define a Lagrangian fibration — the hyperkähler
  analogue of the Strominger–Yau–Zaslow mirror-symmetry conjecture, open and actively studied for
  ~15+ years (prior partial results, e.g. Bakker–Svaldi 2021, required extra hypotheses). NOT a
  fringe claim: a 2025 Engel–Filipazzi–Mauri–Svaldi paper on boundedness of hyperkähler varieties
  (arXiv:2507.00973, cited 17 times per this session's search) is explicitly CONDITIONAL on this
  exact conjecture, and both authors are core members of the ERC "HyperK" research program and the
  Simons Collaboration on Moduli of Varieties — i.e. this is a central open problem in an active,
  well-resourced research cluster the authors themselves belong to, not an isolated claim.
  Unrefereed-preprint caution applies (days old, no outside engagement yet) but established-
  researcher authorship in exactly this subfield clears the domain-cadence landmark bar pre-referee,
  per the LeBrun–Salamon/Linear-Hadwiger precedent.
- evidence:
  - 2026-10-08 (v1) — https://arxiv.org/abs/2610.12277 — Philip Engel, Mirko Mauri, "Hyperkähler SYZ
    conjecture": one-paragraph abstract states the full result. Abstract + authors + date verified
    via arXiv API this session.
- notes: 2026-10-09 (daily, seed creation): caught in today's math.AG fresh-batch triage (title
  alone named the conjecture). Corroborating context (Engel's 2025 conditional-boundedness paper,
  the ERC HyperK project, the Simons moduli-of-varieties collaboration) found via `tvly search` this
  session, not opened as evidence (secondary confirmation of significance only). Watch for: referee/
  community reaction, any gap found, and whether the 2025 Engel–Filipazzi–Mauri–Svaldi boundedness
  result becomes unconditional as a consequence.
  - 2026-12-08 (daily, DORMANCY PROBE — hit exactly 61 days quiet by last_evidence): probed this
    trend's own channel (math.AG) — no direct arXiv follow-up found by title/abstract search, but a
    genuine CAPTURE FAILURE surfaced via a citation trail from this session's category-rotation
    triage: Fu, Wang, Zheng, "Hyperkähler fourfolds with $b_2=23$ are of K3$^{[2]}$ type" (submitted
    to arXiv 2026-12-02, not yet indexed by the public API at fetch time — opened directly via the
    authors' own self-hosted PDF, `fujiemath.com/pdfs/hyperkahler-fourfolds-b2-23.pdf`) cites and
    USES the Engel–Mauri hyperkähler SYZ conjecture (as `[EM26]`) to construct a Lagrangian fibration
    in its own proof — a genuine independent-group application, not a passing mention. Not an empty
    probe → NOT moved to dormant; last_evidence advances 2026-10-08 → 2026-12-02. Confidence held
    medium (still no referee outcome on the Engel–Mauri paper itself).

### 2026 Nobel Prize in Physics — Francis Halzen / IceCube astrophysical neutrinos
- stage: dormant | confidence: high | first_seen: 2026-10-07 | last_evidence: 2026-10-06
- what: the Royal Swedish Academy of Sciences awarded the 2026 Nobel Prize in Physics to Francis
  Halzen (University of Wisconsin–Madison) "for decisive contributions to the IceCube Neutrino
  Observatory and the discovery of high-energy neutrinos of astrophysical origin" — a DOMAIN-CADENCE
  LANDMARK (the field's own highest recognition, crowning a foundational axis-3 discovery this radar
  already tracks via the IceCube source). Single laureate, official announcement, not an AI-assisted
  or unrefereed claim — confidence `high` from the outset (an official Nobel Committee decision is
  about as authoritative as a primary source gets in this domain).
- evidence:
  - 2026-10-06 — https://www.nobelprize.org/prizes/physics/2026/press-release/ — official Royal
    Swedish Academy of Sciences press release, opened directly this session: confirms laureate,
    institution, and citation wording verbatim.
  - 2026-10-06 — https://icecube.wisc.edu/category/news/feed/ — IceCube's own news feed (DAILY-tier
    primary source) corroborates: "Francis Halzen, IceCube principal investigator, wins 2026 Physics
    Nobel Prize," opened this session via the standing RSS heal.
- notes: 2026-10-07 (daily, seed creation): caught in today's routine IceCube news-feed check (the
  announcement happened 2026-10-06, one day before this session); cross-verified directly against
  the official nobelprize.org press release. SOURCES.md's "Prizes & recognition" list only tracked
  Abel/Breakthrough/Shaw/Fields — the Nobel Prize in Physics was a listed-but-missing coverage gap,
  now added (see SOURCES.md) with a chase-daily exception for the first week of October (Nobel
  announcement week), mirroring the existing ICM/Fields exception. Watch for: the Nobel Committee's
  "Popular information"/"Scientific background" documents (not yet opened this session) if more
  physics detail is needed later; no vetting-status tracking needed here (a Nobel award is not a
  provisional claim).
  - 2026-W49 recalibration (DORMANCY PROBE → dormant): 60 days since `last_evidence`/`first_seen`
    (the two are one day apart; this trend was never going to accumulate "evidence" beyond the
    award itself). Probed the trend's own channel (IceCube's news feed, checked routinely all
    week) and a targeted search for the Nobel Committee's "Popular information"/"Scientific
    background" documents — nothing further found, as expected: a single-laureate prize
    announcement is a TERMINAL event, not a developing story, so dormancy here reflects the
    trend's true, permanent state rather than a capture failure. Moved to `dormant` per the
    domain-cadence 60-day window for ledger truthfulness (same treatment as every other trend);
    will reach the 120-day archive line around 2026-12-26 absent some unexpected later
    development (e.g. a disputed-priority challenge), at which point it archives as an ordinary
    one-line post-mortem, same as any closed landmark.

### AI-assisted Lean formalization of the Hamilton–Perelman proof of the Poincaré Conjecture (two independent efforts)
- stage: seed | confidence: high | first_seen: 2026-10-07 | last_evidence: 2026-11-25
- what: PROMOTED from the observation_queue (was held there since 2026-09-29, arXiv:2609.33842) now
  that a SECOND, apparently independent team has published its own AI-assisted Lean 4 formalization
  of the same landmark result (axis 5, computer-assisted/formalized math) within 8 days of the first.
  Qin/Liao/Khaitan/Chow (2609.33842, 09-29) formalized the Hamilton–Perelman Ricci-flow-with-surgery
  proof of the smooth 3D Poincaré conjecture plus the Moise smoothing theorem (topological form).
  Zhang/Delaval/L.Chen/J.Chen/Xu/Liao/Jiang/C.Liu/Dong (2610.08329, 10-06) present a SEPARATE
  AI-assisted Lean 4 formalization effort, focused on the organizational/methodology side (proof
  blueprints, milestone statements enabling parallel agent work, human-intervention analysis) —
  DIFFERENT lead author and 9-person team vs. the first paper's 4; one shared surname ("Liao") but
  different given names (Yuan Liao vs. Yuxuan Liao) in the two author lists — treated as DISTINCT
  individuals absent contrary evidence, making this a genuinely independent second formalization,
  not a duplicate. Two independent formalization efforts of the same Millennium-Prize-adjacent
  theorem, each AI-assisted, within little over a week — this clears the "≥2 independent
  authoritative sources corroborate on concrete artifacts" confidence bar in addition to the
  single-landmark domain-cadence bar already met by the first paper alone (same precedent as
  Hadwiger/Hopf-S⁶/ζ(5)/FLT-in-Lean). Confidence held at `medium` (not `high`) because neither Lean
  artifact itself has been independently RUN/checked by a third party yet (per the FLT-in-Lean/
  Buzzard precedent) — two groups attempting the SAME formalization is a strong but not yet
  equivalent signal to independent verification of one.
- evidence:
  - 2026-09-27 (v1; CORRECTED 2026-10-17, W42 Amendment I check — a date-entry error, not a
    revision: this line had recorded 2026-09-29) — https://arxiv.org/abs/2609.33842 — Qin, Liao,
    Khaitan, Chow, "A Lean Formalization of the Hamilton–Perelman Proof of the Three-Dimensional
    Poincaré Conjecture": formalizes the smooth + topological 3D Poincaré conjecture. Abstract +
    authors verified via arXiv API (prior session).
  - 2026-10-06 (v1) — https://arxiv.org/abs/2610.08329 — Zhang, Delaval, Chen, Chen, Xu, Liao,
    Jiang, Liu, Dong, "An AI-Assisted Formalization of the Poincaré Conjecture": a second,
    differently-staffed AI-assisted Lean 4 formalization project of the same theorem, with an
    accompanying analysis of the human-in-the-loop workflow. Abstract + authors verified directly
    via arXiv API this session.
  - 2026-10-09 (v1) — https://arxiv.org/abs/2610.13897 — Liao, Qin, Chung, Khaitan, Zhang, Lin,
    Zhang, Zhu, Lu, Chow, "A Lean Formalization of the Hamilton–Perelman Proof of Thurston's
    Geometrization Conjecture": the SAME core team as the trend's first effort (2609.33842 —
    Liao, Qin, Khaitan, Chow all co-author both) escalates from the 3D Poincaré conjecture (a
    special case) to the FULL geometrization conjecture (every closed orientable 3-manifold
    decomposes into geometric pieces) — a substantially broader formalization target, not a
    duplicate. Abstract verified via arXiv API this session; no explicit AI-assistance statement
    in this paper's own abstract, inferred from the overlapping author team and methodology.
- notes: 2026-10-07 (daily, promotion from queue to seed): the second independent effort is the
  triggering event — caught in today's full math.GT/AT RSS category sweep. Watch for: whether the
  two teams' Lean repositories are cross-checked against each other (a natural next vetting step
  given they target the identical theorem), any referee/expert commentary (e.g. from Buzzard, who
  verified the FLT-in-Lean proof), and whether the "Liao"/"Liao" name coincidence is in fact the
  same individual working across both teams (would weaken, not strengthen, the independence case —
  flag for correction if confirmed either way).
  - 2026-10-12 (daily): the first team (Liao/Qin/Khaitan/Chow) escalates its own formalization from
    Poincaré to the full geometrization conjecture — caught via the daily math.DG sweep, not a new
    independent group but a major scope expansion on the same tracked effort. last_evidence
    advances 2026-10-06 → 2026-10-09.
  - 2026-12-08 (daily, DORMANCY PROBE — hit exactly 60 days quiet by last_evidence, PROMOTION
    confidence medium → high): probed this trend's own channel + an independent news search; found
    a genuine CAPTURE, not silence — the Justin Sun Prize, in collaboration with MathDB (a
    mathematical-verification platform built by Caltech professor Tony Yue Yu), awarded its FIRST
    prize (JSP-000007, announced ~2026-11-25) to Chow, Liao, Qin, and Khaitan specifically for their
    Lean formalization of the Hamilton–Perelman proof — and states MathDB has independently marked
    the formalization "Lean verified." This is the exact "independently RUN/checked by a third
    party" signal this trend's own creation note flagged as still missing (two groups attempting the
    same formalization being a weaker signal than one being independently verified) — now satisfied
    for the first team's artifact. Confidence raised medium → high accordingly. Not dormant;
    last_evidence advances 2026-10-09 → 2026-11-25. Opened directly via
    `hejustinsun.com/prize/announcements/...` (live page confirmed, Framer-rendered) and
    `hejustinsun.com/prize/laureates` (JSP-000007 entry) this session. Watch for: whether the second
    team's (Zhang/Delaval et al.) effort receives similar independent verification, and MathDB's own
    verification methodology/scope (not yet independently examined in depth this session).

### OpenAI's mass mathematical-results disclosure (github.com/openai/math, Oct 2026 — 722 manuscripts/372 result families)
- stage: seed | confidence: medium | first_seen: 2026-10-07 | last_evidence: 2026-12-31
- what: axis-5 AI-WATCH-LANE event (track the RESULTS, not the AI method): on 2026-10-06, OpenAI
  published "Sharing AI progress in mathematics" (openai.com) alongside a public GitHub repository,
  `github.com/openai/math` (Apache-2.0), containing 722 manuscripts organized into 372 "result
  families" across 17 mathematical disciplines, all produced by an unreleased internal frontier
  model. This is a DOMAIN-CADENCE LANDMARK by sheer scale alone — roughly 37× the size of the
  already-tracked "Ten Advances" disclosure (2026-08-01, queued) — and explicitly implements the
  agmai.org (IAS Advisory Group on Mathematics and AI) "Responsible Release" recommendations this
  ledger has been watching for since 2026-09-29. Many of the 372 families name long-standing,
  famous open problems; a non-exhaustive sample from the repo's own CONTENTS.md (titles + one-
  paragraph descriptions, opened directly this session): #002 a case of the full Birch–
  Swinnerton-Dyer formula (density-one quadratic twists, Selmer corank ≤1) — a Clay Millennium
  Prize Problem; #001 Milne's rationality conjecture for abelian varieties; #003 "the quasi-Riemann
  hypothesis" (a zero-free-region result for Dirichlet L-functions, per secondary press coverage);
  #004 Hilbert's tenth problem over ℚ; #005 irrationality of Catalan's constant; #018 the
  Margulis–Platonov conjecture; #087 the Mahler conjectures; #102 the Unique Games Conjecture;
  #107 matrix multiplication with exponent ≤9/4; #143 Hilbert's sixteenth problem (uniform limit-
  cycle bounds); #179 the circulant Hadamard conjecture; #266 exactly three mutually unbiased bases
  in dimension six; #304 the Hilbert–Smith conjecture. HEAVIEST possible hype-skepticism caution —
  this exceeds even the already-extreme "Ten Advances" and OpenAI Navier-Stokes precedents in
  scale: wholly AI-generated, UNREFEREED, from an unreleased model, with (per secondary press —
  CellCog, BigGo Finance, Unite.AI, opened via `tvly search` this session, NOT independently
  verified per-count by this radar) Lean formalizations for only ~162 of the 722 manuscripts'
  main results; average compute reported as ~3 hours of ChatGPT-Pro-equivalent thinking per result.
  PROVISIONAL across the board — track outcomes per-result as they individually surface (same
  protocol as the Ten Advances cluster, which already produced one independent-engagement signal
  and one misconduct finding against a single result). Held at `seed` (not merely queued) given the
  unprecedented scale is itself the landmark event, matching this ledger's domain-cadence precedent
  of seeding a landmark EVENT even pre-referee (Hadwiger/Hopf-S⁶ precedent) — but this is an explicit
  departure from the "Ten Advances" precedent (held at queue), flagged below for the next weekly to
  reconcile.
- evidence:
  - 2026-12-19 — https://raw.githubusercontent.com/openai/math/main/history.md — SPLIT INTO ITS OWN
    SEED TREND this session: result-family #386 (BSD rank equality over ℚ; general
    Tate–Shafarevich finiteness; RH for elliptic curves/symmetric powers; the Tate conjecture for
    divisors in positive characteristic) — see "OpenAI's claimed proof of the full
    Birch–Swinnerton-Dyer rank conjecture..." above, the single item this trend has explicitly
    watched for since first_seen. Full detail/PDF citations live on that new trend, not duplicated
    here. Opened directly via `raw.githubusercontent.com`/`pdftotext` this session.
  - 2026-10-07 — https://github.com/openai/math/blob/main/history.md — OpenAI's own changelog,
    opened directly via `raw.githubusercontent.com` this session: WITHDREW three manuscripts
    ("Algebraicity of Weil classes on split abelian eightfolds," "Algebraicity of Kuga–Satake
    Correspondences for K3 Surfaces," "The rational Hodge conjecture for products of K3 surfaces" —
    the last a case of the Hodge conjecture, a Clay Millennium Prize Problem) after a sign error
    invalidated a shared stabilization-trace-cancellation argument; separately REVISED 14 other
    manuscripts (proof repairs across a Lipschitz-heights/Ashkin–Teller cluster, a Kähler
    minimal-model/abundance cluster, a taming/hypersymplectic-deformation pair, one incompressible-
    transport paper, and a citation fix on the BSD-case manuscript) and added 6 more Lean
    formalizations (now 300/719 ≈ 42% formalized; total manuscript count 722→719 post-withdrawal).
  - 2026-11-23 (found this session via the daily math.CA title-triage sweep) — Xiangyu Wang,
    "OpenAI's proof of the local smoothing conjecture: A harmonic analytic perspective" —
    https://arxiv.org/abs/2611.30274 — a SECOND independent expert exposition of result-family #079
    (the local-smoothing-conjecture claim), written "for harmonic analysts who may be new to
    quaternionic Monge-Ampère equations," distinct from Temur's engagement already evidenced below —
    two independent authors now digesting the same result-family. Abstract + author verified via
    direct arXiv API fetch this session.
  - 2026-10-21 (v1; found this session via a fresh math.AG arXiv sweep) — Jenia Tevelev (UMass
    Amherst), "On OpenAI's proof of the Nagata conjecture" — https://arxiv.org/abs/2610.30050 — an
    expert's own expanded exposition (from a seminar talk) of this disclosure's claimed proof of the
    1959 NAGATA CONJECTURE (interpolation of fat points on P², a famous open problem since 1959,
    related to Seshadri constants) — confirmed via a direct search of `openai/math`'s own catalogue
    (sites.pitt.edu mirror) that this is part of the Oct-6 result-family set, not a separate claim.
    Tevelev calls the proof "remarkably simple" and raises no correctness caveat anywhere in the
    note — a notably clean positive vetting signal for this specific result-family, though still
    only one expert's reading, not a referee report. Abstract + full text opened via `WebFetch` this
    session (v1 only, submitted 2026-10-21).
  - 2026-10-21 (v1; found 2026-10-23 via that session's math category-rotation batch) — Zhentao Li,
    "A note on the proof of Barnette's conjecture" — https://arxiv.org/abs/2610.30490 — a "digested
    exposition of OpenAI's generated proof of Barnette's conjecture" (1969: every cubic 3-connected
    bipartite planar graph is Hamiltonian) — a long-standing named graph-theory conjecture, same
    individually-engaged-result-family pattern as Tevelev's Nagata exposition above; confirms this
    result-family is part of the Oct-6 disclosure (cites `\cite{openai-barnette}`). Abstract +
    author verified via arXiv API this session.
  - 2026-10-21 (community pulse, Gil Kalai's blog, opened directly this session) —
    https://gilkalai.wordpress.com/2026/10/21/progress-on-borsuks-problem-and-answer-to-tyi-60/ —
    reports that one of the Oct-6 disclosure's ~700 manuscripts claims $f(9) > 10$ for BORSUK'S
    PROBLEM (the minimum number of smaller-diameter pieces needed to cover any diameter-1 set in
    $\mathbb{R}^9$), exceeding the standard $d+1$ bound, via a topological argument related to the
    Borsuk–Ulam theorem; the main theorem is reported as Lean-formalized. Kalai notes the
    construction's correctness "still needs careful checking," and a commenter (Gábor Damásdi)
    argues the specific finite example used does not settle the separate, still-open FINITE
    question $g(d)$ vs $f(d)$ (every finite subset is 8-colorable) — a genuine, specific correctness
    caveat on record, not mere hedging. No direct arXiv/GitHub primary link opened this session
    (Kalai's post does not give one); treated as a secondary pointer to a named result-family within
    the already-evidenced disclosure, not an independent primary.
  - 2026-11-01 (v1), revised 2026-11-18 (v2) — https://arxiv.org/abs/2611.01745 — Nikita
    Markarian, "A remark on the AI proof of the Deligne–Drinfeld conjecture": an independent
    geometric interpretation of the projection/reconstruction underlying result-family #008 (the
    Deligne–Drinfeld conjecture proof, confirmed against `openai/math`'s own `CONTENTS.md` this
    session) — makes the OpenAI proof's implicit reconstruction explicit via an independent
    method. A positive, substantive vetting-engagement signal on one specific result-family, same
    pattern as the Tevelev/Nagata and Zhentao-Li/Barnette expositions above. Abstract + author
    verified via direct arXiv page fetch this session.
  - 2026-09-28 (v1, revised 2026-09-29 v2, 2026-11-18 v3; found via a MathHelm forum sweep this
    session, a new source — see SOURCES.md staging) — https://arxiv.org/abs/2609.35406 — Zhen
    Lei, Xiao Ren, "Finite-Time Blowup for
    Navier-Stokes with Smooth Forcing, Part I: Construction of Self-Similar Solutions with
    Admissible Stress and Flat Remainder": an independent "readable and accessible version of the
    profile-construction part of OpenAI's manuscript," explicitly stating "We regard OpenAI's work
    as a major advance on the Navier-Stokes Millennium Prize Problem." The first NAMED-EXPERT
    engagement constructively reconstructing (not merely critiquing) part of OpenAI's claimed
    Navier-Stokes finite-time-blowup proof (queued separately below, still unrefereed) — Zhen Lei
    is an established Navier-Stokes researcher (Fudan University). A companion "Part II" is
    referenced but its arXiv id was not located this session (chase next session). Abstract +
    authors verified via direct arXiv page fetch this session.
  - 2026-11-19 — https://arxiv.org/abs/2611.26524 — Shiyu Zhang, "Remark on Kobayashi's conjecture:
    a volume Schwarz lemma": an explicit "expository reconstruction of OpenAI's proof of
    Kobayashi's ampleness conjecture for compact Kähler manifolds, together with new results" —
    confirmed against `openai/math`'s own `CONTENTS.md` this session as result-family #051,
    "Kobayashi's canonical-ampleness conjecture" (every compact connected Kähler manifold of
    positive dimension with no nonconstant entire curve has ample canonical bundle). Same
    independent-reconstruction-plus-extension pattern as the Tevelev/Nagata, Zhentao-Li/Barnette,
    and Markarian/Deligne-Drinfeld items above. Abstract + author verified via direct arXiv page
    fetch this session.
  - 2026-11-04 (found this session via a MathHelm thread pointer) — https://arxiv.org/abs/2611.07085
    — Faruk Temur, "The square function estimates for cones in arbitrary dimensions and elliptic
    quadrics": derives sharp square-function estimates for the light cone (and, via affine
    sections, spheres/ellipsoids/paraboloids/hyperboloids) directly "from local-smoothing and
    auxiliary-energy statements in the October 25, 2026 OpenAI manuscript" — the FIRST located
    independent-expert engagement with result-family #079 ("Local smoothing for the Euclidean wave
    equation," the Sogge/Bochner-Riesz/Kakeya/Nikodym cascade claim), which this trend has been
    watching for since 2026-10-27 as its single largest-magnitude unvetted claim bundle after the
    BSD case. Abstract + author verified via direct arXiv page fetch this session.
- notes: 2026-11-20 (daily): two further independent-expert engagement items added (Zhang/
  Kobayashi-ampleness; Temur/local-smoothing-cascade, the latter the first engagement found with
  result-family #079 specifically — see the companion `observation_queue` entry on Mark Lewko's
  related, still-unpublished Kakeya-all-dimensions claim, which explicitly builds on the SAME
  Oct-25 OpenAI manuscript). Evidence cap reached again (10/10); the two most purely-general
  governance/reception posts (Tao's "Math 2.0," Huiberts' "This is normal bad work") were dropped
  to make room for these two specific-result engagements — no information lost (both remain
  summarized in this trend's own `what`/prior `notes`), only de-duplicated toward the
  per-result-family engagement signal this trend is tracking. last_evidence 2026-11-01 →
  2026-11-19.
- notes: 2026-12-21 (daily): THE event this trend has explicitly watched for since 2026-10-07 —
  "ANY expert engagement on the BSD-case claim... bigger even than the already-tracked OpenAI
  Navier-Stokes claim" — arrived in an escalated form: not expert engagement on the existing
  Selmer-corank-≤1 BSD case, but a NEW family (#386, 2026-12-19) claiming the FULL rank-equality
  half of BSD over ℚ, general Tate–Shafarevich finiteness, RH for elliptic curves/symmetric
  powers, and the Tate conjecture for divisors in positive characteristic. Split out to its own
  seed trend per the established precedent (abc/Vojta/Yang-Mills/quasi-RH/matrix-mult-exponent) —
  see that trend for full detail. Dropped the 2026-10-06 generic publication-page evidence line to
  make room (least information-dense entry; the disclosure's existence/scale/date remain
  summarized in this trend's own `what`, no information lost). last_evidence advances 2026-11-23
  to 2026-12-19. The original, still-unescalated "BSD case" (#002, Selmer-corank-le-1) continues
  to sit unresolved within this trend's `what` description — now subsumed by #386's general
  result if #386 holds, but tracked separately until any vetting signal lands on either.
- notes: 2026-11-24 (daily): a THIRD independent-expert engagement with result-family #079 added
  (Wang's local-smoothing exposition, found via today's math.CA title-triage) — now two separate
  authors (Temur, Wang) have each written their own digested account of this one claim, the
  strongest per-result-family engagement signal this trend has for any single family. Evidence
  cap reached again (10/10); dropped Hales' guest-post primer on Lean reliability (2026-10-09) —
  the most purely-general, least result-specific entry remaining, same de-duplication rationale as
  2026-11-20 — no information lost (summarized in this trend's own `what`). last_evidence
  2026-11-19 → 2026-11-23.
- notes: 2026-11-19 (daily): two independent-expert engagement items added above (Deligne-Drinfeld
  geometric reinterpretation; Navier-Stokes Part I reconstruction) — both found via MathHelm, a
  newly-discovered research-mathematician forum (staged in SOURCES.md this session). Evidence cap
  reached again (10/10); the live repo-listing and the generic AGMAI "declines to judge" entry were
  dropped to make room (both redundant with this trend's own `what` summary and with AGMAI's
  separate standing presence in SOURCES.md) — no information lost, only de-duplicated.
- notes: 2026-10-07 (daily, seed creation): caught via the Hacker News front page (683-point story)
  and corroborated independently via Gil Kalai's blog ("amazing") and r/OpenAI community-pulse
  threads naming several of the same results (Unique Games Conjecture, circulant Hadamard
  conjecture, no-4-MUBs-in-dimension-6) — all intake, not evidence; the GitHub repo and OpenAI's own
  page are the evidence. NOT independently verifying any individual one of the 372 claims this
  session (triage-for-cost; opening 722 manuscript PDFs is out of scope for a single daily run) —
  this entry tracks the DISCLOSURE EVENT, not the correctness of any specific result. FLAG FOR NEXT
  WEEKLY: (a) reconcile the queue-vs-seed inconsistency with the "Ten Advances" precedent (this
  session judged scale-as-landmark sufficient for seed; the weekly should decide if that reasoning
  holds or if this should demote to queue pending at least one independently-engaged result, as Ten
  Advances had); (b) consider whether axis-5 needs a standing "AI mass-disclosure" tracking
  structure distinct from a single evidence-capped trend block, since individual results within
  this release (e.g. the BSD case, if it draws expert engagement) may need their OWN trend/queue
  entries later, the way Ten-Advances result (3) and (9) each spawned independent follow-up items.
  Watch for: ANY expert engagement on the BSD-case claim specifically (a Millennium Prize Problem
  claim from this release would be the single biggest story this radar could register, bigger even
  than the already-tracked OpenAI Navier-Stokes claim) — chase this daily until a vetting signal
  appears.
  - [Amendment L relocation, 2026-12-19 (W51 weekly): the 2026-10-13 through 2026-10-23 dated
    entries (continuing the 2026-12-05/W49 relocation of the 2026-10-08 through 2026-10-12
    entries) moved VERBATIM, unaltered, to `logs/trend_history.md` § "OpenAI's mass
    mathematical-results disclosure" — now older than the most recent ~8 weekly cycles. See
    that log for the full text of both relocations.]
  - 2026-10-26 (daily): COMMUNITY-GOVERNANCE continuation. (a) AGMAI published a new statement,
    "Disadvantages of Designating Mathematicians for AI Output Releases" (agmai.org, dated
    2026-10-25; also a guest post on Terence Tao's blog,
    https://terrytao.wordpress.com/2026/10/25/disadvantages-of-designating-mathematicians-for-ai-output-releases/,
    opened directly via WebFetch this session) — argues AI labs should stop designating specific
    mathematicians to receive and develop AI-generated math output ahead of the wider community
    ("on balance the disadvantages outweigh the advantages": delayed/unequal access, denied agency,
    biased selection, borrowed reputation, and being unnecessary given recent organic community
    engagement), recommending instead its own September 29 pathway 2A/2B recommendations (improved
    citations, independent repositories, process disclosure, Lean formalization, community-
    understanding funding). Confirmed live on agmai.org's own page (opened directly this session)
    alongside its Oct 6 and Sep 29 statements. (b) A new COMMUNITY INFRASTRUCTURE project launched:
    "oai-math-revised" (https://github.com/mathcommunity/oai-math-revised, browsable at
    https://mathcommunity.github.io/oai-math-revised/), a guest post on Terence Tao's blog by
    Abhinav Nellore, Johannes Schmitt, Soledad Villar, and Rachel Ward (2026-10-24, opened directly
    via WebFetch this session) — a volunteer-run hub inviting students/postdocs/professors to
    review and improve OpenAI's math write-ups ("can be difficult to understand and can have
    incomplete citations"), distinct from AGMAI (advisory/coordination, not line-editing). Tao's
    own comment gives a concrete example already in progress: his pull request on the
    Landau-Siegel-zeros write-up now cites the independent follow-ups already tracked on this
    ledger's quasi-Riemann-Hypothesis trend (Banks, Kerr, Green) plus his own blog post.
    Comment-section reception is mixed/critical (unpaid-labor-for-a-for-profit-company concerns; a
    pointer to mathhelm.org as an alternative non-profit venue, not independently verified this
    session). Both mathcommunity.github.io/oai-math-revised and mathhelm.org staged in SOURCES.md
    as discovered-source candidates (1 sighting each). last_evidence advances 2026-10-21 →
    2026-10-25.
  - 2026-10-27 (daily): THREE more manuscript-set additions, per OpenAI's own `history.md`
    changelog (Oct 26 entry, opened directly via `raw.githubusercontent.com` this session) and a
    new OpenAI publication page, "Working with academic communities to build scientific
    understanding" (https://openai.com/index/building-scientific-understanding-with-academic-communities/,
    opened via `tvly extract` this session — direct `curl`/`WebFetch` 403; found via a 706-point
    Hacker News front-page story). (a) Result-family #378, "Disproof of the Exponential Time
    Hypothesis" (`CONTENTS.md`, confirmed via `history.md`'s Oct 26 entry) — SPLIT into its own new
    seed trend below (independent same-day Anthropic claim on the identical hypothesis). (b)
    Result-family #079, "Local smoothing for the Euclidean wave equation" — claims Sogge's local
    smoothing conjecture for the wave equation in EVERY spatial dimension at least two, which the
    paper says implies the Bochner-Riesz conjecture, the Kakeya and Nikodym maximal conjectures
    (every Euclidean Kakeya set has full Hausdorff dimension), sharp Stein square-function bounds,
    and Fourier restriction estimates for the sphere/paraboloid/cone — a CASCADE of some of harmonic
    analysis's most famous open problems, Lean-formalized (lean/docs/079.md); supersedes an earlier,
    narrower manuscript in the same disclosure restricted to 3 dimensions ("Critical local smoothing
    for the three-dimensional wave equation," Sept 24 2026). EXTREME hype-skepticism caution —
    wholly AI-generated, unrefereed, and this is now the single largest-magnitude claim bundle in
    this disclosure after the BSD case; watch for ANY expert engagement (Kakeya/restriction
    specialists) as a top daily-chase priority alongside the BSD case. (c) A Lean formalization was
    added for the rational Hodge conjecture for CM abelian varieties (a Millennium Prize Problem
    case, same class as the already-tracked BSD/Hodge families). last_evidence advances 2026-10-25
    to 2026-10-26. See also the new "OpenAI's claimed proof of Yang-Mills existence..." seed trend
    below (same Oct 26 publication page, a THIRD, physics-side announcement) and AGMAI's same-day
    "Recommendation for Immediate Release of Yang-Mills AI Output" statement (agmai.org, opened
    directly this session) — cross-referenced there rather than duplicated here.
  - 2026-10-28 (daily): mainstream-press corroboration of the #079 (local-smoothing/Kakeya/
    Bochner–Riesz/Nikodym cascade) and Yang–Mills items from a NEW named-source: Scientific
    American's Joseph Howlett, "OpenAI just scooped mathematicians' work on another
    million-dollar problem" and "Dueling proofs from OpenAI and Anthropic astound scientists"
    (both 2026-10-27; the first 404'd on a direct `WebFetch` re-check this session, the second
    opened cleanly — cited in full on the Yang–Mills and ETH-refutation trends respectively) —
    the press frames #079's Hausdorff-dimension consequence plainly as "the Kakeya conjecture in
    every dimension," and separately reports that AGMAI (OpenAI's own organized advisory panel)
    says OpenAI's own approach on the Yang–Mills and ETH releases CONFLICTS with AGMAI's own
    guidance on two of the three Oct 26 results — a sharper governance criticism than AGMAI's own
    on-site statement conveyed directly. Not given its own evidence line (cap reached); logged
    here per capture discipline since it names and press-frames result-family #079 specifically.
    last_evidence advances 2026-10-26 → 2026-10-27.
  - 2026-W44 recalibration (capture-leak catch via the WEEKLY-SWEPT institute sweep, not the daily
    governance-commentary lanes): the Isaac Newton Institute (Cambridge) — a tracked WEEKLY-SWEPT
    source — posted its OWN director's statement, "Statement from INI Director on 722 OpenAI
    results" (https://www.newton.ac.uk/news/ini-news/statement-from-ini-director-on-722-openai-results/,
    dated 2026-10-07, opened via `curl` this session after `WebFetch`/`tvly` both failed — see
    `logs/source_rotation.md`), a FOURTH institutional voice (after AGMAI, the mathcommunity hub,
    and Scientific American's reporting) reaffirming institutional engagement with the disclosure
    without taking a position on specific claims. 24 days old when found — a backfill catch, this
    time from a source that WAS on the swept list all along (unlike the Vaught's-conjecture/CFSG-
    class misses, which came from entirely unswept channels); the gap here is that INI's own news
    page had not been opened since this trend's creation. Not given its own evidence line (cap
    full); logged per capture discipline. No last_evidence change (predates 2026-10-27). Also
    found on the same page: INI's 2026-09-09 commentary on the OpenAI Navier–Stokes claim,
    cross-referenced to the standing Navier-Stokes/Buckmaster-Alpöge authorship-dispute thread
    (below-bar, not re-opened this session).
  - 2026-11-02 (daily): THREE further governance/community-response developments found via Terence
    Tao's blog (already-tracked source), all opened directly this session, none a new math result
    (logged per capture discipline, cap full, no new evidence line): (a) "Mathematics has changed.
    Let's act like it" (guest post by Frank Calegari, a prominent number theorist,
    https://terrytao.wordpress.com/2026/11/01/mathematics-has-changed-lets-act-like-it/,
    2026-11-01) — a named-expert reaction to the Oct-6 disclosure's significance ("a watershed in
    the history of mathematics"). (b) "The mathematical sciences in an AI-enabled world"
    (https://terrytao.wordpress.com/2026/10/31/the-mathematical-sciences-in-an-ai-enabled-world/,
    2026-10-31) — the UK's Academy for the Mathematical Sciences released a report under this
    title; ONLY Tao's summary of it was opened this session, NOT the Academy's own report PDF
    (located via `tvly search` at
    https://www.acadmathsci.org.uk/wp-content/uploads/2026/10/Mathematical_Sciences_AI_AcadMathsSci_Oct2026_preprint_final.docx.pdf
    but NOT independently opened/read this session) — the report's content itself is unverified,
    flagged for next session to open directly; acadmathsci.org.uk staged as a discovered-source
    candidate in SOURCES.md. (c) "Report of the Summit on Math Research in the Age of AI"
    (https://terrytao.wordpress.com/2026/10/30/__trashed/, 2026-10-30) — a guest post by the
    summit's organizers (Dan Freed, Larry Guth, Bryna Kra, Emily Riehl, Mohammed Abouzaid), a
    fourth institutional/governance voice alongside AGMAI, the mathcommunity hub and Scientific
    American's reporting. last_evidence advances 2026-10-27 → 2026-11-01 (Calegari post date).
  - 2026-W48 recalibration (Amendment I version-history spot-check): the previously-unsigned
    Hodge-conjecture sign-error post-mortem (2610.30976, cited above, no evidence slot) was
    silently revised to v2 (2026-11-24) — the comment confirms "added reference to Katzarkov's
    2009 paper... No other changes," and the revision's own metadata now NAMES the authors:
    Yanki Lekili and Nick Sheridan, both established symplectic/mirror-symmetry geometers —
    resolving the standing "author identity not independently confirmed" flag from 2026-10-23.
    Not a substantive change; no last_evidence advance (predates 2026-11-01).
  - 2026-12-01 (daily): THREE further result families promoted out to their own seed trends this
    session, each via independent expert engagement found through a `mathhelm.org` re-heal
    (see `logs/strategy_notes.md`): result family #380 ("Strongly polynomial-time linear
    programming" → Smale's ninth problem, companion to the already-promoted polynomial-Hirsch
    trend), result family #379's sunflower manuscript (→ the Erdős–Rado sunflower conjecture,
    companion to the already-promoted matrix-multiplication-exponent trend), and the Sep-23
    "Positivity of Serre's Intersection Multiplicity" manuscript (→ its own trend below) — all per
    the BATCH PRODUCERS "promoted when it later clears the bar" rule. No last_evidence change
    (these are the SAME Oct-6/ongoing disclosure batch, not new intake to this collection trend
    itself).
  - 2026-12-14 (daily): a MAJOR Dec 12 batch (twelve manuscripts, three new families #382/#383/#384;
    repo grows 736→748 manuscripts, 376→379 families, per `history.md` and cross-confirmed via
    several independent news reports of the same commit) — FOUR more famous conjectures promoted
    straight out to their own seed trends given each independently clears the landmark bar: the abc
    conjecture, Vojta's conjecture/strong Bombieri–Lang (family 383), and the Schanuel/Leopoldt/
    Mumford–Tate cluster (family 382) — see new trends below. The fourth, OpenAI's "extended Riemann
    hypothesis for Dedekind zeta functions" (family 384), is instead folded as EVIDENCE into the
    existing Alpöge RH/GRH trend (same subject matter, a second independent approach, not a separate
    claim) rather than given its own block. No last_evidence change for THIS collection trend (the
    individual promotions carry their own dates).
  - 2027-01-01 (daily): FOUR more result families found via `history.md` (repo's biggest 4-day
    stretch yet: families 388/389/390/391, disclosed 2026-12-28 through 2026-12-31) — THREE
    promoted straight out to their own seed trends, same "split into its own seed trend" pattern as
    382/383/385/386/387: family 388 ("Robust blowup in unforced 3D Navier-Stokes," a second
    independent claim alongside the already-tracked Alpöge-Buckmaster-Coiculescu trend), family 389
    ("The arithmetic tensor curve" — the grand Riemann hypothesis and generalized Ramanujan
    conjecture for GL_n over every number field, plus Langlands reciprocity/functoriality,
    Fontaine-Mazur, Bloch-Kato), and family 390 ("Vacuum gravitational collapse" — failure of weak
    and strong cosmic censorship in vacuum GR, axis-2). Family 391 ("Newtonian explosions... ,"
    disproving Simon's conjecture for N≥6 bodies) stays below the landmark bar (a respected but
    subfield-specific celestial-mechanics conjecture, not yet independently engaged) — queued
    separately. last_evidence advances 2026-12-19 → 2026-12-31 (this collection trend's own date
    tracks the disclosure stream, not the individual promoted trends' dates).

### Resolution of Serre's intersection-multiplicity positivity conjecture, including ramified mixed characteristic (OpenAI; independent simplification by Linquan Ma)
- stage: seed | confidence: low | first_seen: 2026-12-01 | last_evidence: 2026-11-24
- what: axis-1 LANDMARK CLAIM (commutative algebra), CAPTURE-LEAK BACKFILL (~70 days stale): Serre's
  1965 "Local Algebra" lecture notes posed three intersection-multiplicity conjectures for a
  commutative Noetherian regular local ring $(R,\mathfrak m)$ and finite modules $M,N$ with
  $M\otimes_R N$ of finite length: vanishing, nonnegativity, and (when $\dim M+\dim N=\dim R$)
  STRICT POSITIVITY of $\chi^R(M,N)$. Serre himself proved positivity in equicharacteristic/
  unramified settings; Gabber later proved nonnegativity unconditionally; P. Roberts and,
  independently, Gillet–Soulé proved positivity via algebraic K-theory and local Chern characters
  in several cases — but the general RAMIFIED MIXED-CHARACTERISTIC case of positivity remained
  open for decades. This OpenAI preprint claims the FULL, unconditional positivity conjecture —
  every regular local ring, no characteristic/ramification restriction — via a descent result on
  rational K-theory with support plus a construction identifying asymptotic complexes with perfect
  complexes over a derived ring. Independently engaged within ~2 months: Linquan Ma (Purdue; an
  established expert in mixed-characteristic commutative algebra via perfectoid/$A_{\inf}$
  techniques) published "A short proof of Serre positivity," explicitly building on and
  simplifying one of the two main steps of the OpenAI proof (substituting a "reduction to the
  diagonal via $A_{\inf}$" trick for the asymptotic-complexes step) while relying on the OTHER step
  as given — a genuine but PARTIAL independent engagement (confirms the shape/plausibility of the
  result and simplifies part of it, short of an independent from-scratch re-verification of the
  whole proof). 61 years old (≥15) and a named, foundational conjecture in commutative algebra —
  clears the landmark bar on long-standing AND independently-engaged-by-an-expert grounds. MAXIMUM
  hype-skepticism caution: still wholly AI-generated, unrefereed, and only partially independently
  checked.
- evidence:
  - 2026-09-23 — https://github.com/openai/math/blob/main/preprints/Positivity-of-Serres-Intersection-Multiplicity-September-23-2026/paper.pdf
    — OpenAI, "Positivity of Serre's Intersection Multiplicity" (result family #193 per `CONTENTS.md`):
    Theorem 1.1, unconditional strict positivity for every regular local ring. PDF opened directly
    via `raw.githubusercontent.com` and read (`pdftotext`) this session.
  - 2026-11-24 — https://arxiv.org/abs/2611.31796 — Linquan Ma, "A short proof of Serre positivity":
    opens by stating "Recently, OpenAI found a proof of the positivity of Serre's intersection
    multiplicity," then gives a simplified proof of one of its two main steps via an
    $A_{\mathrm{inf}}$-construction "reduction to the diagonal" trick. Abstract + full text verified
    via direct arXiv API fetch this session.
- notes: 2026-12-01 (daily, seed creation + capture-leak backfill): the OpenAI preprint sat
  uncaptured for ~70 days (part of the already-tracked mass-disclosure collection trend's long
  tail, result family #193, never individually surfaced) until Linquan Ma's independent
  simplification appeared in today's math.KT Amendment-J full-abstract pass; promoted out per the
  BATCH PRODUCERS "clears the bar later" rule. Watch for: a full independent re-verification of the
  OTHER (descent/asymptotic-complexes) step Ma's paper does not re-derive; any commutative-algebra
  community commentary beyond Ma (MathOverflow, AMS Notices).

### First operating thorium-229 nuclear clocks (Vienna + Beijing, independent teams)
- stage: seed | confidence: high | first_seen: 2026-10-08 | last_evidence: 2026-11-30
- what: axis-3 DOMAIN-CADENCE LANDMARK (first-of-kind measurement/detection): the first SUSTAINED,
  operating nuclear clocks based on the thorium-229 nuclear isomer transition (long sought for
  ~20 years as a nuclear alternative to electronic atomic clocks, with potential sensitivity to
  fundamental-constant variation). Secondary press (Reuters, South China Morning Post,
  sciencemediacentre.es — opened via `tvly search` this session, NOT independently verified
  per-claim by this radar) reports TWO independent teams — a Tsinghua University (Beijing)-led
  group and a TU Wien (Vienna)-led group — each demonstrating sustained nuclear-clock operation,
  in simultaneous Nature publications; the press frames Beijing's clock as showing better
  stability. This session located and directly verified ONE underlying preprint, a USTC
  (Jian-Wei Pan group, Hefei) collaboration with TU Wien co-authors (Schumm, Beeks), demonstrating
  30-hour continuous feedback-locked operation. The distinct Tsinghua-only and/or TU-Wien-only
  Nature paper(s) referenced by the press were NOT located on arXiv this session — flagged for
  follow-up. Landmark by scale (first-of-kind sustained operation, two-team independent
  confirmation per secondary press) even before full verification of the second paper.
- evidence:
  - 2026-10-07 (v1) — https://arxiv.org/abs/2610.10056 — Wang, Yin, Wang, et al. (USTC/Hefei, with
    TU Wien co-authors Beeks and Schumm), "A solid-state nuclear clock based on VUV absorption
    spectroscopy of $^{229}$Th": demonstrates sustained operation of a solid-state Th-229:CaF2
    nuclear clock, feedback updated every ~10s over a 30-hour record, fractional frequency
    instability ~1.24x10^-13 at 10^4s. Abstract + full author list verified via arXiv API this
    session.
  - 2026-11-30 — http://link.aps.org/doi/10.1103/kpbs-7d6l — "Solid-State Nuclear Clock Based on
    VUV Absorption Spectroscopy of 229Th," Phys. Rev. Lett. (Pengfei Wang, Xu-Fei Yin, Hanlin Wang,
    ... Yu-Ao Chen): the REFEREE OUTCOME on this trend's founding preprint — same title/author
    pattern as arXiv:2610.10056 above, now peer-reviewed and published. Title/authors/DOI/date
    verified via the APS PRL RSS feed this session (the arXiv abstract page's own journal-reference
    field has not yet updated to reflect the publication).
- notes: 2026-10-08 (daily, seed creation): caught via Hacker-News-adjacent press chase (NYT
  headline on the front page of community pulse) and the physics.atom-ph arXiv sweep
  independently surfacing the same preprint — convergent discovery. NOT yet located: the specific
  Tsinghua-led and/or TU-Wien-solo Nature paper(s) the press describes as the "second independent
  team" — chase next session (search Nature.com directly, or author names from the press pieces).
  Also added to `study_shelf`.
- notes: 2026-12-02 (daily, PROMOTION medium → high): the founding preprint's peer-reviewed PRL
  publication (see evidence) is a genuine referee outcome, clearing the confidence-to-high bar
  independent of the still-unlocated second-team paper. last_evidence advances 2026-10-07 →
  2026-11-30. Chase continues: the Tsinghua-led/TU-Wien-solo Nature paper(s) referenced by the
  original press coverage.

### Finiteness of planar central configurations for five bodies (Smale's sixth problem)
- stage: seed | confidence: medium | first_seen: 2026-10-12 | last_evidence: 2026-11-12
- what: axis-1 DOMAIN-CADENCE LANDMARK (resolution of a named open problem): settles, for the
  5-body case, Smale's sixth problem (from Stephen Smale's 1998 list of mathematical problems for
  the 21st century) — whether the planar n-body problem has only finitely many central
  configurations (relative-equilibrium shapes) up to similarity, for every choice of positive
  masses. Albouy–Kaloshin (2012) proved this for n=5 outside a codimension-two algebraic exceptional
  set of mass values; this paper extends their valuation/algebraic-curve method to cover ALL
  positive masses, closing the gap for n=5. A single-author result on a problem from a canonical
  list (Smale's problems sit alongside Hilbert's/Clay's as named benchmarks this radar tracks).
  Unrefereed preprint — standard caution.
- evidence:
  - 2026-10-09 (v1) — https://arxiv.org/abs/2610.13100 — Tejasvi Singh Tomar, "Finiteness of planar
    central configurations of five bodies for all positive masses": proves finiteness of central
    configurations for every choice of 5 positive masses in the plane, completing the n=5 case of
    Smale's sixth problem (Albouy–Kaloshin 2012 had covered all but a codimension-two exceptional
    mass set). Abstract + author verified via arXiv API this session (W44 version-history
    spot-check: silently revised to v2, updated 2026-10-15 — no new claim, same author/result).
  - 2026-10-16 (v1) — https://arxiv.org/abs/2610.23329 — Zhe Chen, Zhicheng Tong, "Finiteness of
    planar central configurations of six bodies for all positive masses: Part I, exceptional-mass
    first limits": a DIFFERENT author pair begins extending the n=5 method to n=6 — this first
    installment confines the generic-mass finiteness problem's exceptional-mass loci (40 of 117
    Chang–Chen diagram "first-limit" obligations) rather than closing n=6 outright. Exactly the
    generalization this trend's creation note flagged as a watch item. Abstract + authors verified
    via arXiv API this session.
  - 2026-10-25 (v1) — https://hexagonmath.org/2610.00550 — Tejasvi Singh Tomar, "Smale's sixth
    problem for five bodies in the plane, with a proof formalized in Lean": the SAME author/result
    as the already-evidenced arXiv:2610.13100 above, now with a Lean 4 proof plus exact
    computer-algebra certificates publicly posted (hexagonmath mirrors/companions the arXiv
    posting) — a genuine vetting-positive signal (formal verification) for an otherwise unrefereed
    single-author preprint. Opened directly via `WebFetch` this session.
  - 2026-11-12 — https://hexagonmath.org/2611.00377v1 — "Smale's sixth problem for six bodies in
    the plane: finiteness of central configurations for generic masses, with a proof formalized
    in Lean": a THIRD author effort on the n=6 program (after Chen–Tong's Part I above) — proves
    finiteness for six bodies for all positive masses OUTSIDE a proper algebraic exceptional
    subset (which the paper only partially characterizes); full n=6 finiteness for EVERY mass
    choice remains explicitly open. A genuine advance, not a closure — same partial-progress
    character as the Albouy–Kaloshin n=5 precedent this trend's own `what` cites. Lean-formalized
    (kernel-checked computations). Opened and read via the hexagonmath `/rss/all` feed this
    session.
- notes: 2026-10-12 (daily, seed creation): caught in the full math.DS category sweep
  (2026-10-09 submission batch). Watch for expert/community engagement (celestial-mechanics
  specialists, Smale-problems trackers) and whether the method generalizes to n=6+.
  - 2026-10-19 (daily): the n=6 generalization watch condition fires — Chen–Tong's Part I (above),
    a SEPARATE author pair from Tomar's n=5 proof, opens an n=6 program but only for exceptional-mass
    loci (Part I of a presumably multi-part effort); last_evidence advances 2026-10-09 → 2026-10-16.
    Not a stage promotion (still a single-problem program, not yet a multi-group DIRECTION trend);
    watch for Part II/n=6 closure and for referee/community engagement on either paper.
  - 2026-10-27 (daily): Tomar's own Lean formalization surfaces (above), found via hexagonmath's
    `/rss/math` feed (a mirror/companion posting of the same n=5 result, not a new independent
    group). last_evidence advances 2026-10-16 → 2026-10-25. Confidence held at `medium` pending
    community/referee engagement — a self-formalization is a positive signal but not independent
    corroboration.
  - 2026-11-13 (daily): a third n=6 effort (above, hexagonmath 2611.00377), Lean-formalized but
    still only a partial-mass-set result — n=6 finiteness for every positive mass remains open.
    last_evidence advances 2026-10-25 → 2026-11-12. Confidence held `medium`. Caught via today's
    hexagonmath `/rss/all` sweep.

### GW231123 — the most massive binary black-hole merger yet detected (LIGO–Virgo–KAGRA)
- stage: seed | confidence: medium | first_seen: 2026-10-12 | last_evidence: 2026-11-27
- what: axis-3 DOMAIN-CADENCE LANDMARK (first-of-kind detection), BACKFILLED — a coverage gap, not a
  new discovery: on 2023-11-23 LIGO detected GW231123, a binary black-hole merger with component
  masses ~137 and ~101 solar masses (both inside/above the pair-instability mass gap) and
  exceptionally high component spins (~0.9 and ~0.8) — the most massive, highest-spin BBH merger
  LVK has reported, announced/published 2025-07-10. This event was never captured on this ledger;
  the gap surfaced only via today's below-bar follow-up analysis (already queued 2026-10-08) citing
  it. Backfilled per the same policy used for the Abel Prize gap (W41 weekly): the landmark result
  itself qualifies for `seed` regardless of when this radar catches up to it.
- evidence:
  - 2025-07-10 (v1) — https://arxiv.org/abs/2507.08219 — LIGO Scientific Collaboration, Virgo
    Collaboration, KAGRA Collaboration, "GW231123: a Binary Black Hole Merger with Total Mass
    190-265 $M_\odot$": the original detection/parameter-estimation paper. Abstract verified via
    arXiv API this session.
  - 2026-10-08 (v1) — https://arxiv.org/abs/2610.12205 — Wang et al., "Evidence for orbital
    eccentricity supports a hierarchical origin for GW231123": argues the event's properties are
    better explained by an eccentric, dynamically-assembled (hierarchical-merger) origin than a
    quasi-circular one — the follow-up analysis that surfaced this ledger's gap. Abstract + authors
    verified via arXiv API (2026-10-08 session).
  - 2026-11-23 (v1) — https://arxiv.org/abs/2611.31389 — Liu, Wright, Heynen, Seo, Wong, Hegde,
    Uronen, Narola, Van Den Broeck, Hendry, Li, Hannuksela, Janquart, "On the evidence of lensing
    in GW231123": an independent group examines whether the event's waveform-model degeneracies
    are better explained by gravitational lensing rather than high spin/eccentricity. Abstract +
    authors verified via arXiv API this session; found via the daily's DORMANCY PROBE independent
    news search.
  - 2026-11-27 (v1) — https://arxiv.org/abs/2611.37154 — Cuceu, Bizouard, Christensen, "GW231123:
    lensed, or just flexible?": a second, competing analysis comparing four precessing waveform
    models with/without overlapping lensed images; finds lensing "collapses the evidence" relative
    to the non-lensed interpretation (i.e. pushes AGAINST the lensing reading in 2611.31389) —
    a genuine active scientific disagreement over this event's correct interpretation. Abstract +
    authors verified via arXiv API this session; same DORMANCY PROBE search.
- notes: 2026-10-12 (daily, seed creation from backfilled gap + today's queue item): the
  2026-10-08 queue entry flagging "GW231123 itself... not yet on this ledger" is RESOLVED by
  promoting both the original detection and the follow-up into this new trend (removed from the
  queue, not duplicated). Several 2025 interpretation papers exist (primordial-black-hole,
  hierarchical-merger, even "cosmic string" explanations) — not individually chased this session;
  watch for a definitive formation-channel consensus.
  - 2026-W43 recalibration (Amendment I version-history spot-check): 2507.08219 found silently
    revised to v2, updated 2025-11-10 (predates this trend's own creation by ~11 months — the
    published/final LVK paper, same title/result). Low materiality, no change to `last_evidence`.
  - 2026-12-10 (daily, DORMANCY PROBE catch): this trend's silent window (last_evidence 2026-10-08
    → today) was probed via an independent news/arXiv search over the window — found a CAPTURE
    FAILURE, not silence: two dueling follow-up analyses (evidence above, 2611.31389 and 2611.37154)
    debating whether GW231123's waveform-model degeneracies reflect gravitational lensing. Kept
    stage `seed`/confidence `medium` (an active interpretive disagreement, not a resolved
    formation-channel consensus — the "watch for" item above remains open). last_evidence advances
    2026-10-08 → 2026-11-27.

### OpenAI's claimed proof of the quasi-Riemann Hypothesis (zero-free region ℜs>7/8)
- stage: seed | confidence: medium | first_seen: 2026-10-13 | last_evidence: 2026-11-12
- what: axis-1 DOMAIN-CADENCE LANDMARK, PROMOTED out of prose: one specific result-family (#003)
  inside the already-tracked OpenAI mass-disclosure release (2026-10-06, 722 manuscripts) had sat
  named only in that trend's `what` text since 2026-10-07 — a capture-leak by this ledger's own
  discipline (a primary named only in another trend's prose, never given its own evidence/queue
  line). Promoted today because INDEPENDENT HUMAN ENGAGEMENT specifically on this result-family has
  now appeared (the watch condition this ledger has carried since 10-07), distinct from the generic
  disclosure-event community reaction already tracked on the parent trend. The claim: every
  Dirichlet L-function (incl. ζ(s)) and every finite-order Hecke L-function over ℚ(√-3) is zero-free
  in the half-plane ℜs>7/8, with a companion proof pushing to ℜs>11/12 (ruling out Landau–Siegel
  zeros) — the first fixed-width zero-free region in this generality in decades; falls short of the
  critical line ℜs=1/2 but many RH-consequences only need a tighter critical strip, not the full
  hypothesis. HEAVIEST unrefereed-preprint caution — wholly AI-generated (same unreleased OpenAI
  model as the parent disclosure), zero completed independent verification as of this session: a
  MathOverflow thread proposes a Polymath-style collaborative project specifically BECAUSE the
  proof is "quite opaque" and unreviewed; a community-run leaderboard site exists but could not be
  read this session (JS-rendered shell, no content extractable via direct `curl`/`tvly extract`) so
  its claims are UNVERIFIED, not evidence.
- evidence:
  - 2026-09-30 — https://github.com/openai/math/blob/main/preprints/The-Quasi-Riemann-Hypothesis-September-30-2026/paper.pdf
    — the original ℜs>7/8 manuscript (OpenAI internal model), per `CONTENTS.md` item #003. Verified
    live via `raw.githubusercontent.com` this session (direct `github.com` blob view 403s under this
    session's GitHub proxy-scoping; content fetched through the raw-content host instead).
  - 2026-10-05 — https://github.com/openai/math/blob/main/preprints/The-Quasi-Riemann-Hypothesis-October-5-2026/paper2.pdf
    — companion manuscript, alternate proof of the stronger ℜs>11/12 half-plane, explicitly ruling
    out Landau–Siegel zeros. Verified live via `raw.githubusercontent.com` this session.
  - 2026-10-01 (found this session via Terence Tao's blog, not the standing arXiv/GitHub sweep) —
    https://github.com/openai/math/blob/main/preprints/Uniform-exclusion-of-Landau-Siegel-zeros-October-1-2026/paper.pdf
    — "Uniform exclusion of Landau-Siegel zeros": a DISTINCT, previously-uncaptured standalone
    OpenAI manuscript (9pp, algebraic number theory + geometry of numbers) on the same Landau-Siegel
    half-plane as the Oct-5 companion above — the specific version Terence Tao sketches his own
    proof of (see notes). Verified live via `raw.githubusercontent.com` this session.
  - 2026-10-15 — https://arxiv.org/abs/2610.21099 — Bryce Kerr, "A simpler proof that there are no
    Landau–Siegel zeros" — explicitly states it simplifies the OpenAI proof above. The first
    INDEPENDENT HUMAN ENGAGEMENT that reproduces/simplifies (not merely discusses) one of this
    result-family's two half-planes — exactly the watch condition this trend has carried since
    10-13. Still not a full independent re-derivation from scratch nor a referee report; confidence
    held at `medium` pending a fuller read of whether Kerr's simplification is self-contained or
    leans on OpenAI's own lemmas.
  - 2026-10-30 (daily, found via hexagonmath.org's `/rss/all` feed, opened directly) — A FIFTH
    independent effort on this sub-theme: Baiying Liu, "An improved zero-free half-plane for Hecke
    L-functions over number fields and Quasi-Riemann Hypothesis" —
    https://hexagonmath.org/2610.00655v1 (v1, 2026-10-29) — proves $\Re s>B^*$ (an explicit algebraic
    constant, $B^*\approx0.87447$) is zero-free for EVERY finite-order Hecke L-function over ANY
    number field, generalizing Cureton–Thorner's Dedekind-zeta-only result above to the full Hecke
    L-function class, at a cost of a slightly weaker constant than either OpenAI's 7/8 or
    Cureton–Thorner's 31/32. Page states the text mixes human-written and AI-generated material
    (OpenAI Codex + Anthropic Claude credited for drafting/reference-checking/auditing) — per this
    ledger's axis-5 AI-watch policy, the mathematical RESULT is tracked, not the AI-assistance
    itself. Unrefereed preprint — claim; not independently assessed for correctness this session.
  - 2026-11-02 (daily, found via hexagonmath.org's `/rss/all` feed, a large ~50-item batch
    appeared since 10-30, opened directly) — A SIXTH item on this sub-theme: "We reconstruct the
    argument recorded in a frozen Lean development establishing nonvanishing of the unit-compatible
    angular Hecke L-functions over ℚ(√-3) in the strict half-plane ℜs>7/8... This strengthens the
    earlier 15/16 result for the same angular family." —
    https://hexagonmath.org/2610.00716 — same field (ℚ(√-3)) and same 7/8 bound as OpenAI's original
    claim, phrased as a RECONSTRUCTION of an existing Lean development rather than a new independent
    derivation — unclear from the page whether this is a genuine Lean-kernel verification of
    OpenAI's own claim (the watched condition) or another AI-generated exposition; no byline/author
    metadata found this session. Flag for next session to clarify. Unrefereed preprint — claim; not
    independently assessed for correctness this session.
  - 2026-11-12 — https://arxiv.org/abs/2611.16665 — Xin Hang Ji, "Proof of the Quasi Riemann
    Hypothesis using $\mathbb Q[i]$": a SEVENTH sub-theme effort — a human author explicitly
    adapts OpenAI's original cubic-Gauss-sum method to quartic Gauss sums over $\mathbb Q(i)$,
    obtaining a zero-free half-plane $\Re s>599/600$ for $\zeta_{\mathbb Q(i)}(s)$ (and hence for
    $\zeta(s)$ itself) — a weaker bound than OpenAI's 7/8 but via an independently-worked route
    over a different number field, the kind of direct human re-derivation this trend's watch
    condition has sought since creation. Caught via today's math.NT title-triage sweep.
    last_evidence advances 2026-10-30 → 2026-11-12. Abstract/author verified via arXiv API this
    session; not independently assessed for correctness (unrefereed preprint — claim).
  - 2026-W47 recalibration (bookkeeping correction): the header `last_evidence` field had drifted
    to 2026-11-02, two advances behind the trend's own notes (which already recorded the 10-21 and
    10-30 advances, and the 11-12 evidence line above) — corrected to 2026-11-12, the latest dated
    activity actually on file. No new group or vetting outcome found this session.
- notes: 2026-10-13 (daily, seed creation/promotion): caught via today's MathOverflow sweep — two
  fresh threads (2026-10-12), Benjamin Durkan proposing a Polymath-type verification project ("the
  proof proffered by OpenAI is quite opaque... it would be beneficial for humans to break down the
  proof into manageable steps") and Pace Nielsen's "Consequences of quasi-RH" treating the ℜs>7/8
  bound as provisionally accepted pending the community tracker, both intake-only (not evidence; no
  individual named/quoted per the social-channel rule). Scientific American's "The most exciting
  claims from OpenAI's heap of new proofs" (2026-10-08, already a tracked DAILY-tier digest source)
  quotes Hector Pasten (a number theorist) on the result's significance — a named, on-record expert
  commentary with no other primary source, citable per the hard-rule allowance, but note-only (not
  an evidence line): "Plenty of applications of the Riemann hypothesis did not need the full Riemann
  hypothesis." This is commentary on significance, NOT a verification of correctness — track the
  vetting outcome, not the mathematics, per the hard rule. Watch for: a completed independent
  verification (human or Lean) of either half-plane, referee commentary, or the proposed Polymath
  project actually launching.
  - 2026-10-16 (daily): Bryce Kerr's "A simpler proof that there are no Landau–Siegel zeros"
    (arXiv:2610.21099, caught via today's math-category arXiv sweep, title-visible) explicitly
    states it simplifies the OpenAI proof above — the first INDEPENDENT HUMAN ENGAGEMENT that
    reproduces/simplifies (not merely discusses) one of this result-family's two half-planes, the
    watch condition carried since seed creation. Still short of a full independent re-derivation or
    a referee report (confidence held at `medium`); not yet clear whether Kerr's simplification is
    self-contained or leans on OpenAI's own lemmas. Watch for: whether this is itself treated by the
    community as confirming correctness of the ℜs>7/8 bound, and a similar simplification of the
    stronger ℜs>11/12 proof.
  - 2026-10-11 (v1; found this session, pointer via Terence Tao's blog) —
    https://arxiv.org/abs/2610.15483 — William D. Banks, "On the OpenAI proof that Landau-Siegel
    zeros do not exist": a SECOND independent human digestion (after Kerr's) of this result-family's
    stronger half-plane, giving a detailed, self-contained, explicit-constants account — an
    interpolation-determinant argument yielding $q_0=10^{10}$, $δ_0=3.0\times10^{-3}$, combined with
    a Lu-Zaman-Zhao computation for a bound at every conductor $q\ge3$. Abstract/author verified via
    arXiv API this session. Older than the existing Oct-15 evidence date — a backfill catch, no
    `last_evidence` change.
  - 2026-10-20 (daily) — STRONGEST COLLECTIVE VETTING SIGNAL YET, still short of a formal outcome:
    found via Terence Tao's blog, "A sketch of the proof of non-existence of Siegel zeroes"
    (https://terrytao.wordpress.com/2026/10/19/a-sketch-of-the-proof-of-non-existence-of-siegel-zeroes/,
    2026-10-19, opened this session — commentary, not itself a primary): Tao gives his OWN worked
    sketch of the key bound for a DISTINCT standalone OpenAI preprint on the same Landau-Siegel-zero
    claim (https://github.com/openai/math/blob/main/preprints/Uniform-exclusion-of-Landau-Siegel-zeros-October-1-2026/paper.pdf,
    "Uniform exclusion of Landau-Siegel zeros," 2026-10-01, 9pp, via algebraic number theory +
    geometry of numbers — now folded into evidence above as a further primary on this half-plane,
    predating the Oct-15/Oct-11 digestions), attributing the "particularly elegant" formulation he
    follows to Ben Green (hexagonmath.org/2610.00311v2, not an arXiv link, not independently opened
    this session). Separately, Quanta's "AI Proved the Quasi-Riemann Hypothesis. What Happens Now?"
    (https://www.quantamagazine.org/ai-proved-the-quasi-riemann-hypothesis-what-happens-now-20261019/,
    2026-10-19, opened this session) surveys the vetting status of BOTH half-planes: the community
    has set the ℜs>7/8 (Lean-verified, 199pp) paper aside to focus on the unformalized ℜs>11/12
    (49pp) one; several 7-13-page human expositions are circulating privately; named specialists
    (Jared Duker Lichtman, Alexander Dunn, Michael Rubinstein, Will Sawin, Thomas Bloom) "largely
    agree" the result is correct, but Peter Sarnak states he will not treat it as established until
    humans check every detail line-by-line, and Maksym Radziwiłł criticizes the EXPOSITION (not the
    correctness) of both OpenAI papers as "well below the field's standards of clarity." Net: this is
    now the broadest named-expert engagement on file for any single item this ledger tracks, but
    still short of a completed line-by-line verification or formal referee outcome — confidence held
    at `medium` per the hard rule (a claimed proof is not a resolved result until the community
    confirms). Watch for: a completed independent write-up posted openly (not privately circulating),
    or Sarnak/another named skeptic's verdict after a full check.
  - 2026-10-21 (daily) — THE WATCHED-FOR POLYMATH-STYLE PROJECT LAUNCHED: Terence Tao, "An
    experimental AI-math challenge: using tenth discriminant bounds to explore arguments ruling out
    Siegel zeroes" (2026-10-20,
    https://terrytao.wordpress.com/2026/10/20/an-experimental-ai-math-challenge-using-tenth-discriminant-bounds-to-explore-arguments-ruling-out-siegel-zeroes/,
    opened directly this session) — a collaborative, disclosed-AI-use, Polymath-style challenge to
    derive an effective bound on a hypothetical "tenth discriminant" using the newer Landau-Siegel-
    zero-exclusion machinery (incl. this trend's own claims) rather than classical Heilbronn-Linfoot/
    Goldfeld-Oesterlé methods — fulfilling the specific watch condition carried on this trend since
    its 2026-10-13 creation (the MathOverflow-proposed Polymath project "actually launching").
    Fast-moving, self-correcting thread (not itself evidence of the quasi-RH/Siegel-zero claims'
    correctness): a historical-attribution fix (Kulikov), a revised numeric bound after an error was
    found (Silberman, ~10^15 → ~10^45), a self-reported "twinheterodox" sequence reaching q<2000
    (self-reported, says it passed independent cross-checks, not verified by this radar), and several
    explicitly CONDITIONAL entries (LemmaLab's d≤653, Henric Larsson's |D|<50,000) that depend on the
    very zero-free-region claims this trend tracks rather than independently confirming them. Net:
    a genuine, ongoing community-vetting mechanism now exists and is actively exercising this
    trend's underlying claims, but no entry in the thread so far constitutes an independent
    confirmation or refutation of the ℜs>7/8 or ℜs>11/12 results themselves — confidence held at
    `medium`. last_evidence advances 2026-10-15 → 2026-10-20. Watch for: whether any challenge entry
    turns into a genuine independent audit of the OpenAI zero-free-region arguments, and the
    class-number-one/tenth-discriminant bound outcome itself (axis-1 significance in its own right
    if a sub-threshold effective bound is found, independent of the Siegel-zero claim's fate).
  - 2026-10-22 (daily, found via John Baez's blog, opened directly this session) — A THIRD
    independent AI system now engages this exact claim: Dean Cureton, Jesse Thorner (research
    direction) with proofs/Lean formalization by "AxiomProver" (AxiomMath), "A quasi-Riemann
    hypothesis for Dedekind zeta functions" — https://hexagonmath.org/2610.00200 (v2, 2026-10-14) —
    proves $\zeta_K(s)\ne0$ for $\Re s>31/32$ for EVERY number field $K$ (a stronger half-plane than
    OpenAI's $7/8$/$11/12$), citing OpenAI's quasi-RH papers in its bibliography; opened directly via
    `WebFetch` this session. Backfill — predates last_evidence, no date change. Building on it,
    Christopher Frei, Efthymios Sofos, Martin Widmer, "Some applications of the quasi-Riemann
    hypothesis to class groups and small generators of number fields" —
    https://arxiv.org/abs/2610.18491 (v1 2026-10-13, human authors) — makes UNCONDITIONAL the
    Ellenberg–Venkatesh $\ell$-torsion bounds on class groups, explicitly conditional on "recent
    breakthroughs of OpenAI and Cureton–Thorner" — the first human paper found deriving a concrete
    unconditional NUMBER-THEORY CONSEQUENCE from this trend's claims (distinct from exposition/
    simplification of the proof itself). Abstract/authors verified via arXiv API this session
    (W44 version-history spot-check: silently revised to v2, updated 2026-10-14 — predates
    last_evidence, no new claim, same authors).
    Backfill (2026-10-13), no last_evidence change. hexagonmath.org now has 2 independent-session
    sightings (the First-Proof Third-Batch report 2026-10-19, this Cureton–Thorner paper today) —
    staged for weekly promotion-bar review in SOURCES.md. Confidence held `medium` (neither item is
    an independent verification of OpenAI's own proof; both build on/extend an unrefereed claim).
  - 2026-10-23 (daily, found via today's math category-rotation batch) — A FOURTH independent
    attempt at a no-Landau-Siegel-zeros result: Victor Zhenyu Guo, "An explicit elementary proof of
    no Landau-Siegel zeros" — https://arxiv.org/abs/2610.30476 (v1, 2026-10-21) — claims a fully
    elementary (no separate small-conductor zero computations), explicit-constant ($c=1/100$) proof
    that every real zero $\beta\in(0,1)$ of $L(s,\chi)$ for a primitive quadratic character of
    conductor $q\ge3$ satisfies $(1-\beta)\log q>c$ — distinct in method from Kerr's, Banks's, and
    Cureton-Thorner's already-tracked approaches above (all build on or digest the OpenAI/Tao
    machinery; this one claims to be self-contained and elementary). Human author, not AI-attributed
    in the abstract — if the elementary claim holds, this would be independent of the OpenAI result
    entirely rather than a verification of it. Abstract + author verified via arXiv API this
    session; not independently assessed for correctness (unrefereed, flag "unrefereed preprint —
    claim"). Separately — found via today's math.SG full-abstract pass, opened directly via WebFetch
    — Terence Tao's blog hosts a guest post by Caroline Turnage-Butterbaugh (co-author of the BGST-B
    paper underlying the Claude/Anthropic zeta-zeros-simplicity result, a SEPARATE standing queue
    item on this ledger), "Simple and critical zeros of the Riemann zeta-function"
    (https://terrytao.wordpress.com/2026/10/22/simple-and-critical-zeros-of-the-riemann-zeta-function/,
    2026-10-22): an expository survey, not a new primary for THIS trend, but cites "An OpenAI
    quasi-RH preprint" as separate related evidence without independently assessing it — logged
    here for cross-reference, not added as its own evidence line (survey/commentary, no new primary
    for the quasi-RH claim specifically); the substantive zeta-zeros-simplicity content is routed to
    that other standing queue item instead (see below). last_evidence advances 2026-10-20 →
    2026-10-21.
  - 2026-11-02 (daily): a SIXTH sub-theme effort added above (hexagonmath 2610.00716, a possible
    Lean reconstruction of OpenAI's own ℚ(√-3)/7/8 claim — see evidence; not independently
    assessed). VETTING-STATUS SIGNAL found via Terence Tao's blog (already-tracked source),
    "Collaborative retreat: New developments in the theory of zeta functions"
    (https://terrytao.wordpress.com/2026/10/30/collaborative-retreat-new-developments-in-the-theory-of-zeta-functions/,
    2026-10-30, opened directly this session): Edgar Assing, Valentin Blomer and Farrell Brumley
    are organizing a Jan 11-15 2027 retreat at the Hausdorff Center (Bonn) whose own announcement
    text refers to "the recently established proof of the quasi Riemann Hypothesis over the
    rational numbers as well as over general number fields" as a premise for a workshop on its
    consequences (Artin's primitive root conjecture, torsion in class groups, equidistribution of
    periodic torus orbits) — the strongest community-acceptance language this trend has seen yet
    ("established," not "claimed"), from a legitimate analytic-number-theory research retreat,
    though this is a workshop-announcement blurb, not itself a referee report or independent
    re-derivation; confidence held at `medium` pending the retreat actually occurring/producing
    assessable output. last_evidence advances 2026-10-21 → 2026-10-30 (retreat announcement date).

### A candidate nonperturbative lattice definition of the Standard Model (Craig, chiral fermions)
- stage: emerging | confidence: medium | first_seen: 2026-10-13 | last_evidence: 2026-12-21
- what: axis-2 DOMAIN-CADENCE LANDMARK, a TITLE-BLIND capture-gap catch (Amendment J failure class —
  no conjecture/theorem/proof keyword in the title). Nathaniel Craig (particle theorist, UC Santa
  Barbara/KITP, on a one-year visiting position at OpenAI since this summer) nonperturbatively
  constructs a gauge-invariant measure for overlap fermions on 4D Euclidean lattices for a class of
  nonabelian chiral gauge theories that includes the Standard Model: comparing chiral projectors at
  successive lattice spacings yields an exponentially local current, establishing the global
  properties needed for Lüscher's reconstruction of a smooth, gauge-invariant fermion measure. This
  targets the long-standing chiral-fermion/fermion-doubling obstruction to defining chiral gauge
  theories (the Standard Model's own gauge structure) nonperturbatively on the lattice — a
  candidate resolution, not yet a consensus one. Single-author, AI-assisted (author states OpenAI
  involvement) — standard unrefereed-preprint caution; this is a hard technical claim in a mature,
  heavily-scrutinized subfield (lattice gauge theory), so expect slow, careful community vetting
  rather than a quick confirm/refute.
- evidence:
  - 2026-10-06 — https://arxiv.org/abs/2610.09093 — Nathaniel Craig, "A gauge-invariant measure for
    lattice chiral fermions": abstract + author + date verified via arXiv API this session.
  - 2026-11-03 — https://arxiv.org/abs/2611.05051 — Edward Witten, "A Note On Lattice Definition of
    Gauge Theories With Chiral Fermions": independent engagement by a top theorist with the exact
    construction above — describes a variant of Craig's algorithm (interpolating the lattice gauge
    field over the continuum), notes "the same variant was also proposed recently by Hsu" (citation
    not located this session — chase next), and flags a concrete practical obstruction: the
    approach "can be implemented on a computer in principle, but not in practice by Monte Carlo
    methods because the chiral fermion path integral is not positive." Witten credits Claude Opus
    5.5 for technical help (AI-watch, axis-5 note, not the result itself). TITLE-BLIND capture
    (Amendment J failure class again — no conjecture/theorem/proof keyword), caught via Peter
    Woit's "Not Even Wrong" blog (`tvly extract` on the feed) this session, not the arXiv
    hep-lat/hep-th/hep-ph title-triage sweep. Abstract + authors + categories verified via arXiv
    API this session.
- notes: 2026-10-13 (daily, seed creation, COVERAGE-GAP): a DOUBLE miss — not just title-blind, but
  a CATEGORY gap: the paper's primary category is `hep-lat` (lattice gauge theory), which is NOT in
  this radar's swept physics-category rotation at all (SOURCES.md lists hep-th/hep-ph/gr-qc/quant-ph/
  math-ph/cond-mat.*/astro-ph.*/nucl-th/nucl-ex/nlin — no `hep-lat`), so no title-triage pass could
  have caught it regardless of keyword; caught today only via Peter Woit's "Not Even
  Wrong" blog ("AI and Chiral Fermions", 2026-10-08, already a tracked digest source) explicitly
  calling it out as "of more interest to fundamental physics" than the same-week math slopocalypse.
  Community reaction so far (Reddit r/Physics thread, per `tvly search` snippet, intake-only, not
  independently opened) frames it as "a candidate nonperturbative lattice definition of the Standard
  Model" — echoing the author's own abstract, not yet an independent technical assessment. Watch
  for: a lattice-QCD specialist's technical response, and whether this is the same author/effort as
  Craig's companion "FERMIACC: Agents for Particle Theory" AI-tooling paper (arXiv:2603.22538,
  axis-5 WATCH only — the tool, not a math/physics result); CORRECTION (2026-10-17, W42 weekly
  capture-leak sweep): this note had called 2603.22538 "already-tracked," but it carried no
  discrete line of its own anywhere on the ledger — a capture leak, now closed via a queue line
  below.
- 2026-11-05 (daily): STAGE BUMP seed → emerging — a third independent author (Edward Witten,
  arXiv:2611.05051, see evidence) has now engaged with this exact construction, alongside Craig
  and a cited-but-unlocated Hsu, crossing from a single-author claim into multiple groups actively
  working the same problem (the "multi-source, forming" bar for `emerging`). Confidence held at
  `medium`, not raised to `high`: Witten's note is not a corroboration of correctness — it flags a
  genuine remaining obstruction (the chiral-fermion path integral's non-positivity blocks Monte
  Carlo in practice), so the vetting-status caution stands. Caught via community pulse (Woit's
  blog), not the arXiv title-triage sweep — same title-blind failure class as the trend's own
  creation. Chase next session: Hsu's uncited paper, and any lattice-QCD specialist reaction to
  Witten's note specifically.
  - 2026-12-21 — https://cdn.openai.com/pdf/e30847dd-30ae-4b10-94c2-d0797c97be47/hamiltonian-formulation-of-chiral-lattice-gauge-theories.pdf
    — Nathaniel Craig (UC Santa Barbara/KITP, OpenAI), "Hamiltonian Formulation of Chiral Lattice
    Gauge Theories": a DIFFERENT approach from the trend's original Euclidean-path-integral/overlap-
    fermion construction — a Hamiltonian lattice formulation in 3+1 dimensions, gapping mirror
    fermions with a gauge-symmetry-preserving pairing field, illustrated on chiral SU(5) (matter
    content admitting the Standard Model gauge group). Directly engages the obstruction Witten's
    note flagged (Euclidean path-integral non-positivity blocking Monte Carlo in practice): the
    paper's second, Hamiltonian-based realization is offered as having "realistic prospects for
    simulation." PDF opened and read directly this session (via the OpenAI "GPT-Ada" press release,
    `openai.com/index/gpt-ada-physics/`, dated 2026-12-21 — announced alongside the de Sitter
    M-theory result, see new seed trend below). Not yet on arXiv at fetch time.
- notes: 2026-12-22 (daily): second author-driven advance via a different (Hamiltonian, not
  Euclidean) construction, released as part of OpenAI's new "GPT-Ada"/"Voyager" disclosure program
  (same program as the de Sitter M-theory result below) rather than the `github.com/openai/math`
  channel already tracked elsewhere on this ledger — Craig himself remains the common author
  across both the original overlap-fermion route and this Hamiltonian route. `last_evidence`
  advances 2026-11-03 → 2026-12-21. Confidence held `medium` (addresses, but does not yet
  independently resolve by outside confirmation, the positivity obstruction).

### Proof of the Erdős–Simonovits rational exponents conjecture (Epoch AI model, human-verified)
- stage: dormant | confidence: medium | first_seen: 2026-10-14 | last_evidence: 2026-10-13
- what: axis-1 DOMAIN-CADENCE LANDMARK. The rational exponents conjecture of Erdős and Simonovits
  (a decades-old question in extremal/Turán graph theory: for every rational $r\in[1,2]$ there is a
  graph $H$ with $\mathrm{ex}(n,H)=\Theta(n^r)$) is resolved in a proof CLAIMED BY EPOCH AI — a
  third AI organization (after OpenAI, Anthropic) now disclosing a claimed major math result — and
  written up/explained by eight prominent extremal combinatorialists (Conlon, Janzer, Jiang, Kim,
  Lee, Liu, Longbrake, Yepremyan): "We present a proof of this conjecture claimed by Epoch AI,
  explaining how it builds upon ideas and methods developed by many researchers." Per Epoch AI's own
  "FrontierMath Erdős" page (found via `tvly search`, not yet independently opened this session — see
  SOURCES.md staging), their pipeline requires a submission to pass Lean proof-checking
  (`Comparator`, maintained by the Lean FRO) before being accepted as resolving a conjecture — a
  stronger formal-verification gate than OpenAI's unrefereed-PDF disclosure pattern, though the
  human write-up itself is still a fresh, non-peer-reviewed arXiv preprint. HYPE-SKEPTICISM CAUTION
  still applies (AI-claimed result, same tier as the other AI-assisted claims on this ledger) but is
  PARTIALLY OFFSET by (a) the Lean-verification gate and (b) eight named, credentialed human authors
  willing to put their names on an explanatory write-up — closer in kind to the Linear Hadwiger
  Conjecture (GPT-6 Astra-assisted, Norin–Steiner) precedent than to OpenAI's bare unrefereed drops.
- evidence:
  - 2026-10-13 — https://arxiv.org/abs/2610.18713 — Conlon, Janzer, Jiang, Kim, Lee, Liu, Longbrake,
    Yepremyan, "A proof of the rational exponents conjecture": human-authored explanatory write-up of
    a proof claimed by Epoch AI; abstract + authors verified via arXiv API and the arXiv abstract page
    this session.
- notes: 2026-10-14 (daily, seed creation): caught via the day's math.CO/NT broad-rotation batch
  (title carries no AI-attribution keyword, so this was a content-triage catch, not a coverage gap).
  `tvly search` chase on "Epoch AI" surfaced the FrontierMath Erdős program page (epoch.ai) —
  source-discovery candidate staged in SOURCES.md (1 sighting). Watch for: Epoch AI's own primary
  disclosure page (not yet opened directly this session, 404 on a guessed path), independent referee
  commentary, and whether this becomes a recurring disclosure channel alongside openai.com/
  anthropic.com (promotion bar: 2 sightings).
  - 2026-12-12 (weekly, W50, DORMANCY PROBE — hit exactly 60 days quiet by last_evidence): probed
    this trend's own channel (`tvly search` on "rational exponents conjecture Erdős Simonovits
    proof", math.CO-adjacent; and `tvly extract` on Epoch AI's own FrontierMath Erdős benchmark
    page, `epoch.ai/benchmarks/frontiermath-erdos` — now independently opened for the first time,
    closing the standing SOURCES.md flag). The benchmark page (own "last updated" date: 2026-10-29)
    confirms 17/68 problems solved program-wide but shows no new activity specific to this
    conjecture beyond the already-tracked 2610.18713 write-up; no referee outcome, no further
    independent commentary found. A genuinely empty probe → STAGE MOVED to `dormant` per the
    domain-cadence 60-day threshold. Confidence held `medium`.

### Disproof of the Erdős unit-distance conjecture (OpenAI model, human-verified by Alon et al.)
- stage: dormant | confidence: medium | first_seen: 2026-10-14 | last_evidence: 2026-05-20
- what: axis-1 DOMAIN-CADENCE LANDMARK, BACKFILLED CAPTURE-LEAK CLOSURE. The planar unit distance
  problem (Erdős, 1946 — "one of the best-known questions in combinatorial geometry," with a
  monetary prize historically offered for its resolution) is disproved: an internal OpenAI model
  constructs point configurations with at least $n^{1+\delta}$ unit-distance pairs for infinitely
  many $n$ (some fixed $\delta>0$), beating the "square grid" bound long believed near-optimal. This
  result was explicitly named in this ledger's OpenAI mass-disclosure trend notes since 2026-08-03
  ("the May 20 2026 Erdős unit-distance-conjecture counterexample... noted for context, not
  backfilled") but never given its own evidence/queue line — a genuine capture leak, closed this
  session. STRONG VETTING SIGNAL (the best-vetted of the AI-claimed results tracked on this ledger):
  a human-verified, independently-written digest — "Remarks on the disproof of the unit distance
  conjecture" — was co-authored by NINE prominent mathematicians (Noga Alon, Thomas F. Bloom, W. T.
  Gowers [Fields Medalist], Daniel Litt, Will Sawin, Arul Shankar, Jacob Tsimerman, Victor Wang,
  Melanie Matchett Wood), who confirm the construction and its number-theoretic machinery
  (Ellenberg–Venkatesh / Golod–Shafarevich / Hajir–Maire–Ramakrishna ideas). HYPE-SKEPTICISM CAUTION
  still formally applies (AI-generated, OpenAI unrefereed) but this is the closest this ledger has to
  a genuine positive human-vetting outcome on an AI math claim.
- evidence:
  - 2026-05-20 — https://arxiv.org/abs/2605.20695 — Alon, Bloom, Gowers, Litt, Sawin, Shankar,
    Tsimerman, Wang, Wood, "Remarks on the disproof of the unit distance conjecture": human-verified
    digest of the OpenAI-generated counterexample; abstract + authors + date verified via arXiv API
    this session.
  - 2026-05-20 — https://cdn.openai.com/unit-distance-proof.pdf — OpenAI, "Planar Point Sets with Many
    Unit Distances": the original AI-generated construction; title/abstract verified via `tvly
    search` this session (original announcement: "An OpenAI model has disproved a central conjecture
    in discrete geometry," openai.com).
  - 2026-05-20 — https://arxiv.org/abs/2605.20579 — Will Sawin, "An explicit lower bound for the
    unit distance problem": an independent, same-day human improvement giving an explicit δ=0.014
    (at least n^1.014 unit-distance pairs) — a further author beyond the 9-person "Remarks" digest
    above, engaging with and sharpening the construction's own quantitative content. Abstract +
    author verified via arXiv API this session.
- notes: 2026-10-14 (daily, seed creation, CAPTURE-LEAK CLOSURE): both primaries pre-date this
  session by ~5 months; backfilled now per the capture-leak reconciliation rule (a primary named in
  another trend's notes-prose without its own evidence/queue line). Directly upstream of the next new
  seed trend below (the sum-product conjecture disproof, which reuses ideas from this construction).
  - 2026-W42 recalibration (dormancy-clock clarification, no action — same precedent as Graham's
    rearrangement conjecture's own W40 note): `last_evidence` (2026-05-20) is nominally 150 days
    old today, which would read as past even the 120-day archive line — but this trend was only
    first_seen 2026-10-14 (3 days ago) and is a BACKFILLED landmark (the "evidence" is the result's
    own publication date, not a signal of continuing activity). Per the precedent set for the
    Ramsey trend at its own creation and reaffirmed for Graham's rearrangement conjecture, a freshly
    created/backfilled trend's dormancy clock runs from when THIS LEDGER started tracking it, not
    from the backlog artifact's own date — NOT a dormancy case. This note exists so a future session
    does not mechanically read the raw day-count and misfire an archive action.
  - 2026-12-16 (daily, DORMANCY PROBE, capture failure resolved — NOT dormant): first_seen hits 63
    days today (dormancy clock = first_seen for this BACKFILLED landmark). Probed via `tvly search`
    and a direct arXiv author search (Sawin, Naslund) — found a genuine capture failure: Will
    Sawin's own same-day improvement (evidence above, 2605.20579) had never been given its own
    evidence line. A secondary (non-primary) source also names a further, later improvement by Eric
    Naslund to exponent 1.043 (~October 2026, said to be mostly Lean-checked) — NOT located on
    arXiv or elsewhere this session (no URL invented per the hard rule); flagged as a chase item for
    a future session. The Sawin capture is enough to keep this trend active — NOT moved to
    `dormant`. Stage held `seed`/medium.
  - 2026-12-23 (daily, DORMANCY PROBE → moved `dormant`): first_seen hits 70 days today (dormancy
    clock = first_seen for this BACKFILLED landmark, per the precedent above). Probed via
    `WebSearch` for any post-June-2026 update on the Alon/Bloom/Gowers/Litt/Sawin/Shankar/
    Tsimerman/Wang/Wood result, or on the flagged Naslund exponent-1.043 chase — found only the
    already-known May/June 2026 coverage (OpenAI's announcement, Ars Technica); nothing dated after
    June 2026 on any channel this trend's evidence comes from (arXiv author search, OpenAI's own
    disclosure channel, math-commentary press). Empty probe → moved `dormant` per the domain-cadence
    60-day threshold. Confidence held `medium` (a well-vetted result gone quiet, not a weakening of
    the underlying vetting); the Naslund chase item remains open for a future session.

### Disproof of the Erdős–Szemerédi sum-product conjecture (Bloom–Sawin–Schildkraut–Zhelezov)
- stage: dormant | confidence: medium | first_seen: 2026-10-14 | last_evidence: 2026-05-27
- what: axis-1 DOMAIN-CADENCE LANDMARK, BACKFILLED CAPTURE-LEAK CLOSURE, HUMAN-AUTHORED (no AI
  involvement, no hype-skepticism caveat needed). The sum-product conjecture (Erdős–Szemerédi) —
  that for any finite $A\subset\mathbb{R}$, $\max(|A+A|,|AA|)$ must be close to $|A|^2$ — is
  disproved: Bloom, Sawin, Schildkraut, Zhelezov construct arbitrarily large $A\subset\mathbb{R}$
  with $\max(|A+A|,|AA|)\le|A|^{2-c}$ for an absolute constant $c>0$, also disproving the "many sums
  and products" generalization. Per OpenAI's own "Ten Advances" footnote (found via `tvly search`
  this session) and Quanta's "Why the Legendary Erdős Problems Are Falling to AI" (Konstantin Kakaes),
  this human result directly built on techniques from the AI-generated unit-distance disproof above —
  a notable case of an AI result accelerating ordinary human mathematical research, not replacing it.
- evidence:
  - 2026-05-27 — https://arxiv.org/abs/2605.28781 — Bloom, Sawin, Schildkraut, Zhelezov, "The
    sum-product conjecture is false for real numbers": abstract + authors + date verified via arXiv
    API this session.
- notes: 2026-10-14 (daily, seed creation, CAPTURE-LEAK CLOSURE): surfaced via a `tvly search` chase
  on OpenAI's "Ten Advances" footnote while researching the Epoch AI rational-exponents catch above;
  pre-dates this session by ~5 months, never previously captured on this ledger. Same footnote also
  names Pohoata's "Split primes and the Elekes–Rónyai problem" and Saha–Xu–Ye's "Furthest Pair
  Requires Quadratic Time..." as further human follow-on work — both routed to `observation_queue`
  below (narrower/more technical, not independently verified as landmark-tier this session).
  - 2026-W42 recalibration (dormancy-clock clarification, no action — same precedent as Graham's
    rearrangement conjecture's own W40 note, and the unit-distance trend immediately above): the
    dormancy clock for this BACKFILLED landmark runs from first_seen (2026-10-14, 3 days ago), not
    from the raw `last_evidence` (2026-05-27, nominally 143 days old) — NOT a dormancy case. Logged
    so a future session does not mechanically misfire an archive action on the raw day-count.
  - 2026-12-16 (daily, DORMANCY PROBE → dormant): first_seen hits 63 days today, crossing the
    60-day line. Probed via `tvly search` and a direct arXiv abstract search for "sum-product
    conjecture" + Erdős — the only candidate follow-up found (Garaev–Konyagin, "Few sums of many
    products," arXiv:2611.38975, 2026-11-28) addresses a related but distinct sumset-growth
    question, not this trend's own "what is the optimal exponent" open question, and does not cite
    or engage the Bloom–Sawin–Schildkraut–Zhelezov disproof — judged off-theme, not folded in as
    evidence. Genuinely empty probe for this trend's own sub-theme → moved to `dormant`. Re-check at
    the 120-day archive line (~2027-02-13) or sooner if a genuine follow-up on the optimal exponent
    appears.

### First detection of the rotational kinematic Sunyaev–Zel'dovich effect (Goldstein–Hill)
- stage: dormant | confidence: medium | first_seen: 2026-10-14 | last_evidence: 2026-10-13
- what: axis-3 DOMAIN-CADENCE LANDMARK — a clean, ordinary peer-reviewed first-of-kind detection, NO
  AI involvement and no hype-skepticism caveat. Goldstein & Hill report the first robust evidence for
  the rotational kinematic Sunyaev–Zel'dovich (rkSZ) effect: a dipolar CMB anisotropy from Thomson
  scattering off rotating intracluster gas in galaxy clusters, a predicted-but-previously-unconfirmed
  secondary CMB signature distinct from the thermal/kinematic SZ effects already used for cluster
  cosmology.
- evidence:
  - 2026-10-13 — https://link.aps.org/doi/10.1103/lz37-crg1 — Goldstein, Hill, "Evidence of Galaxy
    Cluster Rotation and Intrahalo Gas Motions in the Cosmic Microwave Background," Phys. Rev. Lett.
    137, 161001 (2026): first robust rkSZ detection; title/authors/journal/date verified via the APS
    PRL RSS feed this session. Preprint: https://arxiv.org/abs/2512.10951 (2025-12-11).
- notes: 2026-10-14 (daily, seed creation): caught via the routine daily PRL RSS sweep (on-axis,
  title-visible, no coverage gap). Watch for follow-up measurements on additional cluster samples
  (statistical significance / sample-size growth) and any connection to existing intracluster-gas-
  dynamics or cluster-cosmology trends.
  - 2026-12-12 (weekly, W50, DORMANCY PROBE — hit exactly 60 days quiet by last_evidence): probed
    this trend's own channel (`tvly search` on "rotational kinematic Sunyaev-Zel'dovich rkSZ
    Goldstein Hill follow-up") — no follow-up measurement or citation on the ROTATIONAL variant
    specifically found (results returned were on the unrelated, already-established ordinary
    kinematic-SZ literature). A genuinely empty probe → STAGE MOVED to `dormant` per the
    domain-cadence 60-day threshold; this is a clean, already-published first-of-kind detection
    with nothing further to vet, not a capture failure. Confidence held `medium`.

### The spacetime Penrose conjecture (mathematical general relativity)
- stage: dormant | confidence: medium | first_seen: 2026-10-15 | last_evidence: 2026-10-14
- what: axis-2 DOMAIN-CADENCE LANDMARK with a vetting-status dimension: the GENERAL (non-time-
  symmetric) spacetime Penrose inequality — a ~50-year-old conjecture of Roger Penrose's, open
  since the Riemannian (time-symmetric) case was settled by Huisken–Ilmanen (2001) and Bray (2001)
  — now has TWO independent claimed treatments within a week of each other. (1) OpenAI's Oct 6
  mass-disclosure (already tracked above, earlier in this ledger) includes result-family #260, "Spacetime Penrose
  inequalities: enclosing area, charge, rotation, and anti-de Sitter extensions" (several
  constituent manuscripts, all dated October 5, 2026), an AI-generated, UNREFEREED claim of the
  fully general case (arbitrary second fundamental form) in all dimensions n≥3 — same heavy
  hype-skepticism caution as the rest of that disclosure. (2) A new HUMAN preprint by Hubert Bray
  (co-prover of the original 2001 Riemannian case), Tuan Dolmen, Marcus Khuri, and David Schmidt
  proves the inequality unconditionally for the restricted but still broad "maximally
  parameterized" class of initial data (same local degrees of freedom as an arbitrary symmetric
  2-tensor), in all dimensions n≥3, via a new 1-parameter family of generalized Schoen–Yau
  identities — and its own abstract EXPLICITLY states "we believe this is what the OpenAI paper
  posted last week on October 6, 2026 claims to have done," i.e. an established-expert team
  independently engaging with and partially corroborating an AI org's claim on the same named
  conjecture within days — exactly the kind of vetting-status datapoint this ledger exists to
  track. Held at `seed` on the strength of the human paper (established, field-founding authors;
  domain-cadence landmark on a named 50-year conjecture) with the OpenAI claim tracked alongside
  as the broader (more general, still unrefereed) companion claim.
- evidence:
  - 2026-10-14 (v1) — https://arxiv.org/abs/2610.20559 — Bray, Dolmen, Khuri, Schmidt, "Proof of
    the Penrose Conjecture for Maximally Parameterized Initial Data Sets": unconditional proof of
    the spacetime Penrose inequality for maximally parameterized asymptotically flat data, all
    dimensions n≥3, under the dominant energy condition. Abstract/authors verified via arXiv API
    this session.
  - 2026-10-05 (per OpenAI's own repo; found 2026-10-15) — https://github.com/openai/math —
    `CONTENTS.md` result-family #260, "Spacetime Penrose inequalities: enclosing area, charge,
    rotation, and anti-de Sitter extensions" (constituent preprints incl. "The spacetime Penrose
    inequality with charge and original-data rigidity," "A Charged Reduction of the Spacetime
    Penrose Inequality in Spatial Dimensions at Least Four," "The Kerr–Newman Penrose Inequality
    for Axisymmetric Electrovacuum Exteriors"): OpenAI's own repo CONTENTS.md opened directly
    (`raw.githubusercontent.com`) this session — claims the general-case inequality beyond the
    maximally-parameterized restriction. AI-generated, unrefereed; part of the already-tracked
    722-manuscript disclosure, not independently verified by this radar.
- notes: 2026-10-15 (daily, seed creation): caught via the routine math-category arXiv sweep
  (title-visible, "Penrose Conjecture" keyword match) — the Bray–Dolmen–Khuri–Schmidt paper's own
  abstract named the OpenAI connection, which this session then confirmed directly against
  OpenAI's own CONTENTS.md (result-family #260, previously outside this ledger's non-exhaustive
  sample of that disclosure's named conjectures — see the OpenAI mass-disclosure trend's notes,
  cross-referenced there too). Also on `study_shelf`. Watch for: independent referee engagement on
  the Bray et al. paper; whether OpenAI's general-case claim (#260) draws its own independent
  human engagement (the same promotion-to-own-seed pattern already used for the quasi-Riemann-
  Hypothesis result-family); whether the two treatments' overlap region (maximally parameterized
  data) is found to agree.
  - 2026-12-14 (daily, DORMANCY PROBE — 60 days quiet by first_seen/last_evidence alike): probed the
    trend's own channels — a routine gr-qc/math.DG arXiv title-triage this session (nothing new on
    either the Bray et al. or OpenAI #260 claims) plus a `tvly search` on "spacetime Penrose
    inequality Bray Dolmen Khuri Schmidt" — found only the original paper itself and MathDB's own
    tracking page (`mathdb.com/p/406482/penrose-conjecture`), which states plainly: "This is
    substantial progress, but it does not settle the unrestricted conjecture; the preprint's result
    remains unverified here" — confirming, not updating, the status quo. Genuinely empty probe →
    STAGE MOVED to `dormant`. Confidence held `medium`.

### A starlike counterexample to the hot spots conjecture (Atar–Burdzy)
- stage: dormant | confidence: medium | first_seen: 2026-10-15 | last_evidence: 2026-10-14
- what: axis-1 DOMAIN-CADENCE LANDMARK (spectral geometry / PDE): a significant strengthening of
  the known refutation of Rauch's "hot spots" conjecture (that the hottest/coldest point of a
  generic insulated body, at late times, lies on the boundary). The conjecture's original
  counterexamples (Burdzy–Werner 1999) required non-simply-connected 2D domains; this new result,
  by Rami Atar and Krzysztof Burdzy (Burdzy himself the author of the 1999 counterexample),
  constructs a bounded, simply-connected (starlike about the origin) Lipschitz domain in ℝ³ whose
  first Neumann eigenfunction has its unique global maximum in the domain's INTERIOR (at the
  origin) rather than on the boundary — extending the refutation to a far more restrictive, closer
  to a previously-expected-true, class of domains.
- evidence:
  - 2026-10-14 (v1) — https://arxiv.org/abs/2610.19908 — Atar, Burdzy, "A starlike 3-dimensional
    counterexample to the hot spots conjecture." Abstract/authors verified via arXiv API this
    session.
- notes: 2026-10-15 (daily, seed creation): caught via the routine math-category arXiv sweep
  (title-visible, "counterexample to the hot spots conjecture" keyword match). Unrefereed preprint;
  standard caution, same tier as the Drézet–Ballico-Ellia entry above (explicit construction, not
  AI-assisted). Also on `study_shelf`. Watch for independent confirmation/citation.
  - 2026-12-14 (daily, DORMANCY PROBE — 60 days quiet): probed the trend's own channel — a routine
    math.AP arXiv title-triage this session plus a `tvly search` on "hot spots conjecture Atar
    Burdzy starlike counterexample citation" — returned only mirrors of the original paper itself
    (arxiv.org/html, ar5iv), no citing follow-up found. Genuinely empty probe → STAGE MOVED to
    `dormant`. Confidence held `medium`.

### M23 realized as a Galois group over Q, completing the inverse Galois problem for sporadic groups (Huang–Jackson–Lee–Poonen–Pries–Zhang)
- stage: dormant | confidence: high | first_seen: 2026-10-16 | last_evidence: 2026-08-09
- what: axis-1 DOMAIN-CADENCE LANDMARK, BACKFILLED CAPTURE-LEAK CLOSURE (same class as the GW231123
  and Abel Prize backfills) — completes a ~40-year program: 25 of the 26 sporadic finite simple
  groups were realized as Galois groups over ℚ by the late 1980s via rigidity methods (Thompson,
  Matzat, Malle et al.); the Mathieu group M23 was the last holdout. This paper produces an explicit
  degree-23 polynomial with rational coefficients whose splitting field has Galois group M23 over ℚ,
  closing the inverse Galois problem for all 26 sporadic groups. High-confidence authorship (Bjorn
  Poonen, MIT, a leading number theorist, among 6 co-authors) and an explicit, checkable
  construction — held at `high` confidence despite being a preprint, same treatment this ledger
  gives other explicit-construction results from established authors. AI assistance is disclosed
  (accelerated computation) but the result/proof is human-authored and explicit, not an AI-claimed
  proof — axis-5 WATCH only, not the axis-1 hype-skepticism caution tier.
- evidence:
  - 2026-08-09 — https://arxiv.org/abs/2608.08538 — Huang, Jackson, Lee, Poonen, Pries, Zhang, "The
    Mathieu group M23 is a Galois group over ℚ." Abstract/authors/date verified via arXiv API this
    session.
  - 2026-08-11 — https://icarm.io/news/icarm-s-blake-jackson-involved-in-solving-the-inverse-galois-problem-for-the-las/
    — ICARM's own announcement (co-author Blake Jackson is an ICARM Innovation Engineer), confirming
    the 40-year program and background. Opened directly via `tvly extract` this session.
- notes: 2026-10-16 (daily, seed creation, CAPTURE-LEAK BACKFILL): surfaced via this session's
  deeper AI-watch-lane chase on icarm.io (previously staged in SOURCES.md on 2026-10-15 from only a
  single webinar-announcement page) — its own `/news` index had never been swept past that one page,
  missing this and the item below for over two months. A genuinely significant pure-math landmark
  that carries essentially zero AI-hype-skepticism risk (explicit, checkable, human-led). Watch for:
  - 2026-W43 recalibration (Amendment I version-history spot-check): 2608.08538 found silently
    revised to v2, updated 2026-10-07 — same title/abstract/result, no new claim; low materiality.
    No change to the trend's own `last_evidence` (backfill precedent: set by the paper's own
    content date, not a cosmetic revision timestamp).
  independent verification/citation of the M23 construction.
  - 2026-W42 recalibration (dormancy-clock clarification, no action — same precedent as Graham's
    rearrangement conjecture's own W40 note): `last_evidence` (2026-08-09) is nominally 69 days old
    today, well inside the 60-day window by itself, but this note exists for the record anyway
    since this is also a BACKFILLED landmark (first_seen 2026-10-16, 1 day ago) — the dormancy
    clock runs from first_seen, not from the backlog artifact's own date, consistent with how this
    ledger treats every backfilled-landmark trend.
  - 2026-12-14 (daily, DORMANCY PROBE — 59 days quiet by first_seen, one day short of the 60-day
    line): probed via `tvly search` on "Mathieu group M23 Galois group over Q Poonen follow-up" —
    found a new independent tracking page, `cairn-commons.com/problems/inverse-galois-problem`
    ("The inverse Galois problem over Q: status as of December 2026"), opened directly this session:
    confirms the Aug 2026 result and adds a verification detail not previously on file — the
    explicit degree-23 polynomial and regular M23-extension were "certified with Magma" (a computer
    algebra system). Minor corroborating detail, not new mathematical content; not yet a dormancy
    case (59, not 60+, days) so stage held at `seed`/`high`. `cairn-commons.com` staged in
    SOURCES.md as a candidate axis-1 status-tracking source (1 sighting).
  - 2026-12-16 (daily, DORMANCY PROBE → dormant): first_seen hits 61 days today, crossing the
    60-day domain-cadence line (dormancy clock runs from first_seen for this BACKFILLED landmark,
    per the standing precedent). Probed via `tvly search "Mathieu group M23 Galois group over Q
    inverse Galois problem Poonen"` — only SEO/aggregator hits (yaycoolstuff.com, isitsolved.com,
    handwiki.org), none a primary or independent-expert engagement; per the hard rules these do not
    count as evidence or as breaking the probe's emptiness. Genuinely empty probe → moved to
    `dormant`. Re-check at the 120-day archive line (~2027-02-13) or sooner if independent
    verification/citation of the M23 construction appears.

### First evidence that X(2370) is dominantly a glueball (BESIII Collaboration)
- stage: dormant | confidence: medium | first_seen: 2026-10-17 | last_evidence: 2026-09-01
- what: axis-3 DOMAIN-CADENCE LANDMARK, PROMOTED from the observation_queue/study_shelf (held there
  since a 2026-07-22 capture-leak catch, never previously promoted to its own trend despite meeting
  the landmark-single-result bar). From 10 billion J/ψ events, the BESIII Collaboration reports the
  strongest evidence yet that the light hadron X(2370) is dominantly the lightest 0⁻⁺ glueball — a
  particle made purely of gluons, sought since the 1970s — via a flavor-singlet-consistent
  suppressed-decay-mode signature. An experimental-collaboration result (not an unrefereed AI/solo
  claim), with named-expert corroboration already on file, though not yet a unanimous consensus.
- evidence:
  - 2026-07-22 — https://arxiv.org/abs/2607.20366 — BESIII Collaboration, "Lightest $0^{-+}$ Glueball
    as Dominant Constituent of $X(2370)$": abstract + collaboration authorship verified via arXiv
    API this session (v1 2026-07-22).
  - 2026-05-26 (v1; backfill, found this session via a CERN Courier chase) —
    https://arxiv.org/abs/2605.26495 — BESIII Collaboration, "Observation of the $X(2370)$ in
    $J/ψ\rightarrowγK^{0}_{S}K^{0}_{S}π^{0}$ and $J/ψ\rightarrowγπ^{0}π^{0}η$": two further decay
    channels (>14σ and >20σ respectively) combined with the already-tracked $K^0_SK^0_Sη'$ channel
    to pin mass 2359(+13/-14) MeV, width 170(+44/-29) MeV. Same collaboration, same experiment —
    corroborating detail, not a second independent group. Abstract/authors verified via arXiv API
    this session.
  - 2026-09-01 (v1) — https://arxiv.org/abs/2609.01342 — Ben, Yang, Zou, "On the Nature of
    $X(2370)$": a COMPETING-INTERPRETATION paper, exactly the vetting-status watch item this
    trend's creation note flagged — argues the BESIII glueball arguments are "flawed" and the
    claimed conclusion "unjustified," proposing instead that every observed property of X(2370) is
    naturally explained by a $\bar Σ Σ$ (baryon-antibaryon) molecular state. Abstract/authors
    verified via arXiv API this session (v1 2026-09-01, v2 2026-09-06). Found via a CERN Courier
    17 September review article ("A case for pure glue") opened this session, which also names a
    supporting lattice-QCD prediction (Chen, Gui, Li, Sun, arXiv:2605.01757, pseudoscalar glueball
    at 2395±14 MeV) — below-bar context, not added as its own evidence line.
- notes: 2026-10-17 (weekly, W42, PROMOTION): this result sat on the queue + study_shelf since a
  2026-07-22 capture-leak catch (chased via a Hacker-News pointer, missed by the ordinary arXiv
  sweep for 27 days), widely covered mid-August by Nature News, Science, Ars Technica and
  ScienceAlert — "an experimental triumph" (Colin Morningstar, CMU, quoted in Science), though
  caution remains ("no single smoking gun" — Bruce Yabsley, U. Sydney, quoted in Nature). Promoted
  to its own seed trend this week (this week's queue-tiering review, per AGENTS.md's domain-cadence
  landmark-single-result bar) rather than left as a queue/shelf-only item indefinitely. Confidence
  medium (named-expert corroboration exists but is not unanimous; no formal collaboration-internal
  peer review cited yet). Watch for: a definitive/consolidated collaboration treatment, or a
  competing-interpretation paper.
  - 2026-10-20 (daily): the watched-for competing-interpretation paper ARRIVED (Ben-Yang-Zou,
    ΣΣ̄-molecule reading, see evidence above) — found via a CERN Courier retrospective, not the
    standing arXiv sweep (hep-ex/hep-ph category batches had already rolled past its Sept 1 v1 by
    the time this ledger started tracking the trend). Confidence held at medium — the glueball
    reading now has a genuine, named rival interpretation in the literature, not just outside
    caution quotes. Watch for: a BESIII or third-party response to the molecular-interpretation
    challenge.
  - 2026-W43 recalibration: `last_evidence` field reconciled against the evidence list (per last
    week's flag) — CORRECT, not stale: 2026-09-01 is the Ben-Yang-Zou paper's own posting date
    (the newest evidence item by content date), not a discovery-lag artifact; this trend's
    discovery of that paper happened 2026-10-20, but the convention this ledger uses throughout is
    the evidence's own date, not the session that found it. No change. Now 54 days old — inside the
    60-day dormancy window but worth a fresh hep-ex/hep-ph-specific chase next session if no
    collaboration response surfaces.
  - 2026-11-05 (daily, DORMANCY PROBE, 65 days quiet, first crossing of the 60-day threshold):
    probed this trend's own evidence channels — CERN Courier (checked earlier this session,
    stale since Oct 1, no new HEP content at all) plus a `WebSearch "X(2370) glueball BESIII
    2026"` covering the Sept 1 → Nov 5 window — found only already-tracked material (the same
    Aug-2026 BESIII announcement, the already-evidenced competing-interpretation paper, and older
    background). No new on-scope hit inside the window. Empty probe → moved to `dormant` per the
    60-day domain-cadence window. Not archived (well short of 120 days); re-check for a BESIII or
    third-party response to the molecular-interpretation challenge whenever next revisited.

### Proof of the Erdős–Szemerédi sunflower conjecture (Bucić–He–Lee)
- stage: seed | confidence: medium | first_seen: 2026-10-20 | last_evidence: 2026-11-09
- what: axis-1 DOMAIN-CADENCE LANDMARK, found via today's math category-rotation batch. Erdős and
  Szemerédi conjectured in the 1970s that any collection of subsets of $[n]$ avoiding a $k$-sunflower
  has size at most $c_k^n$ for some $c_k<2$; the $k=3$ case followed from Croot-Lev-Pach and
  Ellenberg-Gijswijt's cap-set-problem breakthrough (via a reduction of Alon-Shpilka-Umans) — the
  same celebrated polynomial-method machinery behind the Naslund-Sawin sunflower-lemma improvement.
  This paper proves the FULL conjecture for every $k\ge3$. Matija Bucić (Princeton) is a leading
  extremal/probabilistic combinatorialist; a clean, complete resolution of a famous 50-year-old
  Erdős problem, not an incremental bound. CORRECTION (W51): the paper's own "Statement on the use
  of AI" (read directly from the PDF this session) discloses that the proof of its Theorem 2 was
  found by ChatGPT 6 Astra Pro, prompted to generalize the $k=3$ slice-rank argument — contradicting
  this trend's creation-note claim of "no AI-assistance disclosed." The authors verified all results
  and take full responsibility; a Lean 4.35 formalization is referenced as forthcoming on a "Palomar
  repository" (axis-5 watch).
- evidence:
  - 2026-10-19 (v1) — https://arxiv.org/abs/2610.26686 — Bucić, He, Lee, "Proof of the
    Erdős-Szemerédi sunflower conjecture": abstract + authors verified via arXiv API this session;
    full PDF read this session (AI-use statement, see above).
  - 2026-11-09 — https://functor.network/user/3333/entry/2059 — Bogdan Grechuk's independent
    technical exposition of the proof ("The Erdős–Szemerédi Sunflower Conjecture Is Proved"):
    explains the vector-sunflower/polynomial-method argument in detail. Opened and read in full via
    `tvly extract` this session — independent expert engagement, not the authors.
- notes: 2026-10-20 (daily, seed creation): unrefereed preprint, standard caution — a multi-author,
  well-credentialed resolution of a classical named conjecture directly building on an
  already-celebrated technique (cap-set/polynomial method). Watch for: referee outcome, community
  reaction (this is squarely the kind of result Quanta covers).
  - 2026-12-19 (weekly, W51, DORMANCY PROBE — 61 days quiet, first crossing of the 60-day line):
    arXiv version history checked (still v1, no revision). `tvly search` on the paper's own title
    found a genuine capture failure, not silence: Bogdan Grechuk's independent exposition
    (2026-11-09, evidence above) and the paper's own AI-use statement (read directly from the PDF,
    not previously opened) had never been captured. `last_evidence` advanced 10-19→11-09. Kept
    `seed`/medium — NOT moved to `dormant`.

### First observation of weak magnetism in neutron decay (Camarasa-Domene–González-Alonso–Novoa-Brunet)
- stage: seed | confidence: medium | first_seen: 2026-10-20 | last_evidence: 2026-11-09
- what: axis-3 DOMAIN-CADENCE LANDMARK (first-of-kind), found via today's physics category-rotation
  batch. Weak magnetism — a hallmark prediction of Gell-Mann's conserved-vector-current (CVC)
  hypothesis — had never been directly observed in the decay of the free neutron because the usual
  observable (the β asymmetry) cannot separate the weak-magnetism form factor $g_M$ from the
  axial-to-vector ratio λ. Combining β-asymmetry measurements with the neutron lifetime and the
  $\mathcal{F}t$ value of superallowed $0^+\to0^+$ decays lifts the degeneracy: $g_M=4.47(87)$,
  matching the CVC prediction of 4.71 and excluding the absence of weak magnetism at 5.1σ (5.0σ-6.1σ
  across dataset variations) — "the first observation of weak magnetism in the decay of the free
  neutron nearly seven decades after Gell-Mann's prediction." A phenomenological reanalysis of
  existing data (not a new experiment), by established CVC/β-decay theorists.
- evidence:
  - 2026-10-19 (v1) — https://arxiv.org/abs/2610.26792 — Camarasa-Domene, González-Alonso,
    Novoa-Brunet, "First observation of weak magnetism in neutron decay": abstract + authors
    verified via arXiv API this session.
  - 2026-11-09 — https://arxiv.org/abs/2611.12801 — Gerald A. Miller (U. Washington), "Isospin
    violation and the neutron weak magnetic moment": an independent follow-up calculation
    (constituent quark models) bounding isospin-violation/electromagnetic corrections to the
    measured $g_M$ at ≲1% — found via an INSPIRE-HEP citation search on this trend's own record
    (1 citing paper) this session; abstract/author/date verified via arXiv API.
- notes: 2026-10-20 (daily, seed creation): unrefereed preprint, standard caution, but a
  phenomenological/statistical result building transparently on public neutron-decay data (no
  AI-assistance, no extraordinary-claim-scale jump) — lower epistemic risk than a from-scratch
  single-result claim. Watch for: referee outcome, and whether the significance holds up as new
  neutron-lifetime/asymmetry measurements arrive.
  - 2026-12-19 (weekly, W51, DORMANCY PROBE — 61 days quiet, first crossing of the 60-day line):
    arXiv version history checked (still v1). A `tvly search` on the paper's title found only
    echo/repost channels (no independent commentary) — but an INSPIRE-HEP citation check on this
    trend's own INSPIRE record (a channel this trend's evidence lives on, hep-ph/nucl-th) surfaced
    one genuine independent citing paper (Miller, evidence above), a capture failure, not silence.
    `last_evidence` advanced 10-19→11-09. Kept `seed`/medium — NOT moved to `dormant`.

### AI-claimed resolution of the percolation-criticality conjecture (Benjamini–Schramm; Claude and OpenAI, independently)
- stage: dormant | confidence: medium | first_seen: 2026-09-04 (promoted from `observation_queue` 2026-10-22) | last_evidence: 2026-10-21
- what: axis-1 DOMAIN-CADENCE LANDMARK + AI-WATCH LANE: TWO fully independent AI organizations have
  now separately claimed proofs that critical Bernoulli percolation has no infinite cluster — the
  Benjamini–Schramm criticality conjecture, which (via Kozma–Nitzan's 2024 reduction) implies
  θ(p_c)=0 for nearest-neighbour bond percolation on ℤᵏ for every k≥2, closing the famous
  intermediate-dimension gap (3≤k≤10, crucially ℤ³) left open between Harris/Kesten (k=2) and the
  lace-expansion regime (k≥11) — Conjecture 1 of Duminil-Copin's ICM 2018 problem list. Anthropic/
  Claude's claim (2026-09-04) proves it via Kozma–Nitzan's own Conjecture 3 ("near-one gluing");
  OpenAI's claim (preprints dated 2026-09-24, disclosed 2026-10-06 as part of its 722-manuscript
  release) proves a more general form directly for every quasi-transitive graph, via a different
  route, and separately proves the companion Benjamini–Schramm NONUNIQUENESS conjecture (p_c<p_u on
  nonamenable quasi-transitive graphs). Promoted out of `observation_queue` today: the item has now
  drawn mainstream-press coverage with named-expert reaction (Scientific American) and a human
  mathematician's own exposition note explicitly treating "the proof" as established enough to
  write up (Gouéré) — sustained multi-source engagement on a landmark single result, per AGENTS.md
  § Domain cadence, even though BOTH underlying claims remain wholly AI-generated and unrefereed.
  HEAVIEST unrefereed-preprint caution, doubled: two independent AI labs claiming the same landmark
  within three weeks of each other is a striking convergence signal, but neither has a completed
  independent human verification; Lean-checked (Claude's route) is not independently audited, and
  OpenAI's route has no formalization confirmed opened this session.
- evidence:
  - 2026-09-04 — https://github.com/anthropics/formal-math/blob/795efb86f191735c5481675763537cfb4ff37e55/percolation/README.md
    — Claude (Anthropic) with human author Justin Leder, complete Lean 4/Mathlib formalization of
    θ(p_c)=0 for all d≥2, via a new "additive gluing inequality"; repo README states the proof is
    "not yet... refereed by anyone independent of the author." (Full detail/history retained in the
    `observation_queue` entry this promotes, below.)
  - 2026-09-24 (preprints dated; disclosed 2026-10-06) — https://github.com/openai/math (CONTENTS.md
    items #213–#214) — OpenAI, "Critical percolation on every quasi-transitive graph" /
    "The Benjamini–Schramm nonuniqueness conjecture": resolves the bond form of the criticality
    conjecture for every infinite, connected, locally finite, quasi-transitive graph with p_c<1
    (specializing to no infinite cluster at criticality for bond AND site percolation on ℤ³), and
    separately proves p_c<p_u on every nonamenable quasi-transitive such graph. Opened directly via
    `raw.githubusercontent.com` (CONTENTS.md) this session — an INDEPENDENT route (not via
    Kozma–Nitzan) to essentially the same landmark Claude claimed three weeks earlier.
  - 2026-09-30 — https://www.scientificamerican.com/article/ai-solves-a-holy-grail-problem-from-probability-theory/
    — Scientific American, "AI solves a 'holy grail' problem from probability theory": reports the
    Claude/Anthropic claim, notes Hugo Duminil-Copin's 2026-08-30 prediction (four days before the
    claim surfaced) that AI would likely resolve "the most famous conjecture in our field," and
    quotes Benedikt Jahnel (TU Braunschweig) on the mixed community reaction ("ambivalent feelings...
    joy... mixed with disappointment that an AI supplied the crucial step"). No independent
    verification reported. Opened directly via `WebFetch` this session.
  - 2026-10-21 (v1) — https://arxiv.org/abs/2610.30063 — Jean-Baptiste Gouéré, "On the proof of the
    Kozma-Nitzan conjecture": exposition of a proof of Conjecture 1 of Kozma–Nitzan. ATTRIBUTION
    RESOLVED this week (full PDF opened): Gouéré's own reference [9] for the proof he expounds is a
    THIRD, previously-uncaptured OpenAI manuscript, "Critical bond and site percolation on the
    cubic lattice" (dated 2026-09-24, same disclosure batch as #213/#214) — distinct from both
    already-tracked OpenAI items (#213 "every quasi-transitive graph," #214 the nonuniqueness
    conjecture). Gouéré's reference [10] IS OpenAI's quasi-transitive-graph paper (matching #213),
    which he explicitly states he does "not consider... in these notes." So OpenAI independently
    proved the conjecture via the SAME Kozma–Nitzan route Claude used, in addition to its own
    differently-routed quasi-transitive-graph proof — not a misattribution, a genuine third
    manuscript. Also newly found via Gouéré's own reference [1] (not independently opened before
    this session): Arthur Blanc-Renaudie, "Notes on Kozma and Nitzan's proof of θ(p_c)=0"
    (arXiv:2610.10502, 2026-10-07) — a human-intelligible exposition SPECIFICALLY of the
    Claude/Leder Lean proof ("The proof was recently found by AI, but was very poorly written. Our
    version is much shorter..."), the counterpart on Claude's route to what Gouéré did for OpenAI's.
    Both verified via full-text `WebFetch` this session.
  - 2026-09-24 (v1; newly captured, third OpenAI manuscript, same disclosure batch as #213/#214) —
    https://github.com/openai/math/blob/main/preprints/Critical-bond-and-site-percolation-on-the-cubic-lattice-September-24-2026/paper.pdf
    — OpenAI, "Critical bond and site percolation on the cubic lattice": proves Kozma–Nitzan's
    Conjecture 1 directly (the SAME conjecture Claude's route proves), independently of the
    quasi-transitive-graph route in #213/#214. Verified via Gouéré's reference [9] this session.
  - 2026-10-07 (v1) — https://arxiv.org/abs/2610.10502 — Arthur Blanc-Renaudie, "Notes on Kozma and
    Nitzan's proof of θ(p_c)=0": human-intelligible, shortened exposition of the Claude/Leder Lean
    proof specifically (not OpenAI's) — the first independent human engagement with THAT route.
    Full text verified via `WebFetch` this session.
- notes: 2026-10-22 (daily, promotion): see `observation_queue`'s original 2026-09-04 entry (now
  superseded by this trend) for the full original capture detail, Kalai's blog post, and the
  Fields-medal prediction context. Watch for: an independent Lean audit of Claude's proof, any
  human/traditional verification of OpenAI's #213/#214 route, a statement from Kozma, Nitzan, or
  Duminil-Copin.
  - 2026-W43 recalibration: Gouéré attribution flag RESOLVED (see evidence above) — not a
    misattribution; OpenAI's 2026-09-24 disclosure batch in fact contains (at least) THREE distinct
    manuscripts on this landmark, not two, one of which uses Claude's own Kozma–Nitzan route. Two
    independent human expository notes now exist, one per AI lab's route (Blanc-Renaudie on
    Claude's; Gouéré on OpenAI's) — neither is a referee report or a from-scratch independent
    re-derivation, so confidence held at `medium`; this is the closest this trend has come to
    genuine human engagement with the actual proof mechanics on both sides. `last_evidence`
    unchanged (both newly-captured items predate 2026-10-21).
  - 2026-12-21 (daily, DORMANCY PROBE, 61 days quiet): probed GitHub (anthropics/formal-math,
    openai/math — both re-checked today for other purposes, no new percolation item in either),
    and a `tvly search` over the window. The search surfaced a pedagogical YouTube explainer
    ("No Percolation at Criticality: the θ(p_c)=0 Proof, Visualized," undated in the snippet) that
    appears to walk through the ALREADY-tracked Claude/Kozma–Nitzan route rather than report a new
    result, and a claimed arXiv-hosted paper, "Critical site percolation dies on (almost) every
    quasi-transitive graph," surfaced only via an `alphaxiv.org` mirror with a non-numeric URL
    slug — a direct arXiv API title search this session found NO matching entry, so this could not
    be verified as a real primary (flag as a possible search-index anomaly, not cited). INCONCLUSIVE
    rather than a clean empty probe — kept at `seed` (not demoted); chase next session: confirm
    whether a genuine site-percolation extension (Timár-style, nonunimodular case) exists on arXiv
    under a different title, since the search snippet's math content (polynomial/exponential/
    subexponential growth cases) is substantive enough to be a real claim, not boilerplate.
  - 2026-W52 recalibration (DORMANCY PROBE, resolves the 12-21/12-24 inconclusive flag): a direct
    web search for the specific claim ("site percolation," "quasi-transitive graphs," Benjamini–
    Schramm) surfaced only the pre-existing Grimmett–Li 2022/2024 "Hyperbolic site percolation" /
    "Percolation critical probabilities of matching lattice-pairs" papers (already superseded
    context, not a new 2026 claim) — the `alphaxiv.org` anomaly does not correspond to any real
    arXiv entry. CLEAN EMPTY probe this time. Moved `seed` → `dormant`; no archive action (last
    real evidence 2026-10-21, 66 days — well under the 120-day line from first_seen 2026-09-04 too).

### Disproof of Hochster's small Cohen-Macaulay conjecture / negative resolution of the Eisenbud-Schreyer-Weyman Ulrich-bundle question
- stage: seed | confidence: medium | first_seen: 2026-10-22 | last_evidence: 2026-11-30
- what: axis-1 DOMAIN-CADENCE LANDMARK, a multi-group convergence caught via a survey paper found in
  today's math.AG sweep. For a smooth complex projective surface Y with an ample, globally
  generated divisor H such that H²<σ(Y) (the signature), a September 2026 cluster of independent
  results showed: (a) no ULRICH BUNDLES exist when H is very ample, answering NEGATIVELY the
  Eisenbud–Schreyer–Weyman (2003) question for sheaves supported on the whole variety; (b) no
  ARITHMETICALLY COHEN-MACAULAY bundles exist either, disproving HOCHSTER's 1973 SMALL
  COHEN-MACAULAY CONJECTURE for this class of surfaces. Per the survey, "four preprints and an
  AI-generated manuscript" produced this obstruction across September 2026, with at least two named
  independent human groups (Anghel; Lopez, extending to arbitrary dimension) — clears the
  domain-adaptation landmark bar (two 20th-century named conjectures disproved) and approaches the
  multi-group convergence bar. Unrefereed preprints; one contributing manuscript is AI-generated
  (not independently identified this session) — standard caution.
- evidence:
  - 2026-10-21 (v1; found via today's math.AG arXiv sweep) — https://arxiv.org/abs/2610.30027 —
    Cristian Anghel, "The recent counterexamples to the Eisenbud-Schreyer-Weyman Ulrich problem
    (2003) and to Hochster's small Cohen-Macaulay conjecture (1973): a survey, with a generalization
    to arbitrary dimension": the survey/generalization itself, naming and citing the September 2026
    cluster below. Abstract opened via arXiv API this session.
  - 2026-09-02 (v1; independently opened via arXiv API this session, W43 weekly) —
    https://arxiv.org/abs/2609.02718 — Cristian Anghel, "Smooth Counterexamples to the
    Eisenbud–Schreyer–Weyman Ulrich Existence Problem": confirmed via abstract — a rank-independent
    Bogomolov–Hodge obstruction gives a smooth counterexample on the exponent-3 Hesse surface.
  - 2026-09-06 (v1; independently opened via arXiv API this session, W43 weekly) —
    https://arxiv.org/abs/2609.06678 — Angelo Felice Lopez, "On the existence of smooth varieties of
    any dimension carrying no Ulrich bundles for some very ample line bundle": confirmed via
    abstract — using Anghel's dimension-2 examples, extends the obstruction to every $n\ge3$ plus
    further dimension-2 examples.
  - 2026-11-30 (v1) — https://arxiv.org/abs/2611.41725 — Cristian Anghel, Filip Chindea, "Lim
    Cohen-Macaulay sequences and section rings of surfaces": proves the section ring of (Y,H) (same
    setup as above, with H²<K_Y²-8χ) admits no graded LIM Cohen-Macaulay sequence either — the
    asymptotic substitute for small Cohen-Macaulay modules that Bhatt, Hochster and Ma had proposed
    as a possible fallback — closing off that route (and, under an added bound, extends the
    no-lim-sequence conclusion to the completion at the vertex). Abstract/authors verified via arXiv
    API this session; found via the daily's DORMANCY PROBE independent news search (a Tech Times
    article dated 2026-12-02 flagged it).
- notes: 2026-10-22 (daily, seed creation): the underlying September results were never previously
  captured by this ledger (not found in any prior report/TRENDS.md grep) — a genuine, if delayed,
  capture via the survey's own citations rather than at original publication. Watch for: independent
  confirmation, and whether the AI-generated contribution the survey mentions (not individually
  identified) draws its own vetting-status commentary.
  - 2026-W43 recalibration: Anghel (2609.02718) and Lopez (2609.06678) independently opened and
    verified via arXiv API this session (per last week's flag) — both titles/abstracts confirm the
    survey's characterization exactly; no discrepancy found. The survey's "four preprints and an
    AI-generated manuscript" claim remains only partially enumerated (these two plus the survey
    itself are the only three individually identified so far) — still a standing watch item, not
    chased further this session (time-budget).
  - 2026-W44 recalibration (Amendment I version-history spot-check): Lopez's preprint (2609.06678)
    found silently revised to v3, updated 2026-09-10 — predates this trend's last_evidence
    (2026-10-21), same author/result, no new group, no last_evidence change. Anghel's two tracked
    preprints (2610.30027, 2609.02718) show no v-update. Not promoted.
  - 2026-12-10 (daily, DORMANCY PROBE catch): this trend's silent window (last_evidence 2026-10-21
    → today) was probed via an independent news search over the window — found a CAPTURE FAILURE:
    Anghel (now with Chindea) closed off the "lim Cohen-Macaulay sequence" fallback route Bhatt/
    Hochster/Ma had proposed (evidence above, 2611.41725). Kept stage `seed`/confidence `medium`
    (same author extending his own prior result, not yet an independent second group on THIS
    specific extension — though Lopez's earlier independent extension to arbitrary dimension still
    stands). last_evidence advances 2026-10-21 → 2026-11-30.

### Resolution of the Gauss–Fourier conjecture (critical points of rational functions)
- stage: dormant | confidence: low | first_seen: 2026-10-23 | last_evidence: 2026-10-22
- what: axis-1 DOMAIN-CADENCE LANDMARK (provisional), found in today's math category-rotation batch.
  A conjecture attributed to Gauss and Fourier, open for "over two centuries" per the authors' own
  framing, states every real critical point of $p'(s)/p(s)$ (for a real polynomial $p$) is
  associated with a pair of non-real zeros of $p$. Lande Ma and Zhaokun Ma claim a complete
  resolution across two companion papers, handling what they term the "first kind" and "second
  kind" of zeros of $(p'(s)/p(s))'$ via a root-locus method. HEAVY HYPE-SKEPTICISM CAUTION: two
  unrefereed preprints from authors with no track record visible to this session on a claimed
  200+-year-old named conjecture — flag "unrefereed preprint — claim," track vetting; held at
  `low` confidence pending any independent engagement (unlike the Simon's-$L^2$ item above, no
  named-authority context was found this session to assess credibility).
- evidence:
  - 2026-10-21 (v1) — https://arxiv.org/abs/2610.29790 — Lande Ma, Zhaokun Ma, "Principle of
    generating critical points of rational functions and Gauss-Fourier conjecture for second-kind
    zeros." Abstract + authors verified via arXiv API this session.
  - 2026-10-22 (v1) — https://arxiv.org/abs/2610.30620 — Lande Ma, Zhaokun Ma, "Comprehensive
    Resolution of the Gauss-Fourier Conjecture for the First Kind of Zeros." Abstract + authors
    verified via arXiv API this session.
- notes: 2026-10-23 (daily, seed creation): seeded under the domain-adaptation landmark-single-
  result bar (a long-standing named conjecture, claimed fully resolved); confidence held at `low`
  rather than `medium` given no corroborating context on the authors/venue was found this session —
  next session or the weekly should attempt a `tvly search` for any response to these two papers.
  Watch for: any expert commentary, citation, or correction.
- 2026-12-21 (daily, DORMANCY PROBE, 60 days quiet): `tvly search` on both papers' authors/titles
  this session found only the two original preprints themselves (and their own arXiv/ar5iv/Semantic
  Scholar mirrors) plus ONE further unrelated prior claim by the SAME author pair ("Complete
  Resolution of B. Shapiro's Conjecture 12," 2025-10-10, Semantic Scholar) — itself a grand,
  self-published "complete resolution" of a different named conjecture, reinforcing rather than
  easing the standing hype-skepticism flag (a recurring claim-pattern from this pair, not a
  one-off). No independent engagement, citation, or correction found on either Gauss-Fourier paper
  in the 60-day window. EMPTY PROBE — moved to `dormant`. Re-check if either paper draws outside
  engagement, or if a third Ma/Ma "complete resolution" surfaces (worth a per-submitter
  concentration note at that point).

### Resolution of the Propeller Conjecture (Khot–Naor 2008): OpenAI claim + independent human simplification (Heilman)
- stage: dormant | confidence: medium | first_seen: 2026-10-26 | last_evidence: 2026-10-23
- what: axis-1/5 DOMAIN-CADENCE LANDMARK, split from the already-tracked OpenAI mass-disclosure trend
  (same precedent as the quasi-Riemann-Hypothesis #003 and spacetime-Penrose #260 splits). The
  Propeller Conjecture of Khot and Naor (2008) — the sum of squared lengths of Gaussian first moments
  of any finite measurable partition of Euclidean space is at most $9/(8\pi)$ — underlies an NP-
  hardness result (via a separate Unique Games theorem) for improving a clustering approximation
  ratio. OpenAI's October 6 mass disclosure includes this as result-family #096 ("The Gaussian
  propeller conjecture in every dimension"), never individually evidenced on this ledger until today.
  An independent human specialist, Steven Heilman, now simplifies, sharpens (pinning the equality
  case precisely), and partially DE-COMPUTERIZES OpenAI's proof — a genuine vetting-positive signal,
  the same class as Kerr's/Banks's simplifications on the quasi-RH trend.
- evidence:
  - 2026-10-05 (per OpenAI's own repo; found 2026-10-26) — https://github.com/openai/math —
    `CONTENTS.md` result-family #096, "The Gaussian propeller conjecture in every dimension"
    (constituent preprint: `preprints/The-Gaussian-Propeller-Bound-in-Every-Dimension-September-24-2026/main.pdf`):
    proves the bound in every dimension plus the equality case and, combined with a separate Unique
    Games theorem, the resulting clustering NP-hardness consequence. OpenAI's own CONTENTS.md opened
    directly via `raw.githubusercontent.com` this session.
  - 2026-10-23 — https://arxiv.org/abs/2610.32158 — Steven Heilman, "On the Propeller Conjecture":
    simplifies and improves OpenAI's proof, shows equality occurs only for three 120-degree planar
    sectors (up to symmetries/measure-zero changes/orthogonal cross products), and removes computer
    assistance from the three-dimensional case (which previously used an epsilon-net traversal).
    Abstract + author verified via arXiv API this session.
- notes: 2026-10-26 (daily, seed creation/split): caught via the Amendment J full-abstract pass
  (today's category math.CV) finding nothing, which prompted a broader cross-listed-category check of
  the same day's batch — Heilman's paper's primary category is `cs.CC`, outside this ledger's swept
  math/physics category rotation (same category-blind-miss class as the 3SUM/APSP and 4-to-1-games
  misses). Confidence `medium` (not `high`): OpenAI's own manuscript remains wholly AI-generated and
  unrefereed; Heilman's paper is itself a fresh, not-yet-cited preprint, though the de-computerization
  of the 3D case is a genuine, checkable vetting-positive signal distinct from mere exposition. Watch
  for: citations of Heilman's paper, further independent engagement, and any commentary on OpenAI's
  own manuscript specifically.
  - 2026-W52 recalibration (DORMANCY PROBE, 64 days quiet): a citation/follow-up search for
    Heilman's paper and for OpenAI's result-family #096 found nothing beyond the already-tracked
    2013 Heilman–Jagannath–Naor precursor (a different, pre-existing paper this trend's own `what`
    field already distinguishes from) — EMPTY probe. Moved `seed` → `dormant`; no archive action
    (first_seen 2026-10-26, well under the 120-day line).

### Resolution of the Harary–Hill conjecture (crossing number of $K_n$): OpenAI claim + independent human exposition (Balko)
- stage: seed | confidence: medium | first_seen: 2026-10-27 | last_evidence: 2026-11-05
- what: axis-1/5 DOMAIN-CADENCE LANDMARK, split from the OpenAI mass-disclosure trend (same
  precedent as the quasi-RH/spacetime-Penrose/Propeller splits). The Harary–Hill conjecture (1963)
  states the crossing number of the complete graph $K_n$ is exactly
  $\frac14\lfloor n/2\rfloor\lfloor(n-1)/2\rfloor\lfloor(n-2)/2\rfloor\lfloor(n-3)/2\rfloor$ — one of
  graph theory's most famous 60+-year-old open problems. OpenAI's October 6 disclosure includes a
  claimed proof; Martin Balko (Charles University, Prague — an established crossing-number/graph-
  drawing researcher, independent of OpenAI) now posts a streamlined, more accessible exposition
  that simplifies several steps and extends the result to determine crossing numbers of several
  other graph families — the same independent-human-engagement pattern as Heilman's Propeller-
  Conjecture paper and Balko/Tevelev-style expositions already tracked on this ledger.
- evidence:
  - 2026-10-06 (per OpenAI's disclosure; not independently opened this session) — https://github.com/openai/math
    — the Harary–Hill proof is among the Oct 6 result families (per Balko's abstract, "recently
    announced by OpenAI (2026)"); not independently cross-checked against `CONTENTS.md` this
    session (time-budget) — flagged for next session to locate the exact result-family number.
  - 2026-10-25 (v1) — https://arxiv.org/abs/2610.34444 — Martin Balko, "Proof of the Harary–Hill
    conjecture: an exposition": a streamlined, simplified rewrite of OpenAI's proof, explicitly
    calling the original "quite difficult to follow." Abstract + author verified via arXiv API
    this session.
  - 2026-11-03 (v1) — https://arxiv.org/abs/2611.03515 — Gelasio Salazar, "The proof of the
    Harary–Hill conjecture: a detailed exposition and an extension to rotation systems": a SECOND
    independent specialist's exposition of OpenAI's proof (also calling it "very hard to follow"),
    extending the argument to rotation systems. A second independent-human-engagement data point
    on the same OpenAI proof, same pattern as Balko's. Abstract + author verified via arXiv API
    this session.
- notes: 2026-10-27 (daily, seed creation/split): caught in today's math category-rotation batch
  (keyword triage on "conjecture"/"proof of"). Confidence `medium`: a credible independent
  specialist's exposition is a vetting-positive signal, but OpenAI's own manuscript remains
  wholly AI-generated and unrefereed, and this session did not independently verify the
  result-family's exact number/scope in `CONTENTS.md`. Watch for: that verification, further
  citations of Balko's exposition, and any correctness caveats.
  - 2026-11-04 (daily): a SECOND independent exposition (Salazar, see evidence) — two independent
    specialists have now separately found OpenAI's original proof hard to follow and rewritten it;
    both expositions agree the underlying argument holds, a strengthening vetting-positive signal.
    No stage/confidence change (still unrefereed at the source). last_evidence advances
    2026-10-25 → 2026-11-03.
  - 2026-W45 recalibration (Amendment I version-history spot-check, first check): Balko's
    2610.34444 found silently revised to v2, updated 2026-11-05 — POSTDATES the recorded
    last_evidence (2026-11-03); last_evidence advances accordingly. Same title/author, no new
    claim. Salazar's 2611.03515 shows no v-update. Not promoted.

### Independent same-day AI claims refuting the Exponential Time Hypothesis (OpenAI + Anthropic)
- stage: dormant | confidence: low | first_seen: 2026-10-27 | last_evidence: 2026-10-27
- what: axis-5 AI-WATCH-LANE DOMAIN-CADENCE LANDMARK, EXTRAORDINARY-CLAIM caution at the highest
  tier this ledger tracks. The Exponential Time Hypothesis (ETH, Impagliazzo–Paturi 1999-2001)
  postulates 3-SAT requires $2^{\Omega(n)}$ worst-case time; it underlies most of fine-grained
  complexity theory's conditional lower bounds (the same family as the already-tracked 3SUM/APSP
  trend). On essentially the SAME day (2026-10-25/26), TWO different AI organizations each
  published a Lean-formalized claim refuting it: Anthropic (an internal research Claude model) via
  both hexagonmath.org and its own `anthropics/formal-math` GitHub repo, and OpenAI (its own
  internal model) via its `openai/math` repo. The two claims are related but not verified identical
  (Anthropic: a deterministic $2^{o(n)}$-time 3-SAT decision/counting algorithm; OpenAI: a
  deterministic algorithm exactly counting $k$-CNF satisfying assignments in
  $(n+m)^{O_k(1)}2^{n/(\log n)^{1/2+o(1)}}$ time, also yielding new $\mathsf E^{\mathsf{NP}}$ circuit
  lower bounds). OpenAI states "an independent group led by Impagliazzo, Paturi, and Williams will
  examine the proof" — i.e. the hypothesis's OWN original authors are reviewing it, a strong
  (though not yet completed) credibility signal. HEAVIEST hype-skepticism caution: wholly
  AI-generated, unrefereed by anyone outside each lab as of this session, and ETH-refutation claims
  of this kind have a history of hidden gaps; track the vetting OUTCOME, not the claim.
- evidence:
  - 2026-10-25 (v1, dated by hexagonmath feed) — https://hexagonmath.org/2610.00577 — "A
    $2^{o(n)}$ Time Algorithm for 3-SAT," attributed to Anthropic (an internal research Claude
    model), Lean 4-formalized. Abstract opened directly via `WebFetch` this session.
  - 2026-10-26 (per feed `updated` timestamp; undated commit otherwise) — https://github.com/anthropics/formal-math/blob/main/eth
    — Anthropic's own Lean-formalization repo, `eth/` project: states the same deterministic
    counting algorithm and explicitly "refutes the Exponential Time Hypothesis," citing a
    `paper.pdf`. README opened directly via `WebFetch` this session (no independent verification of
    the Lean build/comparator-check status).
  - 2026-10-26 — https://github.com/openai/math (`CONTENTS.md` #378, `history.md`'s same-day entry)
    — "Disproof of the Exponential Time Hypothesis" / "The Exponential Time Hypothesis is False":
    OpenAI's own repository, opened directly via `raw.githubusercontent.com` this session; states
    the Impagliazzo–Paturi–Williams independent-review plan.
  - 2026-10-27 — https://www.scientificamerican.com/article/dueling-proofs-from-openai-and-anthropic-astound-scientists/
    — Joseph Howlett, "Dueling proofs from OpenAI and Anthropic astound scientists": names
    Russell Impagliazzo and Ramamohan Paturi (UC San Diego) and Ryan Williams (MIT) as actively
    working WITH OpenAI on the independent investigation (Williams states OpenAI will sponsor a
    dedicated CS conference on the proof); frames the OpenAI/Anthropic claims as a direct,
    unresolved conflict ("the article describes the result as controversial"); flags a
    transparency gap (proprietary model, no released prompts/compute/chain-of-thought); notes
    that refuting ETH would not automatically resolve P vs NP. Opened directly via `WebFetch`
    this session.
- notes: 2026-10-27 (daily, seed creation): caught via two independent lanes the same session —
  the hexagonmath.org `/rss/all` daily sweep (Anthropic's posting) and the openai/math
  `history.md` changelog check (prompted by a 706-point Hacker News front-page story linking
  OpenAI's own Oct 26 publication page, which also announced the Yang–Mills claim below — see that
  trend). Held at `seed`/`low` (not merely queued) per the domain-cadence precedent of seeding a
  landmark EVENT pre-referee (same as the OpenAI mass-disclosure and Hadwiger/Hopf-S⁶ precedents) —
  but `low`, not `medium`, given NO outside-the-originating-lab verification exists yet for either
  claim. Watch for (top daily-chase priority): the Impagliazzo/Paturi/Williams review outcome;
  whether the two labs' algorithms are mathematically the same construction; any complexity-theory
  community reaction (Woit/Baez/Aaronson-type commentary, Hacker News/community-pulse threads).
  - 2026-10-28 (daily): mainstream-press corroboration (Scientific American, see evidence) —
    the Impagliazzo/Paturi/Williams review is confirmed ACTIVE (not merely announced), with a
    dedicated conference now planned; the conflict between OpenAI's and Anthropic's claims is
    explicitly unresolved as of this article. Two further hexagonmath.org postings this session —
    "Some exposition of 'The Exponential Time Hypothesis Is False'" (2610.00572) and "On counting
    satisfying assignments via polynomial separation" (2610.00574, a "preliminary exposition" of a
    weaker $O_\varepsilon(2^{\varepsilon n})$-time qualitative form) — are third-party expository/
    reproduction attempts at OpenAI's specific construction, not independent NEW claims; opened
    directly via `curl` this session, logged here (not given separate evidence lines, to respect
    the 10-item cap) as early community engagement with the mathematics itself, distinct from the
    press/governance reaction above. last_evidence advances 2026-10-26 → 2026-10-27.
  - 2026-W52 recalibration (DORMANCY PROBE, 60 days quiet): a news/press search for the
    Impagliazzo–Paturi–Williams review's outcome found it still ACTIVE/ongoing (one secondary
    summary reports Williams called parts of OpenAI's proof routine while flagging other parts for
    scrutiny, Impagliazzo called the result surprising — neither a referee report nor a verdict),
    with no update beyond what is already tracked — EMPTY probe for NEW evidence. Moved `seed` →
    `dormant`; this does not mean the controversy is settled, only that no fresh primary artifact
    has appeared in 60 days. No archive action (first_seen 2026-10-27, well under 120 days). Watch:
    the review's eventual conclusion is exactly the kind of event that should reactivate this trend
    immediately on the next capture.

### OpenAI's claimed proof of Yang–Mills existence and a QCD/Standard-Model completion
- stage: seed | confidence: medium | first_seen: 2026-10-27 | last_evidence: 2026-12-24
- what: axis-2/3 EXTRAORDINARY-CLAIM, the single highest-magnitude item this ledger has ever logged
  if confirmed: Yang–Mills existence and mass gap is one of the seven Clay Millennium Prize Problems
  (claymath.org). OpenAI's Oct 26 publication, "Working with academic communities to build
  scientific understanding," states its internal model produced a natural-language proof of
  Yang–Mills existence (2026-09-09) and then of QCD (2026-09-18), with the Yang–Mills Lean
  formalization completed 2026-10-16; OpenAI describes the physics result as "a mathematically
  rigorous existence proof of certain interacting quantum field theories containing gauge fields and
  fermions in four dimensions, including Quantum Chromodynamics (QCD) and a unified completion of
  the Standard Model." CRITICAL CAVEAT, from Peter Woit's same-day commentary (opened directly this
  session): OpenAI's press release does NOT state whether the "existence" claim includes the MASS
  GAP (the actual Millennium condition) — Woit suspects it may be a weaker "existence for small
  volume" result and calls the omission "intentionally deceptive" if so; he also reports that,
  beyond the press release, NO manuscript, Lean proof, or further detail has been made public —
  OpenAI has instead appointed a review panel (David Gross leading Arthur Jaffe, Michael Douglas,
  Igor Klebanov, Nikita Nekrasov — senior, credible QFT theorists) with private access, pending some
  future "transition." This is PROVISIONAL in the most extreme sense this ledger tracks: an
  announcement of a result, not yet an inspectable claim. AGMAI (the IAS advisory group, already
  tracked on the OpenAI mass-disclosure trend) published a statement the SAME day, "Recommendation
  for Immediate Release of Yang–Mills AI Output," arguing the finished Lean formalization leaves "no
  scientific reason" to withhold the material — i.e. the release AGMAI called for is the press
  release itself, not the underlying proof.
- evidence:
  - 2026-10-26 — https://openai.com/index/building-scientific-understanding-with-academic-communities/
    — OpenAI's own publication page (direct `curl`/`WebFetch` 403; opened via `tvly extract` this
    session, corroborated by a `tvly search` snippet quoting the Sept 9/Sept 18/Oct 16 dates
    verbatim). Confirms the claim, the dates, and the Gross-led review panel.
  - 2026-11-09/10 (document; opened 2026-11-16) — https://github.com/yang-mills-group/YM/blob/main/docs/assessment-1.pdf
    — the shepherding committee's own "Validation of the OpenAI Yang–Mills construction"
    (companion to their Nov 10 release), downloaded via `raw.githubusercontent.com` and read
    directly via `pdftotext` this session — THE PRIMARY RELEASE this trend has been chasing since
    its creation. States their judgment that the Oct 28 Lean submission "proves that a relativistic
    quantum field theory satisfying the Wightman axioms can be constructed as a scaling limit of
    four-dimensional Wilson lattice gauge theory for any simple compact gauge group" via
    subsequential-limit COMPACTNESS (weak existence) — explicitly: "It does not prove that the
    infinite-volume limit is unique or that there is a mass gap." This is existence in a WEAKER
    sense than Jaffe–Witten's own Millennium Problem statement requires (see the Woit evidence line
    below, which quotes Jaffe–Witten excluding weak/compactness existence as a solution) — a
    precise primary-sourced scope correction, not just a skeptic's reading.
  - 2026-11-11 — https://www.math.columbia.edu/~woit/wordpress (post "The Yang-Mills Publicity
    Stunt," opened via `WebFetch` on the feed this session) — Peter Woit argues OpenAI's Oct 26
    press release claims more than the Nov 9–10 committee materials support: quotes Jaffe–Witten's
    own problem statement verbatim, "We specifically exclude weak-existence (compactness) as the
    solution to the existence part of the Millennium problem" (https://www.claymath.org/wp-content/uploads/2022/06/yangmills.pdf),
    directly matching what the assessment PDF above admits; questions the claimed "Standard Model
    completion" (may be only a Higgs-less minimal SU(5) GUT, which disagrees with experiment); calls
    the Millennium-Problem framing misleading; calls for the group to correct the record, release
    all documents, and disband. Cites two independent human-authored write-ups of the Lean proof:
    Martin Hairer (Fields Medalist) at https://github.com/hairer/humanise-yang-mills and Scott
    Armstrong at https://github.com/scottnarmstrong/yang-mills-informalization — neither
    independently opened this session (flagged for next session's chase) — plus a new statement
    site, https://hep-open-release.org/, from "a large group of prominent theorists" criticizing
    non-release practices (staged below in SOURCES.md).
  - 2026-11-11/12 — https://www.scientificamerican.com/article/openais-shepherds-affirm-blockbuster-physics-result/
    — Joseph Howlett (opened via `WebFetch` this session): the committee's Nov 9 statement says the
    submission "proves the existence of pure Yang–Mills theory" under standard problem statements,
    with the Lean code released Nov 10; the committee says it does "not claim to fully understand
    the proof yet." Michael R. Douglas: four-dimensional Yang–Mills had "never been properly
    understood mathematically" despite 50+ years of work. Scott Armstrong (independent write-up
    author above): welcomes the Lean release but argues AI-lab results should be reviewed in the
    open rather than via closed shepherding committees. Confirms mass gap and a rigorous Standard
    Model reduction remain unestablished — corroborates the assessment PDF's own scope, independent
    secondary confirmation of the primary document.
  - 2026-10-27 (document itself; found/opened 2026-11-04) — https://www.kitp.ucsb.edu/sites/default/files/YM_working_group.pdf
    — the shepherding committee's OWN statement (Douglas, Gross [chair], Jaffe, Klebanov, Nekrasov),
    hosted at KITP (an already-tracked institute); downloaded and read directly via `pdftotext` this
    session (WebFetch could not parse the PDF's text layer). RESOLVES the standing open question
    on mass-gap scope: the committee states explicitly "confinement and the mass gap remain very
    important important open challenges" — confirming Woit's suspicion that only EXISTENCE
    (including fermion coupling/QCD) is claimed, not the mass gap. New concrete detail: on Oct 16
    Gross was asked by OpenAI to "assume custody" of the proof and chose the rest of the committee;
    the committee states "We have no responsibility to OpenAI"; they are still validating the Lean
    formalization against the informal statement and have NOT yet released it; once satisfied they
    will release the Lean proof, then their assessment together with "the full 1147-page LLM
    proofs" (first concrete page count on file). Cites a related primary for next-session chase:
    Douglas, "The Yang–Mills Millennium problem," Nat. Rev. Phys 8, 86–97 (2026). Found via a
    MathOverflow community-pulse pointer ("Lean 4 verification of a no-go bridge...", intake only,
    not itself evidence) → `tvly search` → this primary PDF.
  - 2026-10-06 (repository; found/opened 2026-11-04) — https://github.com/ethanwsussman/Yang--Mills-LLM-experiment
    — RESOLVES the standing "Alpöge–Sussman repository URL" open item carried across the 2026-10-27,
    10-28, 11-02 and 11-03 reports. Opened directly via `WebFetch`. The repo (Ethan Sussman, with
    Levent Alpöge — already tracked via the Hopf-problem/S⁶ trend) is an independent, from-scratch,
    PUBLICLY-posted attempt (using Claude, credited explicitly for the mathematical ideas under
    Alpöge's guidance — AI-watch-lane: track the result, not the method) to complete Balaban's
    4D Yang–Mills existence program. Status per its own README (none of it verified): QED3 (242pp,
    "if correct" has the full construction incl. Osterwalder–Schrader axioms, believed essentially
    correct but unchecked); YM3 (857+1201pp, OS axioms for tr[F²] "if correct," one author less
    confident); YM4 (unfinished, "appears to" have an existence argument, called "very long and
    largely not understandable" by Alpöge, "more likely than not mostly correct" per Sussman, who
    urges caution). An update note in the README acknowledges OpenAI's own YM4 construction and
    says the authors will continue regardless. EXTREME caution tier (self-described as largely
    unverified LLM output, "slop" in the authors' own term) — tracked because it is the one named,
    independent, from-scratch competing effort this ledger has been chasing for 3+ sessions.
  - 2026-11-17 (v1) — https://hexagonmath.org/2611.00543v1 — Zeng Chunping, "From Four-Dimensional
    Wilson Lattice Gauge Theory to Quantum Yang–Mills Theory, with a Conditional Mass-Gap Theorem":
    Part I of a planned series by the same submitter as the 2611.00492 compilation above; recompiles
    the Lean-verified construction and gives full proofs of every step derivable from the
    definitions, including — UNDER an explicit, individually registered package of
    renormalization-group and analytic assumptions — a CONDITIONAL mass-gap theorem. Consistent
    with, not a reversal of, the committee's own "mass gap not proved" scope: the gap is proved
    only conditionally on stated assumptions, not unconditionally. EXTREME caution (hexagonmath,
    same submitter/venue class as 2611.00492). Opened directly via `WebFetch`/hexagonmath RSS this
    session.
  - 2026-11-25 — https://www.kitp.ucsb.edu/sites/default/files/4th-Statement-About-Quantum-YangMills-Theory_Nov-25.pdf
    — the shepherding committee's 4th statement (Douglas, Gross [chair], Jaffe, Klebanov,
    Nekrasov): discloses that the FIRST (pure-YM) submission's own formal theorem was "initially a
    bit too weak to establish that the theory constructed is Yang–Mills theory," requiring the
    committee to formulate stronger tests of their own (which the Oct 28 submission then passed),
    and that "the earlier work on which the construction rests is not properly credited" — the
    first committee-disclosed correctness/attribution defect on this claim. Releases ALL remaining
    OpenAI material (the QCD and SU(5) chiral-gauge-theory/"Standard Model completion" submissions)
    as explicitly UNASSESSED ("this release is not an endorsement"), citing unresolved community
    disagreement over the committee's embargo-before-release policy. Companion assessment/material
    PDFs at github.com/yang-mills-group/{YM,QCD,chiral}. Downloaded and read directly via
    `pdftotext` this session.
  - 2026-12-09 — https://www.quantamagazine.org/ai-comes-for-quantum-field-theory-partially-solving-yang-mills-millennium-problem-20261209/
    — Charlie Wood, Quanta Magazine (opened directly via `tvly extract` this session): a long,
    balanced, named-expert-sourced account distinct from Woit's critical tone. Kasia Rejzner
    (University of York): "These are appropriate mathematical foundations for describing the world
    ... That's what we've been missing." Antti Kupiainen (Helsinki), on the OpenAI/Anthropic
    constructions following OpenAI's Oct sigma-model solution: "I think most people believe
    [Yang-Mills] is something that will be done now." Roland Bauerschmidt (Bonn, already cited
    above): "The last few months have been pretty disruptive." Explicitly states NEITHER
    construction solves the full Millennium problem, consistent with the committee's own assessment
    — independent, more measured expert engagement with the CORE pure-YM weak-existence result,
    complementing (not contradicting) Woit's harsher read of the QCD/SM-completion add-ons.
  - 2026-12-24 — https://arxiv.org/abs/2612.40437 — Shigemi Ohta, "Boundary-value clauses,
    integrability conventions, and the finite-mass condition in a formal statement of
    four-dimensional Yang-Mills theory": independent technical scrutiny of the Lean 4 specification
    (not the construction itself) behind the Nov 2026 existence submission — studies whether the
    mass-gap half's "finite mass" requirement is actually forced by the specification's
    analytic-continuation clauses, reducing it to a boundary-value uniqueness property (BU) for
    holomorphic functions. Proves BU HOLDS for one field insertion but FAILS for two or more,
    tracing the failure to a standard formal-mathematics convention (the integral of a
    non-integrable function is defined as zero). A solo-author finding of a genuine gap in the
    formal specification's own mass-gap-adjacent machinery — independent engagement/scrutiny
    signal, not itself a correctness verdict on the submitted construction. Abstract + authors
    verified via the arXiv API this session (hep-th most-recent sweep via INSPIRE-HEP).
- notes: 2026-12-29 (daily): evidence-cap rotation — DROPPED the 2026-10-26/27 Woit "Secret Unified
  Physics Slop" post (its unique content, the first mention of the Alpöge–Sussman effort, is fully
  superseded by the concrete repository link tracked below) and the 2026-10-27 Scientific American
  "dueling proofs" piece (its named-expert quotes are corroborated/extended by the later 11-11/12
  Scientific American and 12-09 Quanta entries) to make room while adding the Ohta finite-mass-
  condition scrutiny paper, keeping the cap at 10. last_evidence advances 2026-12-09 → 2026-12-24.
- notes: DROPPED 2026-11-16 (evidence-cap rotation, oldest/least-central): the committee's
  2026-11-03 governance document (RULES AND PROCEDURES PDF) — process/conflict-of-interest detail,
  superseded now the substantive Nov 9-10 release it anticipated has landed (see evidence above).
  2026-10-27 (daily, seed creation): caught via the same Hacker News front-page story and
  openai.com publication page as the ETH-refutation trend above (one Oct 26 post announces all
  three results). Held at `seed`/`low` (domain-cadence pre-referee-landmark-EVENT precedent, same
  reasoning as the ETH trend and the original mass-disclosure seed) — but this is the MOST cautious
  entry on this ledger: there is not yet even an unrefereed preprint to point to, only a press
  release plus one skeptic's reading of it. TOP daily-chase priority going forward, ahead of even
  the BSD case: watch for (a) the actual manuscript/Lean proof becoming public, (b) clarification of
  whether the mass-gap is claimed, (c) the Gross/Jaffe/Douglas/Klebanov/Nekrasov panel's findings,
  (d) the Alpöge–Sussman effort's own status, (e) any Clay Mathematics Institute statement (this is
  their prize problem).
  - 2026-10-28 (daily): mainstream-press corroboration (Scientific American, see evidence) —
    confirms the existence-only/mass-gap-still-open scope reading already on record, adds
    Bauerschmidt's named-expert statement on the general unverifiability of Balaban's source
    papers, and CONFIRMS the Alpöge–Sussman effort is a real, ongoing, independent project (not
    merely something Woit mentioned in passing) — still no repository URL located despite a
    targeted `WebSearch` this session; remains the top standing chase item. last_evidence advances
    2026-10-26 → 2026-10-27.
  - 2026-11-03 (daily): RESOLVED a standing open item from 2026-10-28 (that session's guessed
    Scientific American URL for the companion "quantum math problem" piece 404'd) — located and
    opened the correct URL this session (see evidence above): Douglas's "major advance" assessment
    and Buckmaster's dispute of OpenAI's verification-timeline framing are new named-expert
    reactions, not previously on file. No stage/confidence change (still the most cautious entry
    on this ledger — no public manuscript or Lean proof located). Still no Alpöge–Sussman
    repository URL found this session either.
  - 2026-11-04 (daily): TWO of the five standing chase items from this trend's own creation note
    RESOLVED this session (see evidence above) — (b) the mass-gap-scope question: the shepherding
    committee's own KITP-hosted statement confirms existence-only (incl. fermion coupling), mass
    gap/confinement explicitly still open; (c) partial progress on the panel's findings: the
    committee states it is still validating the Lean formalization internally and has NOT yet
    released anything, with a plan to eventually release the Lean proof then a full assessment plus
    the 1147-page manuscript; (d) the Alpöge–Sussman repository located
    (`github.com/ethanwsussman/Yang--Mills-LLM-experiment`) — an independent, still-unverified,
    Claude-assisted from-scratch effort at QED3/YM3/YM4, continuing despite OpenAI's announcement.
    No stage/confidence change (still `seed`/`low` — no public OpenAI manuscript, Lean proof, or
    committee assessment released yet; the new primaries clarify SCOPE and STATUS of the claim, not
    its correctness). Remaining open: (a) the actual OpenAI manuscript/Lean proof becoming public,
    (e) any Clay Mathematics Institute statement. last_evidence unchanged at 2026-10-27 (no newer-
    dated primary found this session; the KITP statement and the GitHub repo's own content both
    predate or coincide with that date).
  - 2026-11-05 (daily): the committee's governance document (RULES AND PROCEDURES, see evidence)
    adds the conflict-of-interest/no-academic-credit terms the group operates under — process
    detail, not a correctness or scope update. Located but could NOT open a second, more
    substantive committee statement (dated 2026-11-03, per Woit's blog) that reportedly commits to
    releasing the Lean proof "next week" — every filename guess 404'd; chase again next session
    (try the KITP activity page's own file listing or a `tvly search` for the exact filename).
    last_evidence advances 2026-10-27 → 2026-11-03 (the governance doc's own date). No stage/
    confidence change — still no public manuscript, Lean proof, or committee assessment.
  - 2026-11-16 (daily): THE STANDING TOP-PRIORITY CHASE ITEM RESOLVED — the Lean proof and the
    committee's own assessment were released Nov 9-10 (see the `assessment-1.pdf` evidence line,
    read directly via `pdftotext` this session) and corroborated by Woit's critical Nov 11 post and
    Scientific American's Nov 11/12 piece (both opened this session). Precise scope now
    primary-sourced rather than inferred: EXISTENCE is established only in the WEAK
    (subsequential-limit/compactness) sense, which the Jaffe–Witten problem statement itself
    explicitly excludes as a solution to the Millennium Problem's existence part (quoted verbatim
    in the Woit evidence line) — so this is a genuine, committee-endorsed advance, but is NOT a
    resolution of the Millennium Problem as traditionally framed, and the mass gap/uniqueness
    remain explicitly unproved by the committee's own words. A hexagonmath third-party compilation
    of the same Oct 28 submission (2611.00492, EXTREME caution, opened this session) independently
    states the same "not proved" list. CONFIDENCE RAISED low→medium: ≥2 independent authoritative
    sources (the committee's own primary assessment document + Scientific American's named-quote
    corroboration + Woit's informed critical reading, all converging on the identical scope) now
    corroborate on a concrete, inspectable artifact (the Lean repo + assessment PDF), satisfying the
    daily routine's confidence-bump bar — still `seed` (not escalated to `emerging`/`accelerating`:
    this remains one claim's unfolding vetting story, not a multi-group direction). Evidence-cap
    rotation: dropped the now-superseded 2026-11-03 governance/procedures PDF line (see notes
    above) to make room within the 10-item cap. Remaining open: Hairer's and Armstrong's
    independent human write-ups (github.com/hairer/humanise-yang-mills,
    github.com/scottnarmstrong/yang-mills-informalization) not yet independently opened; any Clay
    Mathematics Institute statement; the Alpöge–Sussman effort's reaction to this release.
  - 2026-11-17 (daily): a Part I "conditional mass-gap theorem" compilation surfaced on hexagonmath
    (see evidence above) — explicitly conditional on a registered assumption package, so this
    REFINES rather than reverses last session's scope finding (mass gap still not proved
    unconditionally). No stage/confidence change (`seed`/`medium`). last_evidence advances
    2026-11-15 → 2026-11-17.
  - 2026-11-27 (daily): MAJOR VETTING-PROCESS UPDATE — the shepherding committee's 4th statement
    (Nov 25, see evidence) discloses a concrete defect found and fixed in the FIRST (pure-YM)
    submission's formal theorem (too weak to establish the theorem proved was Yang–Mills theory,
    until the committee demanded stronger tests) and a crediting problem with the construction's
    prior-art attribution — the first committee-disclosed correctness issue on this claim. The
    committee also released the QCD and SU(5) chiral-gauge-theory ("Standard Model completion")
    submissions as explicitly UNASSESSED, citing unresolved controversy over their embargo-before-
    release policy. Peter Woit's same-day post ("The Shepherds Release the Flock," opened directly
    this session) calls the Standard-Model-completion claim "simply fraudulent" — the SU(5)
    construction has no Higgs field and nothing on electroweak/GUT symmetry breaking, so "it
    definitely has nothing to do with the Standard Model"; he finds the QCD material shows none of
    the physics (confinement, baryon/pion spectrum) one would expect either. His companion post
    ("Getting Access," Nov 18, also opened directly this session — closing a 2-session-old flagged
    item) reports a secretive "Alignment Institute for Fundamental Science" has formed among US
    QG/QFT theorists with privileged frontier-lab access, now with its own name/website per a
    same-post update. last_evidence advances 2026-11-17 → 2026-11-25. No stage/confidence change
    (`seed`/`medium`) — this sharpens the hype-skepticism caveat on the SM-completion and QCD
    sub-claims specifically (now expert-disputed, not merely unassessed), while the pure-YM
    weak-existence result itself stands, now committee-stress-tested. Chase next session: any
    community reaction once the newly-released QCD/chiral assessment PDFs are read in full (only
    Woit's summary was read this session).
  - 2026-12-14 (daily): a BALANCING independent-expert source added — Quanta Magazine's Dec 9
    feature (Charlie Wood, see evidence above), with on-record quotes from Kasia Rejzner, Antti
    Kupiainen, and Roland Bauerschmidt, gives a more measured take on the core pure-YM result than
    Woit's "publicity stunt"/"fraudulent" framing — both now on file, letting a reader weigh the
    full range of informed opinion. Evidence-cap rotation: DROPPED the 2026-11-15 Zeng Chunping
    (hexagonmath) compilation, superseded by this same author's own 2026-11-17 revision
    (2611.00543v1, still evidenced above). last_evidence advances 2026-11-25 → 2026-12-09 (Quanta's
    publication date). No stage/confidence change — the vetting picture remains "pure-YM
    weak-existence stress-tested and standing; QCD/chiral Standard-Model-completion claims
    expert-disputed and effectively discredited by the committee's own 'highly incomplete'
    assessments plus Woit's direct rebuttal."

### Resolution of the Erdős–Nicolas–Sárközy conjecture (admissible-set counting)
- stage: seed | confidence: medium | first_seen: 2026-10-27 | last_evidence: 2026-11-19
- what: axis-1 DOMAIN-CADENCE LANDMARK: Erdős, Nicolas, and Sárközy (1991) conjectured that
  $\log a(N)\asymp\sqrt N$, where $a(N)$ counts "admissible" subsets of $\{1,\dots,N\}$ (any two
  subsets with equal sum have equal cardinality) — a 35-year-old named Erdős problem in additive
  combinatorics. Wang and Yang prove matching absolute-constant upper and lower bounds, resolving
  it. Ordinary (non-AI) human mathematics.
- evidence:
  - 2026-10-25 (v1) — https://arxiv.org/abs/2610.34372 — Guoqing Wang, Wenkai Yang, "Counting
    Admissible Sets of Integers: A Proof of the Erdős–Nicolas–Sárközy Conjecture." Abstract +
    authors verified via arXiv API this session (W46 version-history spot-check: silently revised
    to v2, updated 2026-11-08 — same title/authors, no new group; last_evidence advances
    accordingly; W47 version-history spot-check: a further silent revision to v3, updated
    2026-11-19 — same title/authors, no new group; last_evidence advances accordingly).
- notes: 2026-10-27 (daily, seed creation): caught in today's math category-rotation batch
  (keyword triage). Confidence `medium` (unrefereed preprint, standard caution). Watch for
  referee/community engagement.
  - 2026-W46 recalibration (Amendment I version-history spot-check): silent v2 found (above);
    last_evidence 2026-10-25 → 2026-11-08. No new group, no referee/vetting outcome. Confidence
    held medium.
  - 2026-W47 recalibration (Amendment I version-history spot-check): a further silent revision to
    v3, updated 2026-11-19 (above); last_evidence 2026-11-08 → 2026-11-19. No new group, no
    referee/vetting outcome. Confidence held medium.

### Complete Lean formalization of the Classification of Finite Simple Groups (CFSG, "the Enormous Theorem") — AxiomMath
- stage: seed | confidence: low | first_seen: 2026-10-28 | last_evidence: 2026-11-16
- what: axis-5 DOMAIN-CADENCE LANDMARK at the largest magnitude this ledger has tracked for
  formalized mathematics. AxiomMath — a new, previously untracked AI-mathematics organization
  (PI Letong Hong; core contributors Dean Cureton, Vasily Ilin, Bhavik Mehta, Niels Voss) —
  states it has produced the first complete machine-checked Lean 4 proof of the Classification
  of Finite Simple Groups: every finite simple group is cyclic of prime order, alternating
  ($n\ge5$), one of 16 infinite families of Lie type, or one of the 26 (27 counting the Tits
  group) sporadic groups. The original ("first-generation") proof, assembled across roughly
  500 papers/books by ~100 mathematicians over decades under Gorenstein's organizing project,
  had never been independently machine-checked end-to-end; the field has lived with persistent
  doubts about its sheer length and dispersal (the historical 600-page unpublished quasithin
  manuscript gap is the most famous close call). AxiomMath's agent-swarm effort (24 days,
  ~43.1M lines of Lean, reportedly the largest open-source Lean project by volume) reports 34
  "noteworthy deviations" from the published record — mostly typos/table errors — the most
  substantial being a genuine gap in John Walter's 1986 proof of the Unbalanced Group Theorem
  (the agents found counterexamples to a closure assertion the published proof relied on);
  AxiomMath replaced the broken step with a new argument built on Solomon's 1976 work, in
  consultation with CFSG's own leading living authorities, Richard Lyons and Ronald Solomon
  (co-authors of the standard ongoing CFSG-revision project). EXTREME hype-skepticism caution —
  a wholly new, self-published organization with no independent outside verification, of
  either the 43.1M-line Lean build or the mathematics, as of this session; the Hacker News
  discussion (192 points) raises the standard "how do we know the formalization itself has no
  errors" question with no resolution offered. Track the vetting OUTCOME — whether Lyons/
  Solomon or any independent group confirms the build and the UGT replacement — not the claim
  itself.
- evidence:
  - 2026-10-27 (HN submission date; the site itself shows no explicit publication date) —
    https://cfsg.axiommath.ai/ — AxiomMath's interactive CFSG proof-map page: states the full
    first-generation classification, ~43.1M lines of Lean, "every logical step checked by
    Lean's kernel," code at `github.com/AxiomMath/CFSG`. Opened directly via `WebFetch` this
    session.
  - 2026-10-26 — https://axiommath.ai/research/the-enormous-theorem-formalized/ — AxiomMath's
    own announcement post: the 24-day/43.1M-line effort, the 34 deviations, the Unbalanced
    Group Theorem gap and its Solomon-1976-based replacement (new Theorem 2.3, later shortened
    via Remark 9.5), and consultation with Richard Lyons and Ronald Solomon. Opened directly
    via `WebFetch` this session.
  - 2026-10-27 (hexagonmath feed timestamp) — https://hexagonmath.org/2610.00575 — "The
    Unbalanced Group Theorem," the accompanying paper presenting the replacement argument.
    Opened directly via `curl` this session (title confirmed live).
  - 2026-11-16 — https://axiommath.ai/research/beyond-the-classification-what-the-cfsg-corpus-unlocks/
    — AxiomMath, "Beyond the Classification: What the CFSG Corpus Unlocks": reports 30 further
    published results formalized in Lean using the CFSG corpus (but not depending on the
    classification itself), including the Hall–Paige conjecture (all 26 sporadic groups), a
    remark of Serre on orders of Lie-type groups, a claim from Galois's 1832 letter, Nagao's 1966
    theorem, Baddeley's 1993 result, and a spectral characterization of the Tutte 12-cage; cites
    external papers (mostly DOI, one arXiv id: 1811.12671, Bray et al. 2020) and notes the
    Hall–Paige formalization still takes some corpus results as explicit inputs. No independent
    third-party verification reported. Opened directly via `WebFetch` this session.
- notes: 2026-11-19 (daily): first evidence of the CFSG corpus being used for DOWNSTREAM
  formalization (a vetting-relevant signal — a usable, extensible corpus is harder to fake
  convincingly than an isolated claim — though still self-reported, no outside confirmation).
  Confidence held `low` (unchanged).
- notes: 2026-10-28 (daily, seed creation): caught via the Hacker News front page (192 points,
  52 comments, "Classification of Finite Simple Groups Formalized in Lean") — the standout
  catch of the day. `axiommath.ai` staged as a new discovered-source candidate in SOURCES.md
  (first sighting, 2026-10-28). `github.com/AxiomMath/CFSG` 403'd under this session's GitHub
  proxy-scoping — not independently opened; re-attempt via `tvly extract` next session. Watch
  for (top daily-chase priority): any statement FROM Richard Lyons or Ronald Solomon themselves
  (as opposed to AxiomMath's own account of consulting them); any independent rebuild/
  verification attempt of the Lean codebase; commentary from the formal-math/group-theory
  community (Kevin Buzzard, Thomas Hales, the Lean Zulip, group-theory blogs) once the story
  reaches the usual digest lane — none of Tao/Woit/Kalai/Gowers/Baez had posted on this as of
  this session (the story is hours old at run time).

### Kaplansky's group-ring conjectures fail in positive characteristic (torsion-free hyperbolic groups)
- stage: seed | confidence: low | first_seen: 2026-11-04 | last_evidence: 2026-11-04
- what: axis-1 DOMAIN-CADENCE LANDMARK, caught in today's math full-category arXiv sweep
  (math.GR/RA). Kaplansky's four group-ring conjectures (zero-divisor, idempotent, unit,
  and the related soficity/surjunctivity questions) are textbook-famous open problems since
  the 1940s/1950s on whether group algebras of torsion-free groups can be "pathological." This
  paper shows ALL FOUR fail in positive characteristic for torsion-free word-hyperbolic groups:
  for every prime $p$ there is a finitely presented, torsion-free, word-hyperbolic group $G$
  (finite 2-dim classifying space) with $a,b\in\mathbb F_p[G]$, $ab=1\ne ba$ — a non-trivial
  idempotent, zero divisor and unit over every field of characteristic $p$, and $G$ is neither
  sofic nor surjunctive.
- evidence:
  - 2026-11-03 (v1) — https://arxiv.org/abs/2611.04599 — Nidhal Mghirbi, Seth Douglas,
    "Kaplansky's conjectures fail for torsion-free hyperbolic groups in positive characteristic":
    for $p=2$ the group $G$ and elements $a,b$ come "from OpenAI's random construction" (an
    AI-watch-lane connection — the counterexample seed itself is AI-generated; tracked for the
    mathematical RESULT, not the AI method). Abstract + authors verified via arXiv API this
    session.
- notes: 2026-11-04 (daily, seed creation): unrefereed arXiv preprint — PROVISIONAL under the
  hype-skepticism rule pending independent engagement, though Kaplansky's conjectures are
  famous enough that expert reaction should surface quickly if there is a gap. Watch for
  independent verification and any commentary from group-ring-theory specialists.

### Every classifiable simple C*-algebra has a C*-diagonal (completing the Elliott classification programme's diagonal question)
- stage: seed | confidence: low | first_seen: 2026-11-04 | last_evidence: 2026-11-04
- what: axis-1 DOMAIN-CADENCE LANDMARK (math.OA), caught in today's math full-category sweep.
  Combined with Xin Li's prior construction in the stably-finite setting, this paper constructs
  C*-diagonals in all UCT Kirchberg algebras, completing the proof that EVERY classifiable
  simple C*-algebra (in the sense of the Elliott classification programme) admits a C*-diagonal
  — every UCT Kirchberg algebra in fact admits an untwisted principal étale groupoid model with
  a finite-dimensional unit space.
- evidence:
  - 2026-11-03 (v1) — https://arxiv.org/abs/2611.04648 — Samuel Evington, Philipp Sibbel, "Every
    classifiable simple C*-algebra has a C*-diagonal." Abstract + authors verified via arXiv API
    this session.
  - 2026-11-11 (v1) — https://arxiv.org/abs/2611.16079 — Nikolay A. Ivanov, Ali I. Raad, "Every
    classifiable stably finite $C^*$-algebra has an untwisted étale groupoid model": shows every
    classifiable STABLY FINITE C*-algebra is isomorphic to the C*-algebra of a second-countable,
    locally compact Hausdorff, principal étale groupoid (equivalently has a C*-diagonal with
    trivial Weyl twist). Combined with Evington–Sibbel's UCT-Kirchberg result above, this
    completes untwisted principal groupoid models for EVERY classifiable C*-algebra (purely
    infinite and stably finite cases together). Abstract + authors verified via arXiv abstract
    page this session.
- notes: 2026-11-04 (daily, seed creation): unrefereed arXiv preprint, PROVISIONAL pending
  referee/community engagement; a program-completing result within a well-established
  classification research program (Elliott programme), so the claim is well-specified against
  known prior work (Xin Li's stably-finite construction) rather than an isolated surprise. Watch
  for operator-algebra community reaction.
  - 2026-11-17 (daily): caught via today's math.OA listing scan — the stably-finite companion to
    this trend's UCT-Kirchberg result (see evidence above), together closing the full classification
    programme's groupoid/diagonal question. No stage change; confidence held `low` (still no
    outside community reaction found). last_evidence advances 2026-11-04 → 2026-11-11.

### Progress toward the abc conjecture: a weak form proved via adelic intersection theory (Soulé)
- stage: seed | confidence: low | first_seen: 2026-11-04 | last_evidence: 2026-11-04
- what: axis-1 EXTRAORDINARY-CLAIM caution (same tier as the quasi-RH/Yang-Mills entries): the
  abc conjecture is one of the most famous open problems in number theory (Masser-Oesterlé
  1985), with a long, unresolved, and highly controversial prior claimed-proof saga
  (Mochizuki's IUT). A single, highly credible author (Christophe Soulé, IHES) now proves a
  WEAK FORM of the abc conjecture, plus a conjecture of Vojta for curves of genus two, via
  adelic intersection theory, following a method "envisioned by Parshin and Moret-Bailly." This
  is explicitly PARTIAL progress, NOT a full resolution of the abc conjecture itself — seeded
  here (rather than queued) given the conjecture's outsized significance to the field; any
  movement on it merits standing-watch treatment.
- evidence:
  - 2026-11-03 (v1) — https://arxiv.org/abs/2611.05217 — Christophe Soulé, "On the abc
    conjecture." Abstract + author verified via arXiv API this session.
  - 2026-11-12 — https://hexagonmath.org/2611.00330v1 — Zeng Chunping, "Explicit Weak abc
    Inequalities and the Discrete Obstruction to Full abc in the DIC Framework": an independent
    technical audit of Soulé's preprint, opened and read via the hexagonmath `/rss/all` feed
    this session. Finds that full abc is unattainable inside Soulé's audited construction for
    nine independent reasons, NONE depending on the truth of Soulé's Theorem A itself — i.e. the
    construction is structurally capped at a polynomial-type weak bound and cannot be
    bootstrapped to the full conjecture, regardless of whether Theorem A holds.
- notes: 2026-11-04 (daily, seed creation): EXTREME caution — single-author, unrefereed arXiv
  preprint on one of number theory's most famous and most hype-sensitive open problems; Soulé's
  standing (IHES, a highly credible algebraic/arithmetic geometer) lends weight, but "weak form"
  means this is explicitly NOT a full resolution. Flag "unrefereed preprint — partial claim."
  Watch for: expert commentary (this will likely surface quickly given the conjecture's profile),
  and clarification of exactly how "weak" the proved form is relative to the full conjecture.
  2026-11-12 (daily, vetting-status update): an independent hexagonmath audit (Zeng Chunping)
  confirms the "weak form only" framing from the inside — it finds Soulé's method structurally
  cannot reach the full conjecture (not a flaw found in Theorem A, but a limits-of-the-method
  result). Stage/confidence unchanged (still `seed`/`low`): this clarifies rather than
  strengthens or weakens the existing claim. EXTREME caution applies equally to this audit
  itself (also unrefereed, single-author).

### An elementary proof of the Binary Goldbach Conjecture (unrefereed preprint — claim)
- stage: seed | confidence: low | first_seen: 2026-11-09 | last_evidence: 2026-11-21
- what: axis-1 EXTRAORDINARY-CLAIM. The binary Goldbach conjecture (every even integer greater
  than 4 is the sum of two odd primes) is one of the oldest and most famous open problems in
  number theory. Qazaqzeh and Rawashdeh claim a proof by showing the count of ordered Goldbach
  pairs summing to $2n$ is $\Omega(n/\ln^2 n)$ (hence always $\ge1$), and apply the same method to
  re-derive the ternary Goldbach conjecture (already proved by Helfgott et al.). Two-author,
  ordinary (non-AI) human mathematics, brand-new (zero days old this session), no referee or
  community engagement yet. Per the hard-rule hype-skepticism clause this is flagged "unrefereed
  preprint — claim," PROVISIONAL until independent vetting — a claim of this magnitude on a
  problem this old warrants extreme caution; track the vetting outcome, do not adjudicate the
  mathematics. VETTING OUTCOME (2026-W48): the authors' own v2 revision self-reports flaws — see
  notes.
- evidence:
  - 2026-11-06 (v1; W48 version-history spot-check: silently revised to v2, updated 2026-11-21) —
    https://arxiv.org/abs/2611.09007 — Qazaqzeh, Rawashdeh, "An Elementary Proof of the Binary
    Goldbach Conjecture." Abstract + authors verified via arXiv API this session.
- notes: 2026-11-09 (daily, seed creation): caught via today's math-category arXiv API sweep
  (math.NT). Confidence `low` (single brand-new preprint, extraordinary claim on a 280-year-old
  conjecture, zero corroboration). Watch for number-theory community response/rebuttal — a claim
  this size on a problem this famous typically draws fast expert commentary either way.
  - 2026-W48 recalibration (Amendment I version-history spot-check): a SELF-REPORTED VETTING
    OUTCOME — v2 (2026-11-21) carries the authors' own arXiv comment, "A couple of flaws have been
    identified, and we hope they can be fixed in the near future." The v2 abstract's own stated
    bound also now reads as an upper bound ($\mathcal{O}(n/\ln^2 n)$) rather than the lower bound
    ($\Omega(\cdot)$) the `what` field above describes from v1 — a lower bound is what the proof
    needs to show the pair-count is $\ge1$; an upper bound alone cannot establish existence,
    consistent with the authors' own flaw admission (not independently re-derived or adjudicated
    by this radar either way; flagged here as the exact "gaps found in review" self-correction the
    hard rules' hype-skepticism clause anticipates, same class as OpenAI's self-reported Hodge-
    conjecture withdrawal). last_evidence advances 2026-11-06 → 2026-11-21. HELD at `seed`/`low`
    (confidence already at the floor); watch for a v3 fix or a formal withdrawal.

### A proof of the Aaronson-Ambainis conjecture (quantum query complexity)
- stage: seed | confidence: medium | first_seen: 2026-11-09 | last_evidence: 2026-11-06
- what: axis-4 DOMAIN-CADENCE LANDMARK (quantum foundations/complexity of quantum systems — the
  SCIENCE side, not a QC-technology result). Aaronson and Ambainis (2008) conjectured every
  bounded low-degree polynomial on the discrete cube has an influential variable, which would
  imply every $T$-query quantum algorithm's acceptance probability is approximable on most inputs
  by a classical $\mathrm{poly}(T)$-query algorithm. David Turturean proves the conjecture
  (elementary proof, degree-$d$ bound $c\,\mathrm{Var}(f)^{5/2}/d^6$), confirming that
  superpolynomial quantum query speedups require input structure (a promise). Single author,
  ordinary human mathematics; standard unrefereed-preprint caution.
- evidence:
  - 2026-11-06 (v1) — https://arxiv.org/abs/2611.09773 — David Turturean, "A proof of the
    Aaronson-Ambainis conjecture." Abstract + author verified via arXiv API this session.
- notes: 2026-11-09 (daily, seed creation): caught via today's physics-category arXiv API sweep
  (cs.CC, cross-listed quant-ph-adjacent). Confidence `medium` (single author, brand-new, no
  corroboration yet — but a well-known, long-standing (2008) named conjecture in quantum
  complexity theory, a frequently-cited open problem in the field).

### Complete Lean formalization of Faltings' Theorem (Mordell Conjecture) — AxiomMath
- stage: seed | confidence: low | first_seen: 2026-11-13 | last_evidence: 2026-11-12
- what: axis-5 WATCH + axis-1 formalization landmark, EXTREME caution tier (same as the
  already-tracked CFSG-in-Lean and Weil-conjectures-in-Lean claims from the same organization —
  no outside verification of AxiomMath's claims exists yet). Faltings' Theorem (the 1983 proof of
  the Mordell Conjecture: a curve of genus ≥2 over ℚ has only finitely many rational points) is
  one of the deepest results in arithmetic geometry. AxiomMath claims a complete Lean
  formalization, reusing components from its own prior Stacks Project formalization.
- evidence:
  - 2026-11-12 — https://axiommath.ai/research/faltings-theorem-formalized — AxiomMath blog
    announcement; names the companion repository `github.com/AxiomMath/Mordell`. Opened and read
    directly via `curl` this session.
- notes: 2026-11-13 (daily, seed creation): caught via today's axiommath.ai/research/ sweep.
  Confidence `low` (not `medium`): unlike the CFSG/Weil claims, this session could not reach
  `github.com/AxiomMath/Mordell` directly (GitHub proxy-scoping) to confirm a `sorry`-free/
  kernel-checked status — the blog post itself does not state one (no "sorry"/"kernel"/"Mathlib"
  mention found in the page text this session). Watch for: direct repo verification (via `tvly
  extract` next session), any outside review, and whether this is held to the same CFSG-style
  "peer-review before being merged into mathlib" standard.

### Complete Lean formalization of the Weil Conjectures (AxiomMath)
- stage: seed | confidence: low | first_seen: 2026-11-09 | last_evidence: 2026-11-30
- what: axis-5 LANDMARK formalization (EXTREME caution tier — same brand-new org as the
  already-tracked CFSG-in-Lean claim, no outside verification yet). AxiomMath (lead Tony Yue Yu;
  contributors incl. Kenny Lau, Jannis Limperg, Ken Ono) reports a complete, sorry-free Lean
  formalization of the four classical Weil conjectures (Deligne's 1974 theorem, building on
  Dwork/Grothendieck/Artin-Verdier machinery): rationality of the zeta function, the functional
  equation, the topological (Betti-number) comparison, and the Riemann-hypothesis-analogue bound
  on Frobenius eigenvalues — proved via Laumon's Fourier-transform route rather than reproducing
  Deligne's original argument, reusing AxiomMath's own prior Stacks Project Lean formalization
  (already on `study_shelf`), with no axioms beyond Lean's standard logical foundations per the
  org's own description. A formal proof of the Ramanujan tau bound is explicitly NOT included.
  No arXiv manuscript; the only artifact is the GitHub repository itself.
- evidence:
  - 2026-11-06 — https://github.com/AxiomMath/Weil/tree/27cdb2049be62ee2911429b47f54774078450e32
    — AxiomMath/Weil repository, pinned revision. Blog announcement
    https://axiommath.ai/research/the-weil-conjectures-formalized-in-lean/ (dated 2026-11-06,
    "repository scope and review status checked November 5, 2026") opened directly via `WebFetch`
    this session.
  - 2026-11-30 — https://axiommath.ai/research/ramanujan-tau-function/ — AxiomMath, fills exactly
    the gap flagged above: a dedicated Lean formalization of the Ramanujan-Petersson bound
    ($|a(p)|\le2p^{(k-1)/2}$ for normalized Hecke eigenforms, Deligne's theorem), extended to every
    integer weight $k\ge2$, every level, and every character — companion repository
    `github.com/AxiomMath/RamanujanPetersson`. Opened directly via `WebFetch` this session
    (axiommath.ai/research/blog routine sweep).
- notes: 2026-11-09 (daily, seed creation): caught via today's axiommath.ai/research/ sweep.
  Confidence `low` (same EXTREME-caution tier as the org's CFSG-in-Lean claim: brand-new org, no
  independent Lean/mathlib-community review of the repository yet, no arXiv write-up). Watch for:
  Lean/mathlib-community commentary on the repository (Kenny Lau's involvement as a contributor is
  a point in favor of technical credibility but not itself independent verification); whether the
  repo's claimed sorry-free status holds up under outside inspection.
- notes: 2026-12-04 (daily): the previously-flagged gap (no formal proof of the Ramanujan tau
  bound) is now closed by AxiomMath's own follow-on formalization (above) — last_evidence advances
  2026-11-06 → 2026-11-30. Still no independent Lean/mathlib-community review located for either
  artifact; confidence held `low`.

### Disproof of Guralnick's conjecture (unbounded cohomology of finite simple groups)
- stage: seed | confidence: medium | first_seen: 2026-11-10 | last_evidence: 2026-11-17
- what: axis-1 DOMAIN-CADENCE LANDMARK (representation theory / finite group cohomology). Bowman,
  de la Fuente, Libedinsky and Plaza show that, in every fixed positive degree, the cohomology of
  finite simple groups, algebraic groups and quantum groups (coefficients in simple modules) can
  have arbitrarily large dimension — disproving Guralnick's conjecture, which predicted a uniform
  bound. Four-author, ordinary human mathematics; standard unrefereed-preprint caution.
- evidence:
  - 2026-11-08 (v1, revised 2026-11-17 v2) — https://arxiv.org/abs/2611.11677 — Bowman, de la
    Fuente, Libedinsky, Plaza, "The cohomology of finite simple groups is unbounded." Abstract +
    authors verified via direct arXiv `/abs/` fetch this session (W47 version-history spot-check:
    silently revised to v2, updated 2026-11-17 — same authors/result, no new group; last_evidence
    advances accordingly).
- notes: 2026-11-10 (daily, seed creation): caught via today's math-category arXiv batch
  (math.GR, title-triage). Confidence `medium` (brand-new, no corroboration yet).
  - 2026-W47 recalibration (Amendment I version-history spot-check): silent v2 found (above);
    last_evidence 2026-11-08 → 2026-11-17. No referee/vetting outcome, no independent group yet.
    Confidence held medium.

### Proof of Gromov's conjecture on nilpotent groups (integrable measure equivalence)
- stage: seed | confidence: medium | first_seen: 2026-11-10 | last_evidence: 2026-11-09
- what: axis-1 DOMAIN-CADENCE LANDMARK (geometric group theory). Kajal Das proves Gromov's
  well-known conjecture that quasi-isometric infinite finitely-generated torsion-free nilpotent
  groups have isomorphic Mal'cev completions (as Lie groups), via the stronger statement for
  integrable measure equivalence, combined with Shalom's theorem to give a three-way equivalence
  (quasi-isometry ⟺ integrable measure equivalence ⟺ isomorphic Mal'cev completions). Single
  author, ordinary human mathematics; standard unrefereed-preprint caution.
- evidence:
  - 2026-11-09 (v1) — https://arxiv.org/abs/2611.12009 — Das, "Integrable Measure Equivalence and
    Gromov's conjecture on nilpotent groups." Abstract + author verified via direct arXiv `/abs/`
    fetch this session.
- notes: 2026-11-10 (daily, seed creation): caught via today's math-category arXiv batch
  (math.GR, title-triage — "Gromov's conjecture" keyword). Confidence `medium` (single author,
  brand-new, no corroboration yet).

### Resolution of the Δ-primitive-squares conjecture (Erdős–Rosenfeld factor-difference sets)
- stage: seed | confidence: medium | first_seen: 2026-11-10 | last_evidence: 2026-11-08
- what: axis-1 DOMAIN-CADENCE LANDMARK (combinatorial number theory). Golfieri and Schvöllner prove
  that the set of natural numbers with the "$\Delta$ property" (related to the Erdős–Rosenfeld
  factor-difference set being non-sum-free) contains infinitely many $\Delta$-primitive perfect
  squares, as conjectured — and show these squares can avoid any prescribed finite set of primes
  other than 3. Two-author, ordinary human mathematics; standard unrefereed-preprint caution.
- evidence:
  - 2026-11-08 (v1) — https://arxiv.org/abs/2611.11574 — Golfieri, Schvöllner, "On the
    $\Delta$-primitive squares conjecture." Abstract + authors verified via direct arXiv `/abs/`
    fetch this session.
- notes: 2026-11-10 (daily, seed creation): caught via today's math-category arXiv batch
  (math.NT, title-triage — named-conjecture keyword). Confidence `medium` (brand-new, no
  corroboration yet).

### Resolution of the Falconer distance conjecture in all dimensions (OpenAI internal model; independent human exposition)
- stage: seed | confidence: low | first_seen: 2026-11-11 | last_evidence: 2026-11-10
- what: axis-1 DOMAIN-CADENCE LANDMARK + axis-5 AI-WATCH-LANE (track the result, not the method).
  Falconer's distance conjecture (Kenneth Falconer, 1985) — that a compact set $E\subset\mathbb R^d$
  with Hausdorff dimension greater than $d/2$ determines a set of Euclidean distances of positive
  Lebesgue measure — is a central, long-open problem in geometric measure theory (it is part of the
  body of work cited for Hong Wang's 2026 Fields Medal, already on this ledger). Result #073 of
  OpenAI's already-tracked mass mathematical-results disclosure (github.com/openai/math, internally
  dated 2026-09-23, publicly released 2026-10-06) claims a full proof in every integer dimension
  $d\ge2$. Today's new primary is an INDEPENDENT human exposition: five mathematicians (Kotaro
  Inami, Jianbin Li, Yudong Liang, Bochen Liu, Francisco Romero Acosta) post an arXiv preprint
  presenting the proof "in our own words... designed for graduate-level readers" — the same
  human-engagement pattern as the already-tracked Erdős unit-distance disproof (Alon et al.'s
  "Remarks on..."), though with fewer/less senior authors and no explicit correctness-verification
  claim (they say they "catch the main idea," not that every step was checked). HEAVIEST
  hype-skepticism caution: the original proof is wholly AI-generated and UNREFEREED; the repo's own
  Lean artifact (`lean/ComparatorChallenges/FalconerAllDimensions.lean`) is a target STATEMENT
  only, with a `sorry` in place of the proof — opened and confirmed directly this session, not
  merely claimed.
- evidence:
  - 2026-10-07 (repo commit date; internally dated 2026-09-23) — https://github.com/openai/math/blob/main/preprints/The-Falconer-distance-conjecture-in-all-dimensions-September-23-2026/paper.pdf
    — OpenAI's own manuscript, result #073 of the mass-disclosure corpus; `CONTENTS.md` entry and
    the Lean comparator stub (`sorry`-containing) opened directly via `raw.githubusercontent.com`
    this session.
  - 2026-11-10 (v1) — https://arxiv.org/abs/2611.13789 — Inami, Li, Liang, Liu, Romero Acosta, "On
    the proof of Falconer distance conjecture": independent human exposition of the OpenAI proof;
    abstract + authors verified via the arXiv API this session.
- notes: 2026-11-11 (daily, seed creation): caught via today's math.CA arXiv title-triage ("proof
  of... conjecture" keyword); chased to the OpenAI mass-disclosure corpus via `tvly search`
  (confirmed the Sept 23 2026 manuscript, result #073) and verified the GitHub artifacts directly.
  Cross-references the already-seeded "OpenAI's mass mathematical-results disclosure" trend (same
  corpus) — this is item #073 of that corpus, now given its own dedicated trend given the problem's
  standalone fame and a fresh independent-exposition primary, mirroring how the quasi-Riemann-
  Hypothesis and Yang–Mills items from the same corpus each got dedicated trends. Confidence held
  at `low` (not `medium`): the human exposition does not claim to have verified correctness, and
  the Lean artifact is an unproved target statement. Watch for: a completed (`sorry`-free) Lean
  formalization; independent commentary from geometric-measure-theory specialists (Iosevich, Guth,
  Wang, Keleti).

### Resolution of Smale's mean value conjecture (1981) — $\sup_d K(d)=4$ (hexagonmath, AI-assisted, unrefereed preprint — claim)
- stage: seed | confidence: low | first_seen: 2026-11-11 | last_evidence: 2026-11-30
- what: axis-1 DOMAIN-CADENCE LANDMARK + axis-5 AI-WATCH. Smale's mean value conjecture (Steve
  Smale, 1981) asked whether his proven bound $K(d)\le4$ (relating a polynomial's value at a point
  to its value at a critical point) could be sharpened to $K=1$; Jatar–Ng already disproved "K=1
  suffices" earlier in 2026 ($K^*>1$). A new hexagonmath.org preprint by a single contributor
  (Dave Goel) now claims to settle the REMAINING open question — the exact value of Smale's mean
  value constant $\sup_d K(d)$ — proving it equals 4 (the trivial upper bound itself, not attained
  for any finite $d$), combining "a reduction due to Jatar and Ng" with an explicit construction,
  and states the result "has also been formalized in the Lean 4 proof assistant" (not independently
  located/opened this session). HEAVIEST hype-skepticism caution: hexagonmath's own provenance tag
  for this submission reads "a mix of human-written and AI-generated text... Human understanding:
  some parts" — a self-admission of PARTIAL human understanding of its own submission, the most
  explicit uncertainty flag this ledger has logged on a claimed full resolution; single
  contributor, no independent review.
- evidence:
  - 2026-11-11 (v1) — https://hexagonmath.org/2611.00282v1 — Dave Goel, "Smale's mean value
    constant (1981) equals 4": abstract + provenance tag ("mix of human-written and AI-generated
    text... Human understanding: some parts") opened directly via `curl`/page fetch this session.
  - 2026-11-11 (v1, superseded by the above, same day) — https://hexagonmath.org/2611.00306v1 —
    same author, "Smale's mean value constant (1981) exceeds 1.1559...": the immediately-preceding
    partial bound, kept as a record of the claim's same-day progression.
  - 2026-11-30 — https://hexagonmath.org/2611.01296v1 — Ivan Besevic, "A Machine-Certified
    Degree-1,109 Counterexample to Smale's Mean Value Conjecture...": a NEW, independent
    contributor (not Dave Goel) sets a new lowest-degree record (1,109, down 9.9% from the prior
    degree-1,231 record) for explicit counterexamples to the separate "$K\le1$" form of the
    conjecture, exactly machine-certified (zero floating-point assumptions, independently
    cross-checked in 600-digit arithmetic). Abstract + author verified via direct page fetch this
    session.
- notes: 2026-11-11 (daily, seed creation): caught via today's hexagonmath.org `/rss/all` feed
  sweep (title-triage — named constant/conjecture). Confidence `low` given the self-disclosed
  partial human understanding, single contributor, unrefereed, no-peer-review venue. Watch for: the
  Lean formalization artifact itself (not located this session — check the submission's own source
  files next run); any response from complex-analysis specialists.
  - 2026-11-30 (daily): a second, independent contributor is now active on this exact problem
    (explicit-counterexample degree records to the "$K\le1$" sub-question), continuing a
    record-improving sequence rather than a single abandoned claim — evidence appended
    (cap 3/10), last_evidence advanced. Stage/confidence unchanged (`seed`/`low` — still no outside
    expert engagement on the MAIN claim, $\sup_d K(d)=4$).

### Disproof of the Erdős–Mahler conjecture (1939) on irrationality-exponent continued fractions (Marques)
- stage: seed | confidence: medium | first_seen: 2026-11-11 | last_evidence: 2026-11-10
- what: axis-1 DOMAIN-CADENCE LANDMARK, human-authored (no AI involvement disclosed). A 1939
  conjecture of Erdős and Mahler is disproved: for every real $τ\ge4$, Diego Marques constructs a
  Cantor set of numbers of irrationality exponent $τ$, each having infinitely many regular
  continued-fraction convergents of the restricted form $2^a/3^b$ — a case the 87-year-old
  conjecture predicted should not occur. Single-author, standard (not AI-related) unrefereed-
  preprint caution.
- evidence:
  - 2026-11-10 (v1) — https://arxiv.org/abs/2611.13604 — Diego Marques, "A counterexample to the
    Erdős–Mahler conjecture": abstract + author + date verified via the arXiv API this session.
- notes: 2026-11-11 (daily, seed creation): caught via today's math.NT arXiv title-triage
  ("counterexample to... conjecture"). Confidence `medium` (ordinary human mathematics, single
  preprint, no corroboration yet).

### Proof of the quantum Kazhdan–Lusztig conjecture for quantum loop algebras
- stage: seed | confidence: medium | first_seen: 2026-11-12 | last_evidence: 2026-11-12
- what: axis-1/2 DOMAIN-CADENCE LANDMARK, human-authored. The Kazhdan–Lusztig conjecture
  (1979) and its quantum-group analogues are a central theme in representation theory; the
  quantum-loop-algebra case (studied e.g. by Varagnolo–Vasserot) has remained open. Qiyue Tang
  proves it for finite-dimensional type-1 representations of untwisted quantum loop algebras
  at every non-root-of-unity complex parameter. Standard unrefereed-preprint caution.
- evidence:
  - 2026-11-12 — https://hexagonmath.org/2611.00322v1 — Qiyue Tang, "The Quantum
    Kazhdan–Lusztig Conjecture for Quantum Loop Algebras": full description opened and read via
    the hexagonmath `/rss/all` feed this session.
- notes: 2026-11-12 (daily, seed creation): caught in today's hexagonmath.org sweep. Confidence
  `medium`.

### Proof of Euler's 1747 conjecture on sums of integers with restricted prime factors
- stage: seed | confidence: medium | first_seen: 2026-11-13 | last_evidence: 2026-11-12
- what: axis-1 DOMAIN-CADENCE LANDMARK, a genuine 279-year-old conjecture. In a 1747 letter to
  Goldbach, Euler proposed that every positive integer congruent to 2 mod 4 is a sum of two
  positive integers whose prime factors are all congruent to 1 mod 4 (with 1 admissible as a
  summand). This paper proves it in full: a four-squares representation-counting argument bounds
  the exceptional cases containing a common prime divisor ≡3 mod 4, reducing to an explicit
  finite threshold ($64^4$) checked by a finite arithmetic certificate covering the remaining
  4,194,304 integers. Hexagonmath-hosted; standard unrefereed-preprint caution (no named author
  found on the page this session — flag to re-check attribution next session).
- evidence:
  - 2026-11-12 — https://hexagonmath.org/2611.00370v1 — "Euler's 1747 conjecture on sums of
    integers with restricted prime factors": full proof via quaternionic Hecke bounds + a finite
    arithmetic certificate. Opened and read directly via the hexagonmath `/rss/all` feed this
    session (full description/abstract text retrieved).
- notes: 2026-11-13 (daily, seed creation): caught via today's hexagonmath `/rss/all` sweep
  (50-item batch). Watch for: author attribution (not found this session), independent
  verification of the finite certificate, any named-number-theorist commentary.

### Undecidability and a counterexample to any-dimensional Hilbert's 17th problem (Debus–Schabert)
- stage: seed | confidence: medium | first_seen: 2026-11-13 | last_evidence: 2026-11-12
- what: axis-1 DOMAIN-CADENCE LANDMARK, human-authored arXiv primary, with an axis-4 crossover
  consequence. Two results: (1) it is UNDECIDABLE whether a symmetric function with rational
  coefficients is nonnegative in every dimension, answering a question of Acevedo–Blekherman–
  Debus–Riener — as a direct consequence, deciding dimension-free moment criteria for
  entanglement in quantum information is also undecidable; (2) a degree-8 homogeneous symmetric
  function is exhibited that is positive-definite in every dimension but admits NO sum-of-squares
  multiplier uniform in the dimension — a genuine counterexample showing Artin's solution of
  Hilbert's 17th problem and the Krivine–Stengle Positivstellensatz have no any-dimensional
  analog, refuting the any-dimensional Positivstellensätze sought by Levin and Chandrasekaran.
  Standard unrefereed-preprint caution.
- evidence:
  - 2026-11-12 (v1) — https://arxiv.org/abs/2611.16690 — Sebastian Debus, Robin Schabert,
    "Hilbert's 17th problem for symmetric functions: undecidability and a counterexample".
    Abstract/authors verified via arXiv API this session.
- notes: 2026-11-13 (daily, seed creation): caught via today's math.AG/math.OC/quant-ph
  cross-listed title-triage sweep (title keyword "counterexample"). Watch for: independent
  commentary from real-algebraic-geometry or quantum-information specialists on the
  entanglement-criterion consequence.

### Resolution of Erdős Problem 521 on real roots of random polynomials
- stage: seed | confidence: medium | first_seen: 2026-11-13 | last_evidence: 2026-11-15
- what: axis-1 DOMAIN-CADENCE LANDMARK, human-authored arXiv primary — resolves Erdős Problem 521
  (from the curated Erdős-problems collection, the same class of named-problem resolution this
  ledger already tracks for Lehmer's 1965 conjecture and the Komlós/Beck-Fiala conjectures).
  Proves that for Rademacher random polynomials, the normalized real-root count $N_n/\log n$
  almost surely has NO limit; more generally, for Kac polynomials with i.i.d. mean-zero,
  variance-one real coefficients and a finite exponential moment, the $\liminf$ is exactly
  $1/\pi$, the $\limsup$ is $1/\pi+C_*$ for an explicit constant $C_*$, and the set of
  subsequential limits is exactly the interval between them. Standard unrefereed-preprint
  caution.
- evidence:
  - 2026-11-12 (v1, revised 2026-11-15 v2) — https://arxiv.org/abs/2611.16157 — Zengjing Chen,
    Xiaodong Liu, Jie Peng, Hanchao Wang, Mingjian Zhang, "The limit point set of real roots of
    random polynomials: a resolution of Erdős Problem 521". Abstract/authors verified via arXiv
    API this session (W47 version-history spot-check: silently revised to v2, updated 2026-11-15
    — same authors/result, no new group; last_evidence advances accordingly).
- notes: 2026-11-13 (daily, seed creation): caught via today's math.PR title-triage sweep (title
  states the resolution explicitly). Watch for: independent verification/citation, and whether
  conjectures.io or another Erdős-problems tracker records this resolution.
  - 2026-W47 recalibration (Amendment I version-history spot-check): silent v2 found (above);
    last_evidence 2026-11-12 → 2026-11-15. No referee/vetting outcome, no independent group yet.
    Confidence held medium.

### Convergence toward evidence for evolving (dynamical) dark energy (DESI + DES + independent reanalyses)
- stage: emerging | confidence: medium | first_seen: 2026-11-17 | last_evidence: 2026-12-21
- what: axis-3 MULTI-GROUP DIRECTION trend (promoted via today's mandatory convergence check):
  ≥3 independent orgs/author groups now hold concrete artifacts converging on the same sub-theme
  — late-time cosmological evidence (currently ~3σ, NOT yet a 5σ discovery) that dark energy's
  equation of state evolves rather than staying constant (w0-wa beyond ΛCDM). Independent lines:
  (1) the DESI collaboration's own DR2 Key Papers; (2) the DES collaboration's independent
  final-dataset analysis (a DIFFERENT flagship survey, not a DESI reanalysis); (3)-(5) at least
  three independent academic reanalyses (Jiang–Shafieloo; Zheng–Qiang–You–Kumar; the
  model-independent spline reconstruction) plus a critical reanalysis (Kim–Mota–Tamosiunas)
  arguing the DESI-only signal is fragile/single-bin — the vetting-status split itself is part of
  what makes this a genuine, unresolved multi-group direction rather than a settled single claim.
  EXTRAORDINARY-CLAIM CAUTION (hype-skepticism rule): consistently ~3σ across analyses, below the
  5σ discovery threshold, look-elsewhere effects apply; track the vetting, do not call it resolved.
- evidence:
  - 2026-12-21 — https://arxiv.org/abs/2612.35494 — Chacko, Kilic, Marques-Tavares, Mukherjee, Youn,
    "A Hubble-Scale Dark Force and the Apparent DESI Phantom Crossing": a SEVENTH independent line,
    proposing an ultralight ($m\sim H_0$) scalar field Yukawa-coupled to dark matter whose
    non-monotonic evolution mimics an apparent phantom crossing in standard $w_0$-$w_a$ fits to
    CMB + DESI DR2 BAO + supernovae — a genuine alternative-mechanism theoretical interpretation of
    the same anomaly (distinct from, and a counterpoint to, the Kim-Mota-Tamosiunas statistical
    critique already tracked). Abstract/authors verified via direct arXiv API fetch this session
    (astro-ph.CO physics-priority standing sweep).
  - 2026-12-10 — https://arxiv.org/abs/2612.15935 — García Escudero, Gluscevic, Bird, Newman, Rudie,
    "Testing Dynamical Dark Energy with the PRIYA-eBOSS Lyman-α Forest Likelihood": a SIXTH
    independent line, testing the DDE response against the Lyman-α forest 1D flux power spectrum
    (eBOSS DR14) rather than BAO — $ε<0.231$ (68%) / $ε<0.572$ (95%) for the DDE-response
    amplitude; consistent with ΛCDM and the milder Pantheon+-motivated signal, but DISFAVORS the
    strongest Union3-based signal. A genuine independent-channel vetting data point (narrows, does
    not confirm, the strongest version of the claim). Abstract/authors verified via arXiv API this
    session (found in today's full-abstract pass over the fresh hep-th/gr-qc/math-ph batch, which
    also covers astro-ph.CO cross-lists).
  - 2026-11-16 (Quanta/Fermilab pointer, opened directly this session) — https://arxiv.org/abs/2605.27221
    — DES collaboration final-dataset results (combined with DESI + CMB): a ~3σ preference for an
    evolving-dark-energy fit over ΛCDM; the mismatch between CMB, matter-clumping, and supernova
    datasets cannot be traced to any single dataset. Independent collaboration/survey from DESI —
    the key new convergence signal this session. Opened via `WebFetch` (Quanta Magazine article
    naming the arXiv id) this session.
  - 2026-07-29/07-31 — https://arxiv.org/abs/2607.27410 — DESI collaboration, "DESI DR2 Results IV:
    Alcock-Paczyński Measurements from the Lyman Alpha Forest and Cosmological Constraints": finds
    the w0-wa dynamical-dark-energy model preferred over ΛCDM at 2.7σ (DESI+CMB) / 3.2σ
    (+supernovae).
  - 2026-07-31 — https://arxiv.org/abs/2607.28918 — Kim, Mota, Tamosiunas, "A Sequentially-Valid
    Reanalysis of DESI's Dynamical Dark Energy Signal": an anytime-valid e-process critique finding
    the DESI signal concentrated almost entirely in one redshift bin, not surviving a
    look-elsewhere correction — the standing vetting-skeptic voice in this direction.
  - 2026-08-04 — https://arxiv.org/abs/2608.04763 — Jiang, Shafieloo, "Is Dark Matter Really
    Matter?": jointly fits $w_{dm}$/$w_{de}$ against DESI DR2 + Lyman-alpha AP + DES SNe + CMB,
    finding $w_{de}=-0.9380^{+0.0259}_{-0.0262}$ stays away from $-1$.
  - 2026-07-14 — https://arxiv.org/abs/2607.13009 — "Model-Independent Indication for a Localized
    Anomaly in the Late-Time Expansion History": a model-independent spline reconstruction of DESI
    DR2 BAO + DES SN distances finds a localized ~3.5σ deviation from Planck-2018 ΛCDM at z≈0.3–0.6.
- notes: 2026-12-23 (daily): a SEVENTH independent line added (Chacko et al.'s dark-force
  mechanism, dated 2026-12-21); `last_evidence` advanced 2026-12-10 → 2026-12-21. No stage move
  (still contested, ~3σ).
- notes: 2026-11-17 (daily, promoted from observation_queue via the mandatory convergence check):
  this sub-theme has recurred across the queue since 07-15 (H₀-World-Cup/late-time-anomaly thread)
  without being promoted; today's DES final-dataset primary (an independent SURVEY/collaboration,
  not a DESI reanalysis) tips it over the ≥3-independent-groups bar alongside the DESI collaboration
  itself and ≥3 independent academic groups. Stage `emerging` (not `accelerating`: still one
  evolving story, ~3σ, actively contested — see the Kim-Mota-Tamosiunas critique). Several older
  below-bar queue lines on this same saga (07-15, 07-29/07-31, 08-04/08-05) remain in
  `observation_queue` for now rather than being retroactively pruned (no silent deletion); treat
  this trend as the forward-looking home for new evidence on this theme going forward.
  - 2026-W49 recalibration (Amendment I version-history spot-check): three of the four tracked
    preprints show silent revisions, all IMMATERIAL (same title/authors/result, revision dates
    predating this trend's own last_evidence) — 2605.27221 to v2 (updated 2026-06-02), 2607.28918
    to v3 (updated 2026-10-22), 2608.04763 to v2 (updated 2026-09-21). No new groups, no
    last_evidence change.

### A proof of the Erdős–Herzog–Piranian lemniscate conjecture (univalent polynomials)
- stage: seed | confidence: low | first_seen: 2026-11-17 | last_evidence: 2026-11-09
- what: axis-1 LANDMARK (full resolution, source/fame-blind per the W46-ratified bar — see
  `routines/daily.md` §3): resolves a 1958 conjecture of Erdős, Herzog, and Piranian that for a
  monic degree-$n$ polynomial $p$, the lemniscate $\{z:|p(z)|=1\}$ has maximal length when
  $p(z)=z^n-1$; proved in every degree, with equality characterized exactly.
- evidence:
  - 2026-11-09 (v1) — https://arxiv.org/abs/2611.12830 — Teng Zhang, "A proof of the
    Erdős-Herzog-Piranian lemniscate conjecture." Abstract + author verified via direct arXiv
    `/abs/` fetch this session.
- notes: 2026-11-17 (daily, seed creation): caught via today's math.CV listing scan (a bounded-
  cycle-rotation category not yet due this cycle). Ordinary single-author academic preprint —
  standard unrefereed-preprint caution (hard rule); confidence `low` pending outside reaction.

### Independent proof of the Kiessling–Altshuler–Yuzbashyan (KAY) conjecture (Eliashberg $T_c$ bound)
- stage: seed | confidence: low | first_seen: 2026-11-17 | last_evidence: 2026-11-16
- what: axis-2/3 LANDMARK (math-ph / condensed-matter interface): proves the Kiessling–Altshuler–
  Yuzbashyan conjecture bounding the Eliashberg-theory superconducting critical temperature,
  $T_c<C(\lambda\langle\omega^2\rangle)^{1/2}$ with $C\approx0.1827$ sharp (a bound Leavens stated
  in 1977 on partly numerical grounds), plus all-coupling uniqueness of $T_c$, for every phonon
  spectrum with finite second moment — via an independent comparison-principle argument.
- evidence:
  - 2026-11-16 (v1) — https://arxiv.org/abs/2611.20496 — Davis Rens, "Sharp bounds on the Eliashberg
    critical temperature: a comparison principle, convexity in the spectrum, and the
    Kiessling-Altshuler-Yuzbashyan conjectures." Abstract + author verified via direct arXiv `/abs/`
    fetch this session.
- notes: 2026-11-17 (daily, seed creation): caught via today's math-ph listing scan. The abstract
  itself notes an earlier, not-yet-peer-reviewed Kondratev preprint already claimed this same
  bound — this is a SECOND, independent proof; watch for convergence/corroboration. Standard
  unrefereed-preprint caution; confidence `low`.

### Disproof of the El-Zahar–Erdős conjecture (bounded-clique chromatic bipartition)
- stage: seed | confidence: medium | first_seen: 2026-11-19 | last_evidence: 2026-11-18
- what: axis-1 LANDMARK (full resolution, source/fame-blind per the W46-ratified bar): El-Zahar
  and Erdős asked whether every graph of bounded clique number and sufficiently large chromatic
  number contains two vertex-disjoint induced subgraphs, each of large chromatic number, joined
  by no edge. Disproved even for triangle-free graphs: for every $g\ge4$, there exist graphs of
  girth $\ge g$ and arbitrarily large chromatic number in which any two disjoint induced
  subgraphs each requiring $\ge7$ colors are joined by an edge.
- evidence:
  - 2026-11-18 (v1) — https://arxiv.org/abs/2611.24735 — Chenghua Liu, Boning Meng, "A disproof
    of the El-Zahar–Erdős conjecture." Abstract + authors verified via direct arXiv page fetch
    this session (title-triage catch, math.CO category-rotation sweep).
- notes: 2026-11-19 (daily, seed creation): caught via today's full 35-category arXiv RSS sweep.

### A Counterexample to Voiculescu's Normal Dilation and Stable Classification Conjectures
- stage: seed | confidence: medium | first_seen: 2026-11-19 | last_evidence: 2026-11-18
- what: axis-1 LANDMARK (operator theory / operator algebras): constructs a compact operator $T$
  with trace-class self-commutator and vanishing Helton-Howe measure such that $T\oplus S-M\notin
  \mathcal S_2$ for every bounded $S$ and bounded normal $M$ — a counterexample to Voiculescu's
  normal dilation conjecture AND his stable classification conjecture. Uses magnetic shifts on
  finite square tori.
- evidence:
  - 2026-11-16 (v1), revised 2026-11-18 (v2) — https://arxiv.org/abs/2611.21495 — Xiang Tang, "A
    Counterexample to Voiculescu's Normal Dilation Conjecture." Abstract + author verified via
    direct arXiv page fetch this session (math.FA/OA category-rotation sweep).
- notes: 2026-11-19 (daily, seed creation): caught via today's full 35-category arXiv RSS sweep.

### The sharp constant in the Erdős maximum-term problem (hexagonmath, AI-assisted)
- stage: seed | confidence: low | first_seen: 2026-11-19 | last_evidence: 2026-11-18
- what: axis-1 LANDMARK, EXTREME caution (hexagonmath, unrefereed): for a transcendental entire
  function $f$, determines EXACTLY the supremum of $\liminf_{r\to\infty}\mu(r,f)/M(r,f)$ (maximum
  term vs. maximum modulus) as the reciprocal of the minimum circle norm in the He–Tang theta
  family, with the extremal function fully characterized — a full, sharp resolution of this named
  Erdős problem (stronger than the already-queued Erdős Problem 593 structural-description item,
  which stays below bar).
- evidence:
  - 2026-11-18 (hexagonmath pubDate) — https://hexagonmath.org/2611.00583v1 — Will Howe, Grant
    Huffman, Jensen Kohlmeyer, Liam Kruer, "The sharp constant in the Erdős maximum-term problem."
    Page opened directly via `WebFetch` this session; provenance statement: "AI tools assisted
    with developing and checking arguments and with drafting this manuscript," labeled "Primarily
    AI-generated text," "Human understanding: no parts."
- notes: 2026-11-19 (daily, seed creation): caught via today's hexagonmath `/rss/all` full-batch
  read. Same author group (Howe/Huffman/Kohlmeyer/Kruer) also behind the conjectures.io Erdős
  Problem 108 staged candidate (SOURCES.md) — watch for a pattern across this group's output.

### Proof of Stanley's Conjecture on the Leading Ehrhart Coefficients of the Birkhoff Polytope
- stage: seed | confidence: medium | first_seen: 2026-11-20 | last_evidence: 2026-11-19
- what: axis-1 LANDMARK (enumerative/algebraic combinatorics): full proof of a conjecture of
  Richard Stanley on the Ehrhart polynomial of the $n\times n$ Birkhoff polytope — writing $c(n,k)$
  for the coefficient of $r^{(n-1)^2-k}$, the paper proves $c(n,k)/c(n,0)\sim n^{3k}/(2^k k!)$ as
  $n\to\infty$ for every fixed nonnegative integer $k$, confirming Stanley's conjectured asymptotic.
- evidence:
  - 2026-11-19 — https://arxiv.org/abs/2611.25973 — Jiahang Liu, Jinlong Tang, "Proof of Stanley's
    Conjecture on the Leading Ehrhart Coefficients of the Birkhoff Polytope." Abstract + authors
    verified via direct arXiv page fetch this session (math.CO title-triage keyword hit).
- notes: 2026-11-20 (daily, seed creation): caught via the 35-category arXiv RSS sweep; a
  well-known conjecture of Stanley's on a classical object (the Birkhoff polytope), no outside
  engagement found yet.

### Alpöge's claimed Lean-formalized proof of the Riemann Hypothesis and GRH for Dirichlet L-functions (Claude-assisted)
- stage: seed | confidence: medium | first_seen: 2026-11-23 | last_evidence: 2026-12-14
- what: axis-1 LANDMARK CLAIM, the single largest-magnitude claim this ledger has ever tracked.
  Levent Alpöge (Harvard Society of Fellows; also affiliated with Anthropic) states he has,
  "working with Claude," discovered a Lean-4-formalized proof that $L(s,\chi)\neq0$ for
  $\mathrm{Re}(s)>1/2$ and every Dirichlet character $\chi$ — i.e. the classical Riemann
  Hypothesis (the $\chi=1$ case; a Clay Millennium Prize Problem) AND the Generalized Riemann
  Hypothesis for Dirichlet L-functions, posed by Riemann in 1859 (167 years). He states the method
  "easily extends" further and expects, with more time, the Extended RH too (not yet done). THE
  CENTRAL UNRESOLVED QUESTION: independent checks so far verify only that the Lean kernel(s) accept
  the formal proof of the STATED Lean theorems (internal logical consistency) — NOT that those
  formalized statements are a faithful rendering of the informal mathematical claim, nor that any
  human mathematician has read and understood the ~17-million-line argument. No referee, no
  published human exposition yet exists; this is day 1-3 of an unfolding, extremely fast-moving
  story. AI-WATCH-LANE: the method is AI-assisted, but the RESULT (RH/GRH) is this radar's beat.
- evidence:
  - 2026-11-20 — https://alpo.ge/remark.pdf — Alpöge's own 4-page announcement note ("Note on a
    proof of the Riemann hypothesis"), opened and read directly this session (PDF). In his own
    words: "I believe I have, working with Claude, discovered a proof of the Riemann Hypothesis. In
    fact, the method easily extends much further, resolving the so-called Generalized Riemann
    Hypothesis... Claude and I have also formalized the arguments without assumptions." States the
    argument is "incredibly long at the moment" and that he has "just taken a step" toward
    understanding it, not completed that understanding; names a long list of mathematicians he
    consulted/wants to credit (incl. Manjul Bhargava, Peter Sarnak, Maksym Radziwiłł). Links the Lean
    archive at https://alpo.ge/lean.tar.gz.part01 through part14.
  - 2026-11-22, UPDATED 2026-11-24 (page "last updated 2026-11-24 03:30 UTC") —
    https://math.mit.edu/~drew/grh/ — Andrew Sutherland (MIT), an independent, named, credible
    computational number theorist, runs a public verification-status page (checks run with Claude
    Code) for the Lean archive: opened directly this session. Confirms a full build of 175,187 Lean
    modules compiles with ZERO errors (Lean v4.33.1 / Mathlib v4.33.1), the five headline theorems
    depend ONLY on the three standard axioms (`propext`, `Classical.choice`, `Quot.sound`), and an
    independent SANDBOXED rebuild on a separate machine (no network, read-only source) reproduces
    the 61.57 GB export byte-for-byte. Since the 11-22 snapshot, every remaining check has now
    completed and PASSED: Comparator v4.33.0 end-to-end ("Your solution is okay!"), nanoda, con-leche,
    con-ron, lean4lean, Lean's default kernel AND its paranoid kernel all accept the full export; the
    one still-running check (`lake comparator` v4.36.0) has cleared its paranoid-kernel and nanoda
    stages and is mid-way through its final (default-kernel) stage. Explicit, important caveat
    UNCHANGED and still quoted directly: "GRH here means Dirichlet L-functions" (Dedekind zeta, Hecke,
    and general automorphic L-functions are NOT among the statements checked), and a passing check
    "relies on those kernels and on Mathlib's definitions being what they are intended to be" — i.e.
    this page alone still does not independently argue that Mathlib's definition faithfully represents
    the classical hypothesis (see the Lean FRO/Mathlib Initiative statement below, which explicitly
    addresses that point).
  - 2026-11-21 — https://leanprover-community.github.io/blog/posts/riemann-hypothesis/ — a joint
    statement from the Lean FRO and the Mathlib Initiative (opened directly this session; the blog's
    own index, also checked, posts only a handful of times a year, confirming this is a deliberate,
    non-routine statement, not a form post): states they have "full confidence" the proof is correct
    and CERTIFY both the statement and the proof, citing four criteria (statement correctness, the
    library compiles, the code proves that statement, the proof is valid). States the Lean statement
    "has been carefully vetted by experts in Lean and number theory" — the first authoritative,
    INSTITUTIONAL (not just one individual's) source to explicitly address the
    STATEMENT-faithfulness question Sutherland's page above says it does not itself settle. Does not
    claim the underlying mathematical IDEAS have been human-digested — only that the formal
    statement and its derivation are correct.
  - 2026-11-20 — https://terrytao.wordpress.com/2026/11/20/unforced-euler-singularity-unforced-navier-stokes-singularity-and-the-generalized-riemann-hypothesis/
    — Terence Tao's own blog post (opened directly this session) reports the claim same-day,
    describing it as "the least digested" of three results in the post (see the companion Euler/
    Navier-Stokes seed trend below) and says his preliminary read is that the proof "appears to use
    recent Langlands program and arithmetic geometry developments"; does not state a correctness
    view. In comments (2026-11-20/22, read this session) Tao cross-references an entirely
    INDEPENDENT, human, trace-formula-based GRH attempt by Alessandro Masullo (posted the same week
    via Ravi Vakil's blog) as methodologically distinct ("one being correct would not make the other
    redundant"), and later notes Alpöge's proof "appears to be holding up" under continued scrutiny
    (as of the comments read this session) while Masullo's own manuscript — per
    https://johncarlosbaez.wordpress.com/2026/11/22/masullo-on-the-riemann-hypothesis/ (opened
    directly this session) — has already drawn specific, unresolved correctness objections (a
    prime-2 limit discrepancy; a Markushevich/Schauder-basis terminology error; Chapter 13, where
    GRH is to be deduced, reported as still only placeholders) and Masullo himself says it is "not
    ready for submission," planning roughly another year of revision with Brian Conrad.
  - 2026-11-21/23 — https://mathhelm.org (listing opened directly this session) — active discussion
    threads, incl. "Maybe we have overestimated the difficulty of Riemann Hypothesis" (started by
    Xinyi Yuan, MathHelm's chair, a leading number theorist, 2026-11-20/21) and "Some effort to
    rebuilding the natural language proof of GRH" (Ruida Di, a 6-volume from-Lean reconstruction
    effort, first volumes posted 2026-11-23) — genuine, real-name research-mathematician engagement,
    distinct from the AI-generated hexagonmath commentary below.
  - 2026-11-20/21 — hexagonmath.org reader's-guide cluster (all labelled "Primarily AI-generated
    text"; opened directly this session): Manvir Jaswal's guide (https://hexagonmath.org/2611.00799,
    v1 2026-11-20) gives the primary-source links above and reports "A. Sutherland has compiled the
    archive and reports that Lean's kernel and two independent kernels accept it" plus a GitHub
    mirror and a Lean Zulip discussion thread; Sinisa Slijepcevic's outline
    (https://hexagonmath.org/2611.00812, v1 2026-11-21) restates the main theorem (L(s,χ)≠0 for
    Re s>1/2, every Dirichlet χ) and confirms the Lean-4 formal development is the primary source;
    Robin Zhang's provenance note (https://hexagonmath.org/2611.00809, v1 2026-11-21) traces
    mathematical antecedents, explicitly states a GPT model was used to infer a human-readable
    account from the Lean code, and reports no independent correctness check of its own.
  - 2026-11-20 — https://github.com/Deicyde/riemann-hypothesis — community-run "Independent
    Comparator" mirror/verification repo (opened directly this session): `main` is active
    community-maintenance work, `original` preserves the first public release retrieved from
    alpo.ge; `src/Main.lean` proves five statements incl. Mathlib's `riemannHypothesis`,
    `src/Challenge.lean` states the same five with `sorry`, and a `comparator/` setup checks that
    `Main` proves exactly the challenge statements using only the three standard axioms. 14 open
    issues, 133 pull requests at fetch time — substantial, fast community scrutiny already underway;
    the repo itself reports no verification RESULTS (points to a `verification/NOTES.md` not present
    in what was fetched).
  - (undated, accessed 2026-11-26) — https://github.com/lsernau/grh-lean — "a much shorter version"
    of the Lean GRH/RH formalization, README states explicitly "based on Levent Alpöge's, with
    Claude," produced "in collaboration with my colleagues at Anthropic, and Claude"; two editions
    (`grh/` ~300k lines, `grh-compact/` ~76k lines) covering the same five theorems, same three
    standard axioms, Apache-2.0/Anthropic-PBC-copyrighted. Opened directly this session (caught via
    Hacker News front page, 371 points). README states "passed machine checks only," no
    mathematician review yet — a re-formalization artifact, NOT an independent second method.
  - 2026-12-11/12 — https://github.com/openai/math/blob/main/preprints/The-extended-Riemann-hypothesis-for-Dedekind-zeta-functions-December-11-2026/README.md
    — a SECOND, INDEPENDENT organization's claim on the EXTENDED form Alpöge himself had explicitly
    flagged as "not yet done" (his Nov 20 note covers only Dirichlet L-functions): OpenAI claims the
    extended Riemann hypothesis for EVERY number field's Dedekind zeta function (which subsumes the
    classical RH and Alpöge's Dirichlet-L-function GRH as special cases), with an accompanying Lean
    formalization reusing the same "arithmetic tensor geometry" (ATG) library as its abc-conjecture
    claim below (306 shared declarations, per hexagonmath's independent reading). OpenAI's own
    `history.md` (opened directly this session) states explicitly: "on December 7, 2026, Levent
    Alpöge announced that he and a colleague had used Claude to obtain results on several of the
    problems treated here... by sharing their formal problem statements in Lean
    (https://alpo.ge/statements_only.tar.gz). We wanted to share our own approach" — confirming the
    standing "Alpöge's 15 conjectures" tweet this ledger has re-checked every session since late
    November (repeatedly finding only `sorry`-only Lean STATEMENTS, never a manuscript) was always a
    set of formal problem statements shared for OTHER labs/models to attack, not a withheld proof;
    this explains that recurring null result and should END the standing daily re-check. README
    opened directly via `raw.githubusercontent.com` this session. UNREFEREED, day 1-2 of this
    specific sub-claim — same maximum hype-skepticism caution as the rest of this trend.
  - 2026-12-14 — https://mathhelm.org (feed.atom opened directly this session) — three new,
    same-day discussion threads specifically on this Dec-12 OpenAI batch ("The extended Riemann
    hypothesis for Dedekind zeta functions," "Diophantine problems," "Arithmetic tensor geometry,
    periods and transcendence," plus "OpenAI's 'arithmetic tensor geometry' and adelic curves") —
    genuine, real-name research-mathematician engagement beginning within a day of release, same
    forum (chaired by Xinyi Yuan) already tracked above for the Alpöge claim.
- notes: 2026-11-23 (daily, seed creation): MAXIMUM hype-skepticism caution, by far the largest
  claim this radar tracks — but also an unusually STRONG verification signal for an unrefereed
  claim this fresh (an independent, named, credible expert's own multi-kernel Lean check, within
  72 hours, rather than the more typical "AI lab self-disclosure, no outside check yet" pattern).
  Track the vetting outcome above all else: (1) whether any human mathematician publishes an
  understood, checked account of the argument itself (not merely a Lean-compiles report); (2)
  whether the formalized Lean statement is confirmed to actually mean RH/GRH (the one check
  explicitly NOT yet done); (3) the GitHub comparator repo's open issues/PRs for a reported error;
  (4) the rival Masullo attempt's own fate, as a methodologically-independent sanity check on how
  hard this problem remains even for a 12-year human effort. This is also, distinctly, an
  Anthropic/Claude event: unlike the official `anthropic.com/research` "riemann-zeta" disclosure
  (a weaker, already-tracked zero-density-bound result; checked this session — anthropic.com/
  research shows NO post on this claim as of 2026-11-23, confirming this is Alpöge's own personal/
  unofficial announcement, not a company disclosure). Chase daily until a human-digested account or
  a definitive bug report appears.
- notes: 2026-11-24 (daily): watch item (2) is now SUBSTANTIALLY ADDRESSED — the Lean FRO/Mathlib
  Initiative's own joint statement (evidence above) explicitly certifies statement-faithfulness, not
  just kernel acceptance, and Sutherland's page has since completed every remaining independent
  check with a PASS (Comparator, both Lean kernels, nanoda, con-leche/con-ron, a byte-identical
  sandboxed rebuild). Confidence raised seed/low → seed/medium on this two-source independent
  corroboration (an MIT expert's own multi-kernel audit PLUS an institutional Lean-ecosystem
  certification); NOT raised to `high` — watch item (1), a human-DIGESTED account of why the proof
  works, still does not exist, and that is this ledger's remaining bar for full confidence. Watch
  item (4) RESOLVED, negatively for the rival: Alessandro Masullo's own competing 940-page
  trace-formula attempt ("The Music of the Primes," posted via Ravi Vakil's blog 2026-11-20) is
  an admittedly unfinished draft (Chapter 13, where GRH itself would be deduced, is only
  placeholders); Masullo's own statement (reported via
  https://johncarlosbaez.wordpress.com/2026/11/22/masullo-on-the-riemann-hypothesis/, opened
  directly this session) says it is "in no way in a state that is fit for submission or
  dissemination," citing specific found errors (a holomorphy/limit discrepancy at the prime 2,
  flagged by Eric Naslund; a false claim about Markushevich bases) and plans ~1 year of revision
  with Brian Conrad. John Baez reports Alpöge's claim "seems to be holding up" by comparison.
  Not promoted to its own trend (a failed/withdrawn-in-current-form rival attempt, not an
  independent corroboration of GRH) — tracked here only as the methodological sanity-check this
  ledger flagged it for. Watch item (3): the comparator mirror (github.com/Deicyde/riemann-hypothesis)
  has grown to 905 stars / 25 open issues / 441 open PRs (huge, fast community engagement; no
  specific correctness bug reported in what was fetched this session — re-check the issue tracker
  directly next session, not just the repo summary). SOURCE-DISCOVERY (new domains staged in
  SOURCES.md this session, Amendment M index check done for the first): leanprover-community.github.io
  (the Lean FRO/Mathlib Initiative's own blog — Amendment M index checked, confirms this is a rare,
  deliberate statement, not routine content); Masullo's own site, github.com/mccorvie/riemann-masullo
  (crowdsourced formalization of Masullo's incomplete proof), github.com/enaslund/rh-verification
  (Naslund's independent review repo), github.com/jimjamzola/RH-Alpoge-Reconstruction — these four
  named only via the Baez post this session, Amendment M index check still owed next session.
- notes: 2026-11-25 (daily): a new, strong vetting-process signal — Terence Tao's blog posted
  "G.R.H. Polymath" (https://terrytao.wordpress.com/2026/11/24/g-r-h-polymath/, 2026-11-24, a guest post by Anurag Sahai, Will Sawin,
  and Lior Silberman, opened directly this session), proposing a Polymath-style collaboration
  explicitly to (1) coordinate worldwide verification effort, (2) produce a human-readable account
  of the proof (this ledger's still-outstanding watch item (1)), (3) clarify the related literature,
  and (4) explore the mathematics behind the Lean certificate, pointing to a public Zulip forum for
  the discussion. This is the first organized human-expert verification EFFORT (not yet an outcome)
  — logged as a note rather than a new evidence line (the trend's evidence cap already holds its
  strongest primaries); watch for the Polymath project's own findings next. last_evidence unchanged
  (2026-11-24, no new primary result).
- notes: 2026-11-26 (daily): a second Lean-formalization artifact surfaced — see new evidence item
  below (github.com/lsernau/grh-lean, caught via today's Hacker News front page, 371 points). It is
  explicitly NOT an independent re-derivation: the README states the Lean argument "is based on
  Levent Alpöge's, with Claude," produced "in collaboration with my colleagues at Anthropic, and
  Claude" — a shorter (76k–300k line, vs. the original's much larger export) re-formalization of the
  SAME proof, not a second method. README itself states it has "passed machine checks only" and no
  mathematician has reviewed it — does not advance watch item (1) (a human-digested account).
  last_evidence advances 2026-11-24 → 2026-11-25 (repo's own evident activity date).
- notes: 2026-12-03 (daily): closes a standing Amendment M backlog — independently opened the
  three repos named only via a secondary source since 2026-11-24 (github.com/mccorvie/
  riemann-masullo, github.com/enaslund/rh-verification, github.com/jimjamzola/
  RH-Alpoge-Reconstruction). Substantive findings, routed here as notes (the trend's 10-item
  evidence cap already holds its strongest primaries): (1) mccorvie/riemann-masullo (a full Lean
  formalization of Masullo's manuscript) now reports ~13,200 Lean theorems stated, all chapters
  feeding the trace formula proved except Theorem 12.5.1.1 (zero-cancellation outside the critical
  strip, still open), and 293 printed statements already shown FALSE with machine-checked
  negations (as of 2026-11-27) — sharpens, with hard numbers, the "not ready" status already
  tracked; (2) enaslund/rh-verification gives the full technical detail behind the previously
  vague "prime-2 holomorphy objection": an explicit contradiction in equation (11.3.2.3) (one
  factor needs the exponent of 2 nonzero, another needs it zero) showing the claimed limit cannot
  equal log 2, plus two attempted repairs that both fall short; (3) jimjamzola/
  RH-Alpoge-Reconstruction's human-readable reconstruction of ALPÖGE's proof (the other side of
  this trend) flags its own "landmine": a Tate–Shafarevich-group bound appearing stronger than
  published literature, which the manuscript itself states only as a hypothesis, not a proved
  claim — a specific point for a future session to track if it resurfaces. None of these three are
  independent human mathematicians' own correctness verdicts (all are AI-assisted audit/
  reconstruction tooling); watch item (1) (a human-digested account) remains open for the Alpöge
  side. Not a stage change.
  - 2026-12-12 (weekly, W50 — closes the longest-standing Amendment M backlog item, leanprover.zulipchat.com
    / Ravi Vakil's "Math 216" blog, both flagged since 2026-11-23 and never independently opened):
    (a) leanprover.zulipchat.com is JS-rendered and unreadable without an account — a `tvly search`
    on its own content instead surfaced that the OFFICIAL `leanprover-community` GitHub org has,
    since 2026-11-25, taken over maintaining `github.com/leanprover-community/riemann-hypothesis` —
    "a community-led effort to clean up and maintain" the Lean formalization, now a "highly condensed"
    rewrite based on a copy of `lsernau/grh-lean`, with the original Alpöge-era progress preserved on
    a separate `alpoge` branch. Opened directly via `raw.githubusercontent.com` this session (README,
    both `main`/`master`). This is a genuine upgrade in independent engagement — the official Lean
    community organization, not just individual community mirrors, is now stewarding the artifact —
    though it is maintenance/cleanup, not a new correctness verdict; no stage/confidence change.
    (b) Ravi Vakil's blog is confirmed to be `math216.wordpress.com` (not a guessed URL) — opened
    directly via `curl`/its own RSS feed this session; its newest post remains the already-tracked
    "Hurried Announcement: Alessandro Masullo GRH" (2026-11-20/21), nothing newer. Both sources now
    verified live and staged in SOURCES.md.
  - 2026-12-14 (daily): MAJOR development — a SECOND, independent organization (OpenAI) has entered
    this story with its own extended-RH claim (Dedekind zeta functions, every number field; see
    evidence above), released 2026-12-11/12 and explicitly credited to Alpöge's Dec 7 tweet sharing
    Lean problem STATEMENTS (not proofs) for families 383/384 — which retroactively explains the
    "Alpöge 15 conjectures" null result this ledger has re-checked every session since late
    November (the tarball was always statements-only, by design, for other labs to attempt). ENDING
    the standing daily re-check of `alpo.ge/statements_only.tar.gz` as a result. OpenAI's claim is a
    DISTINCT, more general statement (all number fields, not just Dirichlet L-functions) proved by a
    different method (arithmetic tensor geometry / periods, not the Langlands-program approach Tao
    flagged for Alpöge's proof) — not a confirmation or refutation of Alpöge's own claim, but a
    second independent line of attack on the same family of problems, with its own Lean
    formalization and already drawing same-day mathhelm.org engagement. `last_evidence` advances
    2026-11-25 → 2026-12-14. Not a stage/confidence change for THIS trend (Alpöge's own claim's
    vetting status is unchanged); OpenAI's claim is also evidenced on new seed trends below
    (abc conjecture; Schanuel/Leopoldt/Mumford-Tate family) since it independently clears this
    ledger's landmark bar on its own merits.

### OpenAI's claimed proof of the abc conjecture (with Lean formalization; family 383)
- stage: seed | confidence: high | first_seen: 2026-12-14 | last_evidence: 2026-12-15
- what: axis-1 LANDMARK CLAIM. The abc conjecture (Masser–Oesterlé 1985; for coprime positive
  integers $a+b=c$, $c\le K_\epsilon\,\mathrm{rad}(abc)^{1+\epsilon}$ for every $\epsilon>0$) is one
  of the most famous open problems in number theory — 40+ years old, the subject of the Mochizuki
  "IUT" controversy, celebrated far beyond its own subfield. OpenAI's internal model claims an
  EXPLICIT, effective proof: $c\le\max\{\mathrm{tow}_6(10^{15}N),\mathrm{rad}(abc)^{1+\epsilon}\}$
  (an explicit, if astronomically large, tower-of-exponentials constant), via an "effective
  truncated Vojta inequality" (see the companion trend below) plus a SEPARATE, independent direct
  proof bounding the number of dyadic log-height intervals containing exceptional triples; also
  proves abc unconditionally over every fixed number field. Released with an accompanying Lean 4
  formalization (per independent hexagonmath reporting, re-checked by Lean's kernel and an
  independent kernel) sharing 306 declarations with OpenAI's companion extended-RH Lean library
  (same "arithmetic tensor geometry" framework). SAME-DAY independent engagement found: (1)
  hexagonmath's Tokuhiro Eto published a detailed independent reading/rebuild of the Lean proof
  (below); (2) an independent researcher (Mark Prizmic) independently compiled OpenAI's exact Lean
  abc theorem (commit `0a7d702`) and composed it with his own prior work to derive unconditional
  Lean proofs of several Erdős problems (#935, #367, #137, #977), the Fermat–Catalan and Pillai
  conjectures, the weak Hall conjecture, and more — a genuine third-party verification/use signal,
  though he states explicitly "OpenAI's proof has not been reviewed by human mathematicians."
  MAXIMUM unrefereed-preprint + AI-disclosure-lane caution — this is day 1-2 of a claim that, if it
  held up, would be one of the most significant number-theory results in decades; track the
  vetting outcome, not the claim.
- evidence:
  - 2026-12-11 — https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf
    — the 82-page manuscript, opened and read directly this session (`raw.githubusercontent.com` +
    `pdftotext`): Theorem A (effective abc, explicit tower-of-exponentials constant) and a separate
    Theorem D (direct proof via dyadic-interval counting); cites Masser/Oesterlé's original 1985
    conjecture correctly; uses the companion Vojta-inequality paper's numerical specialization.
  - 2026-12-12 — https://github.com/openai/math/blob/main/history.md — OpenAI's own changelog
    (opened directly this session): the Dec 12 entry groups this under "Diophantine problems"
    (family 383, with the companion Vojta/Bombieri–Lang and effective Zilber–Pink papers), growing
    the repo from 736 to 748 manuscripts (376→379 families).
  - 2026-12-14 (same-day) — https://hexagonmath.org/2612.01760 — Tokuhiro Eto, "Reading OpenAI's
    Proof of the abc Conjecture: Arithmetic Tensor Geometry and the Interplay of Addition and
    Multiplication" — opened directly this session: an independent explanatory reading of the proof
    via the Mason–Stothers-theorem analogy, reports "our own rebuild of the formal proof and its
    re-checking by Lean's kernel and an independent kernel," and gives an explicit low-degree
    example (not in OpenAI's paper) exceeding the classical one-third barrier.
  - 2026-12-13 — https://zenodo.org/records/25135074 — Mark Prizmic, "Erdős Problem #373 and other
    abc consequences proved unconditionally in Lean via OpenAI's abc theorem..." — opened directly
    this session (Zenodo, CERN-hosted): independently compiles OpenAI's Lean abc module (Lean
    v4.34.1, Mathlib `d13f23b7`) and derives further unconditional Lean proofs; explicitly flags
    "OpenAI's proof has not been reviewed by human mathematicians" and "produced with the
    assistance of Claude (Anthropic); not refereed."
  - 2026-12-15 (page "last updated 2026-12-15 14:23 UTC") — https://math.mit.edu/~drew/abc/ —
    Andrew Sutherland's (MIT) independent multi-kernel comparator verification: all four named
    challenges (`ClassicalABC`, `EffectiveABC`, `SharpHigherABC`, `MinimalFourTermException`) PASS
    every check; `#print axioms` confirms all 11 theorems depend only on the three standard axioms.
    Opened and read directly this session.
- notes: 2026-12-14 (daily, seed creation): part of OpenAI's Dec 12 twelve-manuscript batch (see the
  mass-disclosure collection trend's notes); promoted to its own seed given the abc conjecture's
  fame independently clears this ledger's landmark bar (long-standing, celebrated far beyond its own
  subfield) regardless of the batch-producer routing default. Watch for: a human mathematician's own
  correctness read of the argument (distinct from the Lean-kernel-compiles signal); whether the
  explicit constant or the Vojta-inequality machinery draws expert scrutiny; whether this interacts
  with Mochizuki's IUT program or draws comment from number theorists who have weighed in on that
  controversy.
- notes: 2026-12-17 (daily, CONFIDENCE RAISED medium→high — independent third-party verification):
  Andrew Sutherland (MIT — the same credible independent verifier who audited the Alpöge RH/GRH
  claim) ran the full multi-kernel comparator protocol directly on OpenAI's own `openai/math`
  repository (commit `d8a83e95f278`): all four named challenges (`ClassicalABC`, `EffectiveABC`,
  `SharpHigherABC`, `MinimalFourTermException`) PASS every check — sandboxed build, kernel replay
  (Lean's own and lean4lean), and `#print axioms` confirms all 11 theorems depend only on
  `propext`/`Classical.choice`/`Quot.sound` — per
  https://math.mit.edu/~drew/abc/ (page "last updated 2026-12-15 14:23 UTC," opened and read
  directly this session). This is a materially stronger, independent-of-OpenAI verification signal
  than Tokuhiro Eto's exposition alone (already evidenced): a named, credible outside expert's own
  from-scratch kernel audit, the same class of signal that raised the RH/GRH trend's own confidence.
  Still held short of a full human-digested correctness read of the mathematics (the page itself
  notes "whether the statements say what the papers claim is a separate question, not settled by
  these checks") — but satisfies this ledger's "≥2 independent authoritative sources... on concrete
  artifacts" confidence-to-high bar when combined with Eto's reading. last_evidence advances
  2026-12-14 → 2026-12-15.

### OpenAI's claimed proof of Vojta's conjecture and strong Bombieri–Lang for points of bounded degree (family 383)
- stage: seed | confidence: medium | first_seen: 2026-12-14 | last_evidence: 2026-12-14
- what: axis-1 LANDMARK CLAIM, companion to the abc-conjecture trend above (same family 383,
  same Dec-11/12 OpenAI batch). Vojta's conjecture (generalizing the abc conjecture to points of
  bounded degree on varieties) and the (strong) Bombieri–Lang conjecture (finiteness/non-density of
  rational points on varieties of general type) are both decades-old, celebrated open problems in
  Diophantine geometry. OpenAI claims an effective truncated Vojta inequality (explicit exceptional
  set + additive constant for points of bounded degree; a single geometric exceptional locus for
  log-general-type pairs), with applications including STRONG Bombieri–Lang over finitely generated
  characteristic-zero fields — the abc-conjecture proof above specializes this machinery to integer
  triples. MAXIMUM unrefereed-preprint caution, same tier as the abc trend.
- evidence:
  - 2026-12-11 — https://github.com/openai/math/blob/main/preprints/Vojtas-conjecture-and-strong-Bombieri-Lang-December-11-2026/README.md
    — opened directly this session (`raw.githubusercontent.com`): states the result and its
    specialization to the abc conjecture (see companion trend).
  - 2026-12-11 — https://github.com/openai/math/blob/main/preprints/Effective-Zilber-Pink-for-mixed-Shimura-varieties-December-11-2026/README.md
    — same family 383; opened directly this session — an effective form of Zilber–Pink for mixed
    Shimura varieties, adjacent to (but distinct from) this ledger's already-catalogued Tangli
    Ge/hexagonmath Zilber–Pink-for-algebraic-tori claim (`logs/results_catalog.md`).
- notes: 2026-12-14 (daily, seed creation): held as its own trend rather than folded into the
  abc-conjecture trend because Vojta's conjecture/Bombieri–Lang are independently famous,
  long-standing named conjectures in their own right, not merely abc's proof machinery. Watch for
  independent expert engagement (this is a more technical, less broadly-known claim than abc itself,
  so may take longer to draw outside scrutiny).

### OpenAI's claimed resolution of Schanuel's, Leopoldt's, and the Mumford–Tate conjectures via "arithmetic tensor geometry" (family 382)
- stage: seed | confidence: medium | first_seen: 2026-12-14 | last_evidence: 2026-12-14
- what: axis-1 LANDMARK CLAIM cluster, part of the same Dec-11/12 OpenAI batch as the abc-conjecture
  trend above (same Lean library, "arithmetic tensor geometry," ATG — built on OpenAI's Nov-24
  "Euclidean geometry of tensors" complexity-theory work, now turned toward transcendence theory).
  Bundles several independently famous, long-standing (40-65+ year-old) conjectures proved by one
  coherent new technique: SCHANUEL'S CONJECTURE (Lang, 1960s — if $z_1,\dots,z_s\in\mathbb C$ are
  $\mathbb Q$-linearly independent, $\mathrm{trdeg}_{\mathbb Q}\mathbb Q(z_1,\dots,z_s,e^{z_1}
  ,\dots,e^{z_s})\ge s$; implies $e,\pi,\log\pi,e^\pi,\pi^e$ algebraically independent) and its
  p-adic analogue; LEOPOLDT'S CONJECTURE (1962, on the $p$-adic regulator rank of units) and the
  related Gross–Kuz'min conjecture, for EVERY number field and prime; the MUMFORD–TATE CONJECTURE
  for abelian varieties over number fields (1960s, relating $\ell$-adic monodromy to the
  Mumford–Tate group); and algebraic independence of odd zeta values. Each of these is
  textbook-famous in its own subfield and clears this ledger's ≥15-year-and-celebrated landmark bar
  independently of the batch producer's own volume. The Leopoldt/Gross–Kuz'min manuscript's
  introduction explicitly traces the mathematical lineage (Waldschmidt 1981, Kuz'min, Calegari–Mazur
  "weak p-adic Schanuel conjecture") — a well-grounded, not fabricated, problem history.
  MAXIMUM unrefereed-preprint + AI-disclosure-lane caution, same tier as the abc-conjecture trend;
  these are UNREFEREED CLAIMS, not resolved conjectures, until independently checked.
- evidence:
  - 2026-12-11 — https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/README.md
    — opened directly this session (`raw.githubusercontent.com`): states the full conjecture and its
    consequence for $e,\pi$; proof via periods-as-path-integrals and the companion "orbit estimate
    for periods" manuscript.
  - 2026-12-08 (per the manuscript's own internal date; released in the Dec-11/12 batch) —
    https://github.com/openai/math/blob/main/preprints/The-conjectures-of-Leopoldt-and-Gross-Kuzmin-December-11-2026/paper.pdf
    — the 83-page manuscript, opened and read directly this session (`pdftotext`): abstract proves
    algebraic independence of rationally-independent $p$-adic logarithms of algebraic numbers (the
    "weak $p$-adic Schanuel conjecture" of Kuz'min/Calegari–Mazur), deducing both named rank
    conjectures for every number field and prime, plus Gross's $p$-adic $L$-function formulas for
    totally odd Artin representations.
  - 2026-12-11 — https://github.com/openai/math/blob/main/preprints/The-Mumford-Tate-conjecture-for-abelian-varieties-December-11-2026/README.md
    — opened directly this session: claims the connected $\ell$-adic monodromy group equals the
    Mumford–Tate group (after scalar extension) for every prime $\ell$, for abelian varieties over
    number fields, via interpolation at Hecke points.
- notes: 2026-12-17 (daily, independent verification of the Schanuel sub-claim): Andrew Sutherland
  (MIT) ran the full multi-kernel comparator protocol directly on `openai/math`'s Schanuel-family
  challenges (`Schanuel`, `SchanuelDiscrepancies`, `AlgebraicIndependenceEPi`,
  `AlgebraicIndependenceExpPi`, `TranscendentalExpExp`, `ExponentialPowers`, `FourExponentials`,
  `ComplexFourExponentials`, `ComplexLogarithms`): every check that completed PASSES (one check did
  not complete within a resource limit — not a failure — per the page itself), on 5,993 modules /
  1.41M lines. Per https://math.mit.edu/~drew/schanuel/ (page "last updated 2026-12-14 01:05 UTC"),
  opened and read directly this session. This is a strong, credible-third-party verification signal
  for the SCHANUEL sub-claim specifically — the same evidentiary class already used to raise the
  companion abc-conjecture trend's confidence to `high` — but Sutherland's page scope does not cover
  the Leopoldt/Gross–Kuz'min or Mumford–Tate sub-claims, which remain unverified by any outside party;
  confidence held at `medium` for the trend as a whole given that asymmetry. Watch for: a Sutherland-
  style independent check specifically on the Leopoldt/Mumford–Tate manuscripts.
- notes: 2026-12-14 (daily, seed creation): one trend for the whole "family 382" cluster (one
  coherent proof technique, one manuscript family) rather than one trend per conjecture, to avoid
  the kind of trend-count bloat the W46 superseded-bar correction explicitly warned against; the
  p-adic Schanuel conjecture and algebraic-independence-of-odd-zeta-values manuscripts (same family,
  evidence cap reached) are logged in `logs/results_catalog.md` under this same release. Watch for:
  independent expert commentary (Schanuel's and Leopoldt's conjectures are famous enough that
  transcendence-theory/algebraic-number-theory specialists are likely to weigh in quickly); whether
  any gap is found in the "periods as path integrals" technique common to this whole family and the
  abc-conjecture/extended-RH claims.

### AI-claimed counterexample to the invariant subspace problem on ℓ² (Anthropic; unrefereed, contradicts Neville's 2023 claimed proof)
- stage: seed | confidence: medium | first_seen: 2026-12-03 | last_evidence: 2026-12-14
- what: axis-1 LANDMARK CLAIM: the invariant subspace problem for (separable, infinite-dimensional)
  Hilbert space — whether every bounded operator on $\ell^2$ has a nontrivial closed invariant
  subspace — is one of operator theory's oldest and most famous open problems (studied since the
  1930s-40s; Enflo (1976) and Read found counterexamples for general/$\ell^1$ Banach spaces, but
  the Hilbert-space case has resisted resolution for decades and is celebrated well beyond its own
  subfield). This Hexagon preprint claims a NEGATIVE resolution: a bounded operator $T$ on
  $\ell^2$, built as a norm-limit of nilpotent operators on a chain of finite-dimensional spaces,
  whose only closed invariant subspaces are $\{0\}$ and $\ell^2$ itself. EXTREME caution, several
  compounding red flags beyond the usual unrefereed-preprint tier: (1) no individual human author
  is named — the page lists the contributor as "Anthropic" itself; (2) "Human understanding: all
  parts" is claimed but the provenance statement's first-person voice ("I worked through the proof
  by hand... some parts are not intuitive to me") is unattributed to any named person; (3) the
  paper's own reference list cites Neville's 2023 preprint as a claimed PROOF of the invariant
  subspace conjecture FOR separable Hilbert spaces (the opposite conclusion) and does not reconcile
  the two — a direct, unaddressed contradiction with prior literature is a materially stronger
  warning sign than a routine unrefereed claim. Track-don't-adjudicate: this ledger does not referee
  which (if either) is correct, only the vetting outcome.
- evidence:
  - 2026-12-03 (v1) — https://hexagonmath.org/2612.00240 — "A counterexample to the invariant
    subspace problem on ℓ²," contributor "Anthropic," Hexagon preprint with Lean files and a
    Mathlib commit listed, no peer review. Opened directly via `WebFetch` this session
    (hexagonmath `/rss/all` daily batch sweep).
  - 2026-12-04 — https://arxiv.org/abs/2612.05976 — Chen, Cheng, Fang, Hou, "A Construction of
    Bergman Invariant Subspaces with Infinite-Dimensional Gaps": an independent, named-author
    math.FA paper that explicitly builds its construction on "the finite-block method of Claude
    (Anthropic) [6], whose proof we include" — i.e. this group independently reproduced and wrote
    out the proof of the ℓ² counterexample's finite-block technique before re-using it for a
    different (Bergman-space) invariant-subspace question. Opened directly via the arXiv API this
    session (math.AC/FA title-triage).
  - 2026-12-04 — https://arxiv.org/abs/2612.05491 — Krzysztof Leśniewski, "From invariant
    subspaces to universal approximation in optimization": a second, independent math.FA paper
    citing and using "a finite block from the recent construction of Claude (Anthropic)." Opened
    directly via the arXiv API this session.
  - 2026-12-09 — https://arxiv.org/abs/2612.15738 — Badea, Calderaro, Noor, Viana Reis, "Invariant
    convex sets for operators without non-trivial invariant subspaces": a THIRD independent
    math.FA paper, reformulating the invariant-subspace problem via convex sets and explicitly
    building quasinilpotent operators "with no non-trivial closed invariant subspace" from the
    coupled-block construction. Opened directly via the arXiv API this session (math.FA
    category-rotation title-triage).
  - 2026-12-14 — https://arxiv.org/abs/2612.21477 — Terence Tao, "A motivated explanation of the
    negative solution to the invariant subspace problem" (35pp): a Fields-medalist's own technical
    exposition of the construction, "focused on the intuition and the strategic choices behind
    the construction" — opened directly via the arXiv API this session (math.FA category-rotation
    title-triage); Tao also posted a YouTube video "Reading the negative answer to the invariant
    subspace problem" on 2026-12-07 (not itself citable — not a primary source — but corroborates
    the timeline of his engagement, checked via his blog's post list this session).
- notes: 2026-12-03 (daily, seed creation): caught in today's hexagonmath batch sweep (BATCH
  PRODUCERS individual pick, most significant of today's ~50-item batch). Clears the landmark bar
  structurally (a 80-90-year-old, famous-beyond-subfield open problem) but held at confidence
  `low` given the compounding caution flags above, well below this ledger's usual bar even for a
  fresh AI claim. Watch for: (1) any reconciliation with/retraction of Neville's 2023 claim; (2)
  a named human mathematician's own read of the construction; (3) whether Anthropic's own
  research-disclosure channel (anthropic.com/research, already DAILY-tier) ever posts this
  officially (as of this session it does not — same unofficial-personal/no-company-post pattern
  already seen with the Alpöge GRH claim).
- notes: 2026-12-04 (daily): CONFIDENCE RAISED low → medium — within 24h, TWO independent,
  named-author math.FA papers (different author groups, no overlap) have taken the "finite-block
  method" underlying this claim seriously enough to independently re-derive its proof and reuse it
  for their own (different) invariant-subspace constructions — exactly the "named human
  mathematician's own read of the construction" watch item flagged yesterday, materializing fast.
  This is real independent engagement with the TECHNIQUE, not a resolution of the vetting
  question: neither paper addresses or reconciles the still-unresolved contradiction with
  Neville's 2023 claimed proof of the opposite conclusion, and Anthropic's own research-disclosure
  channel still has not posted this officially. Track-don't-adjudicate stands; watch items (1) and
  (3) from yesterday remain open.
- notes: 2026-12-15 (daily): MAJOR independent-engagement escalation, watch item (2) from the
  2026-12-03 note now materializing at the strongest level this ledger tracks: a THIRD independent
  math.FA paper (Badea–Calderaro–Noor–Viana Reis, 12-09) builds further constructions directly on
  the "no non-trivial closed invariant subspace" operator, and — the bigger signal — Terence Tao
  (Fields Medal 2006) personally engaged with the construction closely enough to record a YouTube
  working-through (12-07) and then write his own 35-page technical exposition arXiv paper (12-14)
  explaining its "intuition and strategic choices." An exposition paper by a mathematician of
  Tao's stature, written after working through the construction in detail, is about as strong an
  "independently engaged by experts" signal as this domain produces short of a formal referee
  report — but Tao's paper explains the construction, it does not state he has verified every
  step or that it resolves the Neville-2023 contradiction, so this stays track-don't-adjudicate:
  HELD at confidence `medium` rather than raised to `high` (the hard-rule bar for `high` is ≥2
  independent sources that CORROBORATE correctness, not merely engage with/reuse the technique;
  none of the four independent groups so far has stated the full ℓ² counterexample is verified
  correct, and the unaddressed contradiction with Neville's 2023 claimed proof of the OPPOSITE
  conclusion remains open). Flag for the weekly: if Tao's exposition stands unretracted for another
  week with no correctness objection raised, that is the "sustained multi-week confirmation" the
  hard rule's other `high`-confidence path asks for.

### Unforced finite-time blowup claimed for 3D incompressible Euler and Navier–Stokes (Alpöge–Buckmaster–Coiculescu; a direct Clay Millennium Problem claim)
- stage: seed | confidence: low | first_seen: 2026-11-23 | last_evidence: 2026-11-23
- what: axis-1 LANDMARK CLAIM: Levent Alpöge, Tristan Buckmaster (NYU Courant; 2019 Clay Research
  Award for Navier-Stokes non-uniqueness work with Vlad Vicol — an established, highly credible
  researcher in exactly this area), and Matei P. Coiculescu claim, with heavy AI (Claude)
  assistance, finite-time blowup for the UNFORCED 3D incompressible Euler equations (smooth,
  periodic, divergence-free initial data; bounded velocity, unbounded vorticity at the origin) AND,
  in a companion paper, the UNFORCED 3D incompressible Navier-Stokes equations. The unforced case is
  the one that matters for the Clay Millennium Prize Problem (global existence/smoothness) — a
  materially stronger and more consequential claim than this ledger's already-tracked FORCED-case
  work (Alpöge-Buckmaster's own Sept-2026 Euler/Boussinesq-with-smooth-forcing papers on
  `study_shelf`, and OpenAI's own Sept-2026 forced-Navier-Stokes claim, tracked as evidence on the
  "OpenAI's mass mathematical-results disclosure" trend above). Each paper has an accompanying Lean
  formalization.
- evidence:
  - 2026-11-20 (v1) — https://cims.nyu.edu/~tristanb/cc.pdf — Alpöge, Buckmaster, Coiculescu,
    "Finite-Time Singularity Formation for the Three-Dimensional Euler Equations": opened and read
    directly this session (54pp PDF). Theorem 1.1 constructs an odd divergence-free smooth $u_0$ on
    $\mathbb T^3$ whose maximal classical solution is smooth on $[0,T_*)$, has
    $\int_0^{T_*}\|\nabla u\|_{L^\infty}=\int_0^{T_*}\|\mathrm{curl}\,u\|_{L^\infty}=\infty$, stays
    bounded in velocity, with vorticity magnitude blowing up at the origin while the solution extends
    smoothly away from the origin. Uses Craik-Criminale waves as multi-scale building blocks,
    explicitly contrasted in the paper's own introduction against prior FORCED constructions
    (Córdoba-Martínez-Zoroa et al.) — this paper's construction is unforced by design. Reads as
    genuine, technically serious mathematics with real citations to the standing literature
    (Elgindi; Elgindi-Ghoul-Masmoudi; Chen-Hou; Buckmaster-Vicol). Companion Lean formalization:
    github.com/mcoiculescu/EulerBlowupPublic — opened directly this session (18 stars, 2 forks):
    the repo's own claim is that the main theorem's Lean proof corresponds one-to-one with the
    paper and depends only on the three standard axioms, with ONE explicit, self-reported gap —
    Corollary 8.3 relies on a periodic Beale-Kato-Majda criterion that is NOT itself formalized
    (an acknowledged, bounded hole in the correspondence, not a reported error).
  - 2026-11-20 — https://github.com/tristanbuckmaster/navier-stokes/ — Alpöge, Buckmaster, "Finite-
    time blow-up for the Navier-Stokes equations" (79pp companion paper + Lean-4 formalization,
    ~2,270 files/600,000 lines): repo opened directly this session. States five formal statements
    including Theorem 1.1, Theorem 7.1, Corollary 7.2, and Appendix B via `sorry`-stated
    `Challenge.lean` statements proved in `Solution.lean`; notes the paper's own certificate/hash and
    an interval-arithmetic (128-bit, Arb/FLINT) check are NOT included in the repo and "will be
    released." A patch dated 2026-11-20 changing cell-layer statements had NOT been rebuilt in the
    assembled repo at fetch time — an open, acknowledged loose end.
  - 2026-11-20 — https://terrytao.wordpress.com/2026/11/20/unforced-euler-singularity-unforced-navier-stokes-singularity-and-the-generalized-riemann-hypothesis/
    — Tao's own post (opened directly this session, shared with the GRH trend above) ranks this the
    MOST digested of the three results it reports: the Euler paper read as "technically
    human-readable" with a "broadly clear" strategy following "an expected route: numerically build
    an approximate discretely self-similar solution, then use rigorous perturbation theory to get an
    exact one," though Tao says a professionally-written version "still needs more work." Comments
    raise the Clay Millennium Prize directly; the post itself does not take a position on the prize
    or on correctness.
  - 2026-11-23 — https://terrytao.wordpress.com/2026/11/23/finite-time-singularity-formation-for-the-three-dimensional-euler-equations/
    — a GUEST POST on Tao's blog by co-author Matei P. Coiculescu himself (opened directly this
    session; Tao's own editorial note: "initially written in a different file format and converted
    using AI"), giving a full self-contained exposition of the Euler paper's setup and main
    construction. Visibility/amplification by Tao, NOT independent third-party verification (same
    author, not a new reader) — distinct from Tao's own Nov 20 commentary post above.
- notes: 2026-11-23 (daily, seed creation): HEAVY caution (unrefereed, AI-heavy, days old) but
  materially more credible on its face than a typical self-disclosure, given Buckmaster's own
  track record (2019 Clay Research Award, exactly this subfield) and Tao's "technically
  human-readable" assessment of the Euler paper specifically. Distinguish carefully from this
  ledger's existing OpenAI forced-Navier-Stokes thread: this is a DIFFERENT team, a DIFFERENT
  (unforced) equation, and — if it holds — a direct resolution of the actual Clay Millennium
  Problem, not an adjacent forced variant. Track for: a human-authored exposition (as happened for
  the earlier forced-case work via Zhen Lei's reconstruction, already tracked), any reported Lean
  gap (the acknowledged un-rebuilt 11-20 patch above), and the certificate/hash release promised by
  the Navier-Stokes repo's own README.
- notes: 2026-11-24 (daily): opened the Euler companion repo (github.com/mcoiculescu/EulerBlowupPublic)
  directly this session (see evidence, updated) — one explicit, bounded formalization gap found
  (Corollary 8.3's reliance on an unformalized periodic Beale-Kato-Majda criterion), not a
  correctness bug. No human-authored exposition or referee commentary located yet for either paper
  this session (checked Kalai/Woit/Tao/Baez — none has a new post on this specifically beyond the
  11-20 Tao post already evidenced). Navier-Stokes repo's un-rebuilt patch/certificate status
  unchanged (not re-checked this session; chase next).
  - 2026-11-27 (daily): Tao's blog hosted a guest-post exposition of the Euler paper by co-author
    Coiculescu himself (see evidence, 2026-11-23) — amplifies visibility but is not independent
    verification (same author). last_evidence advances 2026-11-20 → 2026-11-23. No human-authored
    THIRD-PARTY exposition or referee commentary located yet (checked Kalai/Woit/Baez/Hossenfelder
    this session — none has a new post on this specifically). Navier-Stokes repo's un-rebuilt
    patch/certificate status still unchanged (not re-checked this session; chase next). No stage/
    confidence change (`seed`/`low`).
  - 2026-12-11 (daily, vetting-status update): Gil Kalai's 2026-12-09 round-up post ("The
    Sunflower Conjecture, Matrix Multiplication, Factoring, Large-Girth Graphs, and a Million Other
    Things," gilkalai.wordpress.com, opened directly this session) states explicitly that "as of
    December 8, the authors' public repository states that the numerical certificate and its
    interval-arithmetic verification have not been released," concluding "the announced unforced
    breakthrough still awaits a complete public verification" — a THIRD-PARTY (Kalai, an
    independent, credible combinatorics/convexity researcher, not a co-author) confirmation that
    the certificate/hash gap flagged since 2026-11-23 still stands 18 days later, not yet a referee
    outcome but the first non-author commentary located on this specific claim. No stage/confidence
    change (`seed`/`low`); still watching for the certificate release or a third-party technical
    review.
  - 2027-01-01 (daily): CONVERGENCE FLAG, not itself new evidence for this trend: OpenAI disclosed
    (2026-12-31, `github.com/openai/math` family 388) a SECOND, independently-produced claim of
    stable finite-time blowup for unforced 3D Navier-Stokes at every positive viscosity — a
    different method (pressure-feedback-stabilized cascade vs. this trend's vorticity-preparation
    route), different authors, same ~6-week window. See the new "OpenAI's claimed stable
    finite-time blowup..." seed trend below. Two independent groups now target the identical
    headline phenomenon; flagged for the weekly's convergence check (not a merge — distinct
    constructions). No stage/confidence change here (`seed`/`low`); certificate/hash status on
    THIS trend's own claim still not re-checked this session.

### Solution to the Banach-Ulam conjecture (1935) on invariant finitely-additive measures on compact metric spaces
- stage: seed | confidence: medium | first_seen: 2026-11-23 | last_evidence: 2026-06-08
- what: axis-1 DOMAIN-CADENCE LANDMARK: a full resolution of a 1935 conjecture of Stefan Banach and
  Stanisław Ulam (91 years old) — that every compact metric space admits a finitely additive
  probability measure invariant under its congruences — proved via a new geometrization of compact
  metric spaces building on ideas of Banach and Jan Mycielski; the same techniques also resolve a
  related problem of Michel Talagrand. CAPTURE-LEAK/backfill catch: the paper is 5+ months old,
  surfaced only via today's arXiv cross-list sweep.
- evidence:
  - 2026-06-08 — https://arxiv.org/abs/2606.09783 — Grzegorz Tomkowicz, "On some geometrization of
    compact metric spaces: A solution to the Banach-Ulam conjecture." Abstract + author verified via
    direct arXiv page fetch this session (caught via today's 35-category cross-list sweep, math.FA).
    Tomkowicz is co-author (with Stan Wagon) of the standard monograph "The Banach-Tarski Paradox" —
    a recognized specialist in precisely this circle of invariant-measure/paradoxical-decomposition
    problems, raising confidence this is a serious, informed attempt rather than an outsider claim.
- notes: 2026-11-23 (daily, seed creation): long-standing (91y) conjecture bearing two celebrated
  names directly tied to the widely-known Banach-Tarski paradox literature; single-author, unrefereed
  preprint — no outside engagement found yet. Watch for referee/expert commentary.
  - 2026-W49 recalibration (Amendment I version-history spot-check): the tracked preprint is
    actually v2 (updated 2026-11-20), three days BEFORE this trend's own creation — a capture-depth
    gap (the creating session cited it as v1 without checking version history), not a new silent
    revision since last check. No outside engagement signal in v2 beyond what's already on file;
    no change to stage/confidence/last_evidence.

### Bloch's conjecture completed for (anti-)symplectic automorphisms of surfaces with trivial canonical bundle
- stage: seed | confidence: low | first_seen: 2026-11-23 | last_evidence: 2026-11-20
- what: axis-1 LANDMARK (algebraic geometry): proves Bloch's conjecture (1970s; action of
  correspondences/automorphisms on Chow/cycle groups, one of algebraic geometry's central standing
  conjectures) for (anti-)symplectic automorphisms of smooth projective complex K3 surfaces of
  Picard number two — which, combined with the already-known abelian-surface case and the other K3
  cases, SETTLES the full sub-program of Bloch's conjecture for (anti-)symplectic automorphisms of
  smooth projective complex surfaces with trivial canonical bundle. A defined, complete sub-case of a
  famous conjecture, not the fully general conjecture. CAPTURE-LEAK/backfill catch (paper nearly a
  month old, surfaced via today's cross-list sweep).
- evidence:
  - 2026-10-29 (v2 updated 2026-11-20) — https://arxiv.org/abs/2610.39368 — Zaiyuan Chen, Zhiyuan Li,
    "Bloch's conjecture for (anti-)symplectic automorphisms of K3 surfaces." Abstract + authors
    verified via direct arXiv page fetch this session (caught via today's 35-category cross-list
    sweep, math.AG).
- notes: 2026-11-23 (daily, seed creation): completes a well-defined sub-program of a famous,
  long-standing conjecture; unrefereed preprint, no outside engagement found yet.
  - 2026-W48 recalibration (Amendment I version-history spot-check): this trend's single tracked
    preprint (2610.39368) was already at v2 (updated 2026-11-20) when captured on 2026-11-23 — the
    evidence line is corrected to note it; same author/result, no new group. last_evidence advances
    2026-10-29 → 2026-11-20 (the latest dated activity now on file). Not promoted (still a single
    unrefereed preprint, no outside engagement).

### Proof of Chvátal's 1972 conjecture on intersecting families in ideals (Chang–Liu–Liu, extended by Keevash, re-proved by Ellis–Filmus–Friedgut)
- stage: seed | confidence: high | first_seen: 2026-11-24 | last_evidence: 2026-09-23
- what: axis-1 LANDMARK (combinatorics, extremal set theory): resolves Vašek Chvátal's 1972
  conjecture — for any ideal (down-closed family of sets) and any intersecting subfamily of it,
  some element $a$ exists such that the subfamily is no larger than the number of ideal-sets
  containing $a$. 54 years old, long-standing by this ledger's own bar. CAPTURE-LEAK/backfill:
  the original proof is over 2 MONTHS old, only surfaced via today's reading of a Gil Kalai blog
  post flagged "fetched, not yet read" in yesterday's report — a genuine coverage miss (digest
  blogs are swept daily, but the post itself sat unread for 4 days, and the underlying arXiv
  papers for over 2 months before that).
- evidence:
  - 2026-09-16 — https://arxiv.org/abs/2609.19123 — Fan Chang, Hong Liu, Miao Liu, "A proof of
    Chvátal's conjecture via a sharp correlation inequality": the original resolution, building on
    a 2018 correlation-inequality framework of Friedgut–Kahn–Kalai–Keller. Abstract + authors
    verified via direct arXiv API fetch this session.
  - 2026-09-20 — https://arxiv.org/abs/2609.23595 — Peter Keevash, "On Kahn's flow conjecture":
    independently extends the Chang–Liu–Liu proof to the full generality of Kahn's original
    (broader) conjecture, of which Chvátal's is a special case. Abstract + author verified via
    direct arXiv API fetch this session.
  - 2026-09-23 — https://arxiv.org/abs/2609.28404 — David Ellis, Yuval Filmus, Ehud Friedgut,
    "Chvátal's conjecture: a proof from The Book": an independent, simplified re-proof — genuine
    independent-expert engagement confirming the result, not merely restating it. Per Gil Kalai's
    blog (intake, not evidence — followed to the primaries above), this simplification "relied
    primarily on AI," an axis-5 WATCH note (the mathematical RESULT is this ledger's beat, not the
    AI assistance). Abstract + authors verified via direct arXiv API fetch this session.
- notes: 2026-11-24 (daily, seed creation): clears the landmark bar on both independent-engagement
  prongs at once — Keevash's own extension AND Ellis-Filmus-Friedgut's own independent re-proof,
  not merely commentary. Gil Kalai (a leading combinatorialist, uninvolved in either paper) calls
  it a "remarkable breakthrough" (intake, not evidence). Chvátal's own standing $10 prize for a
  solution was paid out (per Kalai's post) — a concrete, if whimsical, confirmation signal.
  Confidence set to `high` at creation (not the usual `medium` default) given the depth of
  independent engagement already on record (an extension plus an independent re-proof, not just
  one). First_seen 2026-11-24 is this ledger's capture date; last_evidence 2026-09-23 is the
  newest primary's own date (backfill precedent, as for this session's other capture-leak catches).
  - 2026-W50 recalibration (Amendment I version-history spot-check): 2609.28404 (Ellis–Filmus–
    Friedgut) found silently revised to v3, updated 2026-10-22 — same authors/result, no new
    independent-engagement signal beyond what's already on file; last_evidence advances
    2026-09-23 → 2026-10-22 (the latest dated activity now on file for this trend). No
    stage/confidence change (`seed`/`high`).

### Claimed proof that VP ≠ VNP over every field (Anthropic-internal Claude research model; hexagonmath, unrefereed)
- stage: seed | confidence: low | first_seen: 2026-11-24 | last_evidence: 2026-11-24
- what: axis-1/5 LANDMARK CLAIM (algebraic complexity theory): claims a resolution of Valiant's
  1979 VP-vs-VNP conjecture — the algebraic analogue of P≠NP — over EVERY field, via a
  superpolynomial ($m^{c(\log m)^{1/3}}$-gate) arithmetic-circuit lower bound for the permanent
  (reals and every field of characteristic ≠2) and, via the Hamiltonian-cycle polynomial, every
  field including characteristic 2. Explicitly does NOT resolve P≠NP itself (algebraic circuits
  are not Boolean circuits). 47 years old, and VP-vs-VNP is celebrated FAR beyond its own
  subfield as the flagship open problem of algebraic complexity theory (taught alongside P-vs-NP
  in every complexity course) — clears the landmark bar on long-standing AND celebrated. MAXIMUM
  hype-skepticism caution: wholly AI-generated (an internal Anthropic research Claude model),
  deposited directly by Anthropic (not an individual researcher) to hexagonmath (explicit
  no-peer-review venue), with a claimed Lean formalization but NO repository link given on the
  page itself to check it. AI-WATCH-LANE: method is AI-discovered, but the RESULT is this radar's
  beat. NOW A TWO-LAB CONVERGENCE: OpenAI's own internal model independently landed on the SAME
  conclusion ~24h later via a completely different witness/method (below) — still two unrefereed
  AI claims, not independent human confirmation, but a materially stronger signal than a single
  lab's claim.
- evidence:
  - 2026-11-23 — https://hexagonmath.org/2611.00954v1 — "VP $\neq$ VNP over every field," `dc:creator`
    Anthropic, 70pp, cs.CC/math.MG/math.RA/cs.LO, CC BY 4.0: opened directly this session via
    hexagonmath's own `/rss/all` feed. States the result "was discovered by an internal research
    Claude model" and "has been formalized in Lean" but gives no formalization repository link;
    page states the writeup mixes human- and AI-written text, "some parts" marked human-understood.
    Cites recent related lower-bound work (Guo arXiv:2609.29568; Kumar-Volk arXiv:2609.34462;
    Sheshadri arXiv:2606.13628/2610.40484; Raz arXiv:2604.22006) as context, none claiming the full
    conjecture.
  - 2026-11-24 — https://github.com/openai/math/blob/main/preprints/Paths-trees-and-grids-separate-Valiants-hierarchy-November-24-2026/paper.pdf
    — OpenAI, "Paths, trees and grids separate Valiant's hierarchy": an INDEPENDENT second proof
    of VP≠VNP over every field, via a different witness (the state-sum polynomial on an n×n grid,
    in VNP, requiring arithmetic circuits of size $n^{\Omega((\log n)^{1/12})}$ — a weaker exponent
    than Anthropic's claim but a self-contained construction that also separates circuits from
    algebraic branching programs (trees) and branching programs from formulas (paths) in the same
    paper. PDF opened directly via `raw.githubusercontent.com` and read (`pdftotext`) this session;
    not yet indexed in `openai/math`'s own `CONTENTS.md` at the time of this check.
- notes: 2026-11-24 (daily, seed creation): caught via hexagonmath's `/rss/all` feed, the same
  surface as yesterday's GRH/Euler-NS story; corroborated as independently significant via Hacker
  News front page same day (301 points, "VP ≠ VNP over Every Field" — intake only). Distinct from
  the Alpöge GRH/Euler-NS cluster (different team: Anthropic's own internal model, not Alpöge's
  personal project) and from the openai/math mass-disclosure trend (different company, different
  disclosure channel: hexagonmath, not github.com/openai). No Lean repository located this session
  despite the claim of formalization — chase directly next session (search hexagonmath's own
  listing and Anthropic's GitHub org for a companion repo) before any confidence change. No
  independent expert engagement found yet beyond the HN front-page attention signal.
- notes: 2026-11-25 (daily): OpenAI's own internal model independently proved the same conjecture
  (above), reported same-day by Gil Kalai ("Claude, and a few hours later ChatGPT, proved that
  VP ≠ VNP" — gilkalai.wordpress.com, 2026-11-24, opened directly this session) — the two-lab,
  two-method convergence this session treats as a corroboration SIGNAL, not a vetting OUTCOME
  (both remain unrefereed AI claims; confidence held `low`). last_evidence advances 2026-11-23 →
  2026-11-24. Watch for: whether either lab's Lean formalization becomes independently checkable,
  and any human-expert reconciliation of the two different lower-bound constructions.
- notes: 2026-12-04 (daily, provenance clarification, no stage/confidence change): OpenAI's own
  `history.md` (opened directly this session) clarifies that an EARLIER OpenAI manuscript, "VP and
  VNP are different" (released 2026-11-23, one day before the already-tracked "Paths, trees and
  grids" paper, same family #379) exists and is "subsumed" by the later hierarchy/circuit-lower-
  bound papers — explicitly NOT a correctness retraction ("the original manuscript remains
  available unchanged"), a supersession by a stronger follow-up, same as a human research group
  publishing a strengthened version. Found via a mathhelm.org thread (t/397) citing this earlier
  manuscript directly; no new independent-expert content there beyond what's already captured.
- notes: 2026-12-09 (daily, independent-exposition note, no stage/confidence change): an expository
  walkthrough at https://www.daniellowengrub.com/blog/2026/11/29/vnp (author "lowdanie," a
  self-described former grad-school researcher in the area; opened directly this session) works
  through the Anthropic/OpenAI constructions in detail, calling the key Balanced Cut Circuit Bound
  an "innocent-looking theorem" with "beautiful ideas" — genuine independent technical engagement,
  but an exposition, not an independent re-verification (it relies on a cited "Euclidean Spectral
  Point Theorem" from a companion preprint rather than re-proving it, and gives no explicit
  correctness verdict). Found via Peter Woit's 2026-12-08 "The Singularity" post. Confidence held
  `low`.

### OpenAI's claimed resolution of the matrix multiplication exponent (ω = 9/4 exactly, unrefereed)
- stage: seed | confidence: low | first_seen: 2026-11-25 | last_evidence: 2026-11-24
- what: axis-1/5 LANDMARK CLAIM (algebraic complexity theory): claims the EXACT value of the
  matrix-multiplication exponent $\omega$ — one of the most famous open problems in theoretical
  computer science, open since Strassen's 1969 $O(n^{2.807})$ algorithm and the subsequent
  decades-long race toward the widely-hoped $\omega=2$. An OpenAI model first established the
  upper bound $\omega\le9/4$ over $\mathbb{C}$ (2026-10-02), independently extended to every field
  by Amanov–van den Berg–Zuiddam (arXiv:2610.30054, a CAPTURE-LEAK catch this session — sitting
  unqueued since 2026-10-21 despite being a genuine independent-expert exposition of an already-
  tracked OpenAI result). A second OpenAI preprint (2026-11-24) now claims the MATCHING LOWER
  BOUND — every formal arithmetic circuit for $n\times n$ matrix multiplication needs at least
  $n^{9/4}/2$ multiplication/division gates — which, combined with the upper bound, would pin
  $\omega=9/4$ EXACTLY and definitively REFUTE the long-hoped $\omega=2$ conjecture. 45+ years old
  and celebrated far beyond theoretical computer science (taught in every algorithms course,
  covered in general-audience science press) — clears the landmark bar on long-standing AND
  celebrated, independently of any AI-watch caution. MAXIMUM hype-skepticism caution: the
  lower-bound claim is HOURS old, wholly AI-generated, unrefereed, from OpenAI's internal model,
  with zero independent engagement yet on the lower bound specifically (only the earlier upper
  bound has independent-expert exposition). AI-WATCH-LANE: method is AI-discovered, the RESULT is
  this radar's beat.
- evidence:
  - 2026-10-02 — https://github.com/openai/math/blob/main/preprints/Matrix-Multiplication-Nine-Fourths-October-2-2026/paper.pdf
    — OpenAI's own upper-bound preprint, $\omega_{\mathbb C}\le9/4$; part of the already-tracked
    Oct-6 mass-disclosure (result-family #107 per `CONTENTS.md`, opened directly this session via
    `raw.githubusercontent.com`).
  - 2026-10-21 (v1; CAPTURE-LEAK, found this session's mechanical check) — https://arxiv.org/abs/2610.30054
    — Alimzhan Amanov, Maxim van den Berg, Jeroen Zuiddam, "Multiplying matrices via polynomials:
    exposition and barriers": an independent exposition of OpenAI's upper-bound proof extending it
    to $\omega_{\mathbb F}\le9/4$ over EVERY field (not just $\mathbb C$), plus new rectangular-
    multiplication bounds and an operational barrier result. Jeroen Zuiddam is an established
    algebraic-complexity/tensor-theory researcher — genuine independent expert engagement. Abstract
    + authors verified via direct arXiv API fetch this session.
  - 2026-11-24 — https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf
    — OpenAI, "The matrix multiplication exponent is nine fourths": the new lower-bound claim
    ($n^{9/4}/2$ gates, formal arithmetic circuits, every field), via a reduction from a
    tensor-network-compression argument to a lower bound for testing list-distinctness. PDF opened
    directly via `raw.githubusercontent.com` and read (`pdftotext`) this session; not yet indexed in
    `openai/math`'s own `CONTENTS.md` at the time of this check.
- notes: 2026-11-25 (daily, seed creation): caught via the Hacker News front page (379 points, 191
  comments, "Matrix Multiplication is Θ(n^2.25)" — intake only; thread itself corrected its own
  title from the submitted "O(n^2.25)" to the accurate "Θ" within the first few comments, and
  clarified the upper bound was already known — the NEW content is the lower bound). No
  independent human engagement with the lower-bound claim specifically found this session (hours
  old at run time) — chase directly next session (MathOverflow, the complexity-theory blogs, any
  Zuiddam/tensor-theory-community reaction). Distinct from the VP≠VNP trend above (different
  problem, same AI-watch skepticism tier) and from the OpenAI mass-disclosure collection trend
  (this result-family's significance, once the lower bound is added, clears the landmark bar on
  its own merits — promoted out per the BATCH PRODUCERS rule, AGENTS.md).

### Resolution of Seymour's Second Neighborhood Conjecture (OpenAI claim + independent human re-proof)
- stage: seed | confidence: medium | first_seen: 2026-11-25 | last_evidence: 2026-11-24
- what: axis-1 LANDMARK (graph theory): Seymour's Second Neighborhood Conjecture (1990, 36 years
  old) — every nonempty finite oriented graph has a vertex whose second out-neighborhood is at
  least as large as its first — is a flagship, widely-known open problem in graph theory (dozens
  of partial-progress papers over three decades, e.g. Fisher's tournament case 1996, Chen-Shen-Yuster
  2003). An OpenAI model proved it in full (part of the already-tracked Oct-6 mass disclosure,
  result-family #173, Lean-formalized per the repo); a short INDEPENDENT human proof, by a team
  including leading combinatorialist Stéphan Thomassé, landed 2026-11-24 — the same
  OpenAI-claim-plus-independent-human-exposition pattern that already promoted the Propeller and
  Harary–Hill conjectures to their own trends. Clears the landmark bar: long-standing AND now
  independently engaged (re-proved, not merely expounded) by experts.
- evidence:
  - 2026-09-23 — https://github.com/openai/math/blob/main/preprints/A-proof-of-Seymours-second-neighborhood-conjecture-September-23-2026/paper.pdf
    — OpenAI's own proof (result-family #173 per `CONTENTS.md`, opened directly this session via
    `raw.githubusercontent.com`): "every nonempty finite oriented graph has a vertex with at least
    as many vertices at directed distance exactly two as at directed distance one," Lean-formalized
    (`lean/docs/173.md`).
  - 2026-11-24 — https://arxiv.org/abs/2611.32872 — Romain Bourneuf, Pierre Charbit, Samuel Coulomb,
    Stéphan Thomassé, "A short proof of Seymour's Second Neighborhood Conjecture": an independent
    alternative proof, explicitly building on OpenAI's reduction but supplying a different core
    argument. Abstract + authors verified via direct arXiv API fetch this session (math.CO
    title-triage, "conjecture" keyword hit).
- notes: 2026-11-25 (daily, seed creation): caught via today's math.CO title-triage sweep; cross-
  checked against `openai/math`'s own `CONTENTS.md` to confirm the OpenAI priority claim before
  seeding. No outside commentary (Tao/Kalai/Gowers/Baez) found yet — chase next session.

### Resolution of the Spielman-Teng conjecture on random sign matrices (He–Cheng, exact form)
- stage: seed | confidence: medium | first_seen: 2026-11-25 | last_evidence: 2026-11-24
- what: axis-1 LANDMARK (random matrix theory / theoretical computer science): the Spielman-Teng
  conjecture (2002, smoothed analysis of condition numbers) predicts
  $\mathbb P(\sigma_{\min}(A)\le\varepsilon n^{-1/2})\le\varepsilon+e^{-cn}$ for an $n\times n$
  random sign matrix $A$. Sah–Sahasrabudhe–Sawhney (arXiv:2405.20308, GAFA 2025, verified via
  direct arXiv API fetch this session) resolved it only up to a $(1+o(1))$ factor for general
  subgaussian entries. This new, purely human-authored paper proves the EXACT inequality (no
  $(1+o(1))$ fudge) specifically for random sign matrices — closing the gap and fully resolving the
  conjecture as originally stated. 24 years old; Spielman (Rolf Nevanlinna Prize 2010, for
  smoothed analysis) and this conjecture are celebrated well beyond random matrix theory, cited
  across numerical linear algebra and theoretical computer science. NOT an AI-watch item — ordinary
  human mathematics, standard unrefereed-preprint caution only.
- evidence:
  - 2024-05-30 — https://arxiv.org/abs/2405.20308 — Ashwin Sah, Julian Sahasrabudhe, Mehtaab
    Sawhney, "On the Spielman-Teng Conjecture": resolves the conjecture up to a $(1+o(1))$ factor
    for iid subgaussian entries. Abstract + authors + date verified via direct arXiv API fetch
    this session (context/background, not itself the new result).
  - 2026-11-24 — https://arxiv.org/abs/2611.32090 — Hengzhi He, Guang Cheng, "The smallest singular
    value of a random sign matrix: the Spielman-Teng conjecture": proves the exact bound for all
    $\varepsilon\ge0$, plus a first-order improvement in an intermediate regime. Abstract + authors
    verified via direct arXiv API fetch this session (math.PR title-triage, conjecture-name keyword
    hit).
- notes: 2026-11-25 (daily, seed creation): caught via today's math.PR title-triage sweep; the
  2024-2025 partial-resolution context (Sah-Sahasrabudhe-Sawhney) was found via a follow-up
  `WebSearch` this session to confirm the new paper genuinely closes an open gap rather than
  duplicating prior work — standard unrefereed-preprint caution (days old, no outside engagement
  yet). Chase next session for any community reaction.

### Alpöge–Smith's AI-assisted disproof of the Loewner and Carathéodory conjectures (capture-leak backfill)
- stage: seed | confidence: medium | first_seen: 2026-11-26 | last_evidence: 2026-11-25
- what: axis-1 LANDMARK, CAPTURE-LEAK BACKFILL (differential geometry): the Carathéodory conjecture
  (every closed, convex, sufficiently smooth surface in $\mathbb R^3$ has at least two umbilic
  points) was attributed to Carathéodory by Hamburger at a 1924 Berlin Mathematical Society
  session — 102 years old — and, with the Willmore (proved 2013, Brendle) and Lawson (proved 2014,
  Marques–Neves) conjectures, is one of the "three obdurate conjectures of differential geometry"
  (Osserman's 1980s naming, confirmed via Guilfoyle's own survey arXiv:2502.11716, opened this
  session) — the last of the three still open. Levent Alpöge (Anthropic/Harvard) announced an
  explicit smooth ($C^\infty$, non-real-analytic) counterexample via an online post on 2026-08-19,
  crediting John-Paul Smith and noting AI use — this disproves BOTH the Loewner conjecture (umbilic
  index $\le1$) and, via the index-sum-equals-2 argument on a closed convex surface, Carathéodory's
  conjecture, in that regularity class. Naoya Ando and Masaaki Umehara (established differential
  geometers) independently gave a simpler, self-contained reconstruction confirming the index-2
  umbilic construction exists. IMPORTANT CAVEAT, tracked not adjudicated: Guilfoyle–Klingenberg
  have a long-standing (since 2008) claimed PROOF that the conjecture is TRUE for
  $C^{3+\alpha}$-smooth convex surfaces (arXiv:1207.5994, still being revised as of this session's
  fetch) — the apparent conflict may resolve via the differing regularity classes ($C^\infty$-but-
  not-real-analytic vs. $C^{3+\alpha}$) rather than a direct contradiction; this ledger's own
  capture-leak (missed for ~99 days since the original announcement) found via today's Amendment J
  full-abstract pass on math.DG.
- evidence:
  - 2026-10-25 (v2 2026-11-25) — https://arxiv.org/abs/2610.34036 — Naoya Ando, Masaaki Umehara, "A
    simple construction of smooth counterexamples to the Loewner and Carathéodory conjectures" —
    PDF opened directly (`raw`/`pdftotext`) this session. States in its own introduction: "Alpöge
    recently announced smooth counterexamples to the Loewner and Carathéodory conjectures in an
    online post. In the announcement, he credits John-Paul Smith and notes the use of AI." Gives an
    independent, simpler trigonometric-function construction realizing the same index-2 isolated
    umbilic on a strictly convex closed regular surface, self-contained with regard to existence.
  - 2012-07-25 (latest version fetched 2026-11-26) — https://arxiv.org/abs/1207.5994 — Brendan
    Guilfoyle, Wilhelm Klingenberg, "An index bound for smooth umbilic points": claims the local
    index of an isolated umbilic point on a $C^{3+\alpha}$-smooth convex surface is less than two
    (i.e. the conjecture is TRUE in that regularity class) via a Riemann–Hilbert boundary-value
    co-kernel argument ("totally real blow-up"). Abstract + authors verified via direct arXiv API
    fetch this session — cited here as the standing counter-claim/vetting-status context, not as
    corroborating evidence for the disproof.
- notes: 2026-11-26 (daily, seed creation): caught via today's Amendment J full-abstract pass on
  math.DG (title-blind: "A simple construction of smooth counterexamples..." carries no
  conjecture-resolution keyword hit under the standing title-triage regex). A genuine ~99-day
  capture-leak — the original 2026-08-19 announcement was never staged or queued. The original
  announcement itself is social media (not evidence per the hard rules); cited here only via what
  the primary arXiv paper's own introduction states about it. FLAG "unrefereed preprint — claim"
  for the Alpöge/Smith side; the Guilfoyle–Klingenberg side is itself a 14-years-unpublished claim.
  Chase next session: any mathematician's public reconciliation of the two regularity classes;
  whether Guilfoyle–Klingenberg respond to the new counterexample.

### Yunhao Sun's claimed resolution of the Tate conjecture for finite fields (positive characteristic, unrefereed)
- stage: seed | confidence: low | first_seen: 2026-11-26 | last_evidence: 2026-11-26
- what: axis-1 LANDMARK CLAIM (arithmetic/algebraic geometry): claims a full proof of the Tate
  conjecture for finite fields (Tate, 1963 — 63 years old; part of the same circle of ideas as the
  Hodge/Mordell-Weil/BSD family, a core conjecture of arithmetic geometry, unquestionably celebrated
  far beyond its own subfield). The one-page note reduces the claim to two known equivalences due
  to Bruno Kahn (the Tate conjecture for a finite field $\Leftrightarrow$ a map of motivic
  complexes is an isomorphism $\Leftrightarrow$ a right-adjoint realisation functor lands in
  $DM^{\mathrm{eff}}_{\mathrm{\acute et}}$) and claims to establish the latter via the
  Dwyer–Greenlees equivalence between $\ell$-completed and $\ell$-torsion objects. MAXIMUM
  hype-skepticism caution: solo author, extremely terse (note-style) writeup, v1 submitted
  2026-11-20 and v2 posted HOURS before this session; the author's five other arXiv papers (checked
  this session) span information theory, PDE/MHD stability, single-particle-trajectory statistics,
  and photoacoustic tomography — no prior algebraic/arithmetic-geometry track record, a notable
  provenance anomaly for a claim of this depth. Zero independent engagement found this session.
- evidence:
  - 2026-11-20 (v1; v2 2026-11-26) — https://arxiv.org/abs/2611.28178 — Yunhao Sun, "The Tate
    Conjecture in Positive Characteristic" — abstract, author, and version dates verified via
    direct arXiv API fetch this session (math.NT/math.AG title-triage keyword hit, "Conjecture").
- notes: 2026-11-26 (daily, seed creation): caught via today's full arXiv title-triage sweep. This
  ledger already tracks several genuine PARTIAL Tate-conjecture results (abelian fourfolds,
  ordinary Calabi-Yau threefolds, integral Hodge/Tate via weak approximation — see
  `observation_queue`) — this claim is categorically larger (the FULL conjecture for finite fields,
  not a restricted case). FLAG "unrefereed preprint — claim," maximum caution given the
  cross-field authorship anomaly. Chase next session: any outside reaction (Tao/Kalai/
  MathOverflow/arithmetic-geometry specialists); whether a v3 retraction or correction appears.

### Tangli Ge's claimed resolution of the Zilber–Pink conjecture for algebraic tori (hexagonmath, unrefereed)
- stage: seed | confidence: low | first_seen: 2026-11-26 | last_evidence: 2026-11-26
- what: axis-1 LANDMARK CLAIM (Diophantine / unlikely-intersections geometry): claims the FULL
  Zilber–Pink conjecture for arbitrary irreducible subvarieties of algebraic tori
  $\mathbb G_m^n$ over $\mathbb C$ — every irreducible subvariety has only finitely many maximal
  atypical (optimal) components. Independently proposed by Zilber and Pink around 2005 (21 years
  old), a leading, actively-studied conjecture generalizing Manin–Mumford and Mordell–Lang,
  extensively surveyed in arithmetic/Diophantine geometry. Confirmed via `WebSearch` this session
  that the GENERAL torus case (beyond curves) remains open in the recent literature: Habegger–Pila's
  unconditional result and Maurin's theorem cover only CURVES in tori/abelian varieties, not
  arbitrary subvarieties — so this claim, if correct, closes a known-open case rather than
  reproving settled ground. MAXIMUM hype-skepticism caution: unrefereed hexagonmath submission
  (explicit no-peer-review disclaimer, same caution tier as arXiv), solo author, hours old at
  discovery, zero independent engagement found this session.
- evidence:
  - 2026-11-26 — https://hexagonmath.org/2611.01093v1 — Tangli Ge, "The Zilber–Pink conjecture for
    algebraic tori" — opened directly via hexagonmath's `/rss/all` feed this session; `dc:creator`
    Tangli Ge, posted 2026-11-26 01:15 UTC.
- notes: 2026-11-26 (daily, seed creation): caught via today's hexagonmath `/rss/all` sweep,
  followed by a `WebSearch` to confirm the torus case's open status before seeding (per the hard
  rule against guessing significance). FLAG "unrefereed preprint — claim." Chase next session for
  any outside reaction from the Diophantine-geometry community (Habegger, Pila, Masser, Zannier,
  Scanlon are the field's natural reviewers).

### OpenAI's claimed disproof of the polynomial Hirsch conjecture
- stage: seed | confidence: medium | first_seen: 2026-11-26 | last_evidence: 2026-11-24
- what: axis-1 LANDMARK CLAIM (combinatorial optimization / polytope theory): Hirsch (1957, 69 years
  old) conjectured a $d$-dimensional polyhedron with $n$ facets has graph diameter at most $n-d$;
  Santos (2010/2012, published in the Annals of Mathematics) disproved that exact bound, but left
  open whether SOME polynomial in $n$ still bounds the diameter — the "polynomial Hirsch
  conjecture," independently confirmed this session (via a July-2026 arXiv survey, Black–Xue,
  "Any Proof of Polynomial Hirsch Must be Completely Incoherent") to remain "among the most
  notorious and well studied problems in polyhedral theory," closely tied to simplex-method
  complexity. This new OpenAI preprint constructs bounded simple rational polytopes with $n$ facets
  whose graph diameter grows faster than every fixed power of $n$ (dimension growing only
  $n^{o(1)}$) — a full disproof. Part of the already-tracked OpenAI mass-disclosure collection;
  PROMOTED OUT to its own seed per the BATCH PRODUCERS rule (same pattern as the already-promoted
  matrix-multiplication-exponent and Seymour's-SNC trends), since this result clears the landmark
  bar (long-standing AND celebrated) on its own merits. MAXIMUM hype-skepticism caution: 2 days old,
  wholly AI-generated, unrefereed, zero independent engagement found this session beyond the HN
  front-page attention signal.
- evidence:
  - 2026-11-24 — https://github.com/openai/math/blob/main/preprints/Superpolynomial-graph-diameter-of-simple-polytopes-November-24-2026/paper.pdf
    — OpenAI, "Superpolynomial graph diameter of simple polytopes": Theorem 1.1, for every
    $s(n)=n^{o(1)}$ a family of bounded simple rational polytopes with $n$ facets, dimension
    $n^{o(1)}$, and $s$-move diameter $n^{\omega(1)}$; taking $s(n)=1$ disproves the polynomial
    Hirsch conjecture. PDF opened directly via `raw.githubusercontent.com` and read (`pdftotext`)
    this session.
- notes: 2026-11-26 (daily, seed creation): caught via Hacker News front page ("The polynomial
  Hirsch conjecture is false," 144 points). Same openai/math disclosure channel and Nov-24 release
  cluster as the already-tracked matrix-multiplication-exponent and VP≠VNP trends. Gil Kalai (a
  leading voice on Hirsch-conjecture-adjacent convexity/combinatorics) has posted nothing on this
  per his feed checked today — chase his blog specifically next session, along with any
  polytope-theory specialist reaction.
  - 2026-11-30 (daily, confidence raise low→medium): closes the above chase — Gil Kalai's
    2026-11-28 post ("The Polynomial Hirsch Conjecture Is False and Other Big News on Linear
    Programming," https://gilkalai.wordpress.com/2026/11/28/the-polynomial-hirsch-conjecture-is-false-and-other-big-news-on-linear-programming/,
    opened directly this session) gives a detailed technical walk-through of Theorem 1 (the
    diameter lower bound), quotes Ilan Adler noting the disproof does NOT rule out a strongly
    polynomial vertex-following LP algorithm, and reports Jesus De Loera is organizing an online
    seminar specifically to study the result. This is genuine independent expert engagement (not
    yet endorsement of correctness) — raises confidence `low`→`medium` per the landmark bar's
    "independently engaged by experts" prong; `high` still requires a second independent
    authoritative source or sustained confirmation. Watch for: De Loera's seminar outcome.
  - 2026-12-01 (daily, capture-leak correction): the same Kalai post (read in full again this
    session via a `mathhelm.org` re-heal) was itself titled "...and Other Big News on Linear
    Programming" — it independently engages a SEPARATE, companion claim from the same result
    family (the "Strongly polynomial linear programming" manuscript, resolving Smale's ninth
    problem) that the 11-30 session's capture missed; promoted to its own seed trend today (see
    "OpenAI's claimed resolution of Smale's ninth problem" below) rather than folded in here, since
    it is a distinct theorem statement with its own fame/history independent of the Hirsch result.

### Google Cogentic's unconditional classical algorithms for integer factorization and discrete logarithm
- stage: seed | confidence: low | first_seen: 2026-11-26 | last_evidence: 2026-11-25
- what: axis-1/5 LANDMARK CLAIM (algorithmic/computational number theory): a FOURTH AI-lab
  math-disclosure channel (after OpenAI, Anthropic, Epoch AI) — Google Research/DeepMind's
  "Cogentic" multi-agent theorem-proving orchestrator (arXiv:2609.40324, 2026-09-30) — released a
  same-day (2026-11-25) six-paper batch including two companion unconditional classical algorithms:
  (a) integer factorization in time $L_N[1/3,O(1)]$, closing the 34-year-old (1992) gap between
  Lenstra–Pomerance's rigorous $L_N[1/2,1]$ bound and the heuristic General Number Field Sieve's
  conjectural $1/3$ exponent — now proved WITHOUT unproven number-theoretic hypotheses (every prime
  factor certified via AKS primality testing); (b) discrete logarithms in finite fields of fixed
  characteristic in sub-quasi-polynomial time, improving unconditionally on Kleinjung–Wesolowski
  (2022)/Lido (2026)'s quasi-polynomial algorithms. Integer factorization is among the most famous
  problems in computational number theory (the basis of RSA); both results, if correct, close
  long-standing, celebrated gaps between heuristic and unconditional bounds. MAXIMUM
  hype-skepticism caution: brand-new disclosure channel (first sighting this ledger), wholly
  AI-generated (a multi-agent system, not a named human author), unrefereed, zero independent
  engagement found this session. SOURCE-DISCOVERY: staging
  `github.com/google-research/google-research` (the `cogentic_research_papers` directory) as a new
  AI-watch-lane candidate — see `SOURCES.md`.
- evidence:
  - 2026-11-25 — https://github.com/google-research/google-research/blob/master/cogentic_research_papers/integer_factorization/paper.pdf
    — Cogentic, "Unconditional Integer Factorization in Time $L_N[1/3,O(1)]$": Las Vegas algorithm,
    worst-case expected time $L_N[1/3,105]$, workspace $L_N[1/3,40]$, explicit finite constants,
    "relies on no unproven hypotheses." PDF opened directly (`raw.githubusercontent.com`/`pdftotext`)
    this session.
  - 2026-11-25 — https://github.com/google-research/google-research/blob/master/cogentic_research_papers/discrete_logarithm/paper.pdf
    — Cogentic, "Discrete Logarithms in Finite Fields of Fixed Characteristic in Sub-Quasi-Polynomial
    Time": unconditional Las Vegas algorithm, worst-case expected time $(pn)^{o(\log n)}$,
    improving on Kleinjung–Wesolowski (2022) and Lido (2026)'s quasi-polynomial bounds. PDF opened
    directly this session.
  - 2026-11-25 — https://github.com/google-research/google-research/blob/master/cogentic_research_papers/deterministic_factoring_l34/paper.pdf
    — Cogentic, "Unconditional Deterministic Subexponential Integer Factoring and Quadratic
    Nonresidue Construction": a DETERMINISTIC companion to the Las Vegas factoring result above —
    every composite $N\ge4$ factored deterministically in worst-case bit complexity
    $O(\exp(3(\ln N)^{3/4}))=L_N[3/4,o(1)]$ (zero randomness, zero unproven hypotheses), plus a
    deterministic quadratic-nonresidue construction surpassing the Burgess (1957/63)/Vinogradov
    (1927) exponential barrier. CAPTURE-LEAK fix: part of the same 2026-11-25 six-paper batch as
    this trend's other two evidence lines but missed when the trend was created yesterday (only 2
    of the 6 papers were individually triaged per the BATCH PRODUCERS 5-item cap) — found this
    session by re-opening the batch's own README. PDF opened directly via `raw.githubusercontent.com`
    + `pdftotext` this session.
- notes: 2026-11-26 (daily, seed creation): caught via Hacker News front page ("Google releases
  Cogentic papers on integer factorization, discrete logs and more," 473 points). Four further
  companion results in the same Nov-25 batch (a log-rank-conjecture exponent improvement, edge
  reconstruction, bimatrix Nash, plus two Nov-18/23 items on prophet inequalities/fictitious play)
  queued separately below the landmark bar — see `observation_queue`; triaged per the BATCH
  PRODUCERS rule (5-item cap on individual triage, most significant first — these two factoring/
  dlog results chosen as by far the most significant). Chase next session: any independent
  cryptography/computational-number-theory community reaction to the factoring claim specifically
  (the most consequential of the two if correct — it would be new, citable progress on a question
  of direct relevance to RSA's security foundations).
  - 2026-11-27 (daily, capture-leak fix): re-opened the Nov-25 batch's own README and found a
    THIRD on-theme paper missed yesterday — the deterministic factoring/quadratic-nonresidue
    companion (see evidence above), directly on this trend's own landmark sub-theme rather than a
    separate below-bar item. Appended as evidence (cap 3/10, no rotation needed). last_evidence
    unchanged (2026-11-25 — same batch date). No stage/confidence change (`seed`/`low` — still zero
    independent engagement found). The other four companion results (log-rank, edge reconstruction,
    bimatrix Nash, prophet-inequalities/fictitious-play) remain correctly queued below-bar.

### Proof of Tutte's Snark Conjecture (1966) — and a new proof of the Four Color Theorem
- stage: seed | confidence: medium | first_seen: 2026-11-30 | last_evidence: 2026-08-24
- what: axis-1 LANDMARK, CAPTURE-LEAK BACKFILL (~98 days stale): a full proof of Tutte's 1966
  three-edge-coloring ("snark") conjecture — every snark (a 2-connected cubic graph with no
  3-edge-coloring other than the trivial exceptions) reduces to the Petersen graph by edge
  deletion/contraction — via the equivalent statement that every 2-connected APEX cubic graph
  (planar plus one vertex) is 3-edge-colorable. The proof is constructive (an $O(n^2)$-time
  reducibility/discharging procedure) and explicitly GENERALIZES the proof technique of the Four
  Color Theorem (also computer-checked, 633 cases for 4CT vs. 915 here) — i.e. this is also a new,
  independent proof route to 4CT itself. Named, credentialed human authors (Ken-ichi Kawarabayashi
  and Bojan Mohar are established graph theorists with long 4CT/structural-graph-theory records);
  the paper's own abstract discloses that generative-AI reconstructions from its pseudocode were
  used only as an ADDITIONAL reproducibility check on the computer verification, not as part of
  the mathematical proof itself. Clears the landmark bar on both prongs: long-standing (60 years,
  ≥15) AND independently engaged by a non-author expert (John Baez's 2026-11-29 exposition on his
  Azimuth blog, which also supplies the 4CT-implication argument).
- evidence:
  - 2026-08-24 — https://arxiv.org/abs/2608.22870 — Inoue, Kawarabayashi, Matsuo, Miyashita,
    Mohar, Sonobe, "Three-edge-coloring apex cubic graphs": abstract + author list + date verified
    via direct arXiv abstract-page fetch this session.
- notes: 2026-11-30 (daily, seed creation + capture-leak backfill): found via John Baez's Azimuth
  blog post "The Snark Conjecture" (2026-11-29, opened directly this session), which names and
  links the paper; the paper itself (arXiv:2608.22870, submitted 2026-08-24) sat uncaptured for
  ~98 days — a title-blind miss, since neither "snark" nor "Tutte" nor a conjecture-keyword appears
  in the title ("Three-edge-coloring apex cubic graphs"), only in the abstract. No formal referee
  report or further independent commentary found this session beyond Baez's exposition (confidence
  `medium`, not `high`: one non-author expert's exposition, not yet 2 independent authoritative
  sources or sustained multi-week confirmation). Watch for: journal acceptance; any structural-
  graph-theory community reaction beyond Baez.

### OpenAI's claimed resolution of Smale's ninth problem (strongly polynomial-time linear programming)
- stage: seed | confidence: medium | first_seen: 2026-12-01 | last_evidence: 2026-11-24
- what: axis-1 LANDMARK CLAIM (optimization / theoretical computer science), CAPTURE-LEAK BACKFILL
  (~7 days stale): Smale's ninth problem (Steve Smale's 1998 "Mathematical Problems for the Next
  Century" list; the question itself traces to Megiddo and, for real-valued data, Tarjan) asks for
  a STRONGLY polynomial-time algorithm for linear programming — one whose number of arithmetic
  steps is polynomial in the numbers of variables/constraints alone, with no dependence on the bit
  length of the input (unlike Khachiyan's 1979 ellipsoid method or Karmarkar's 1984 interior-point
  method, both polynomial only in bit length). This OpenAI preprint (same Nov-24 release/result
  family as the already-tracked polynomial-Hirsch-conjecture disproof below — the two are companion
  manuscripts in one result family) claims a deterministic strongly polynomial algorithm for LP
  over arbitrary real coefficients (also yielding strongly polynomial convex quadratic programming,
  and a strongly polynomial algorithm for deterministic finite turn-based perfect-information
  mean-payoff/stochastic games — Gil Kalai's "Backgammon is in P" framing, resolving a question he
  posed on his blog in 2011). Independently engaged the SAME DAY it was released: Gil Kalai (who
  ran two Polymath projects directly on LP-diameter/complexity questions) devoted a detailed blog
  post to it, situating it against Megiddo/Tarjan/Smale's original question and reporting Jesus De
  Loera is organizing a seminar to study it; Ilan Adler's commentary (quoted in the same post) adds
  substantive technical engagement. Clears the landmark bar on both prongs: long-standing (1998,
  28 years, predates even Smale by Megiddo's 1980s question) AND celebrated/independently engaged.
  MAXIMUM hype-skepticism caution nonetheless: a 7-day-old, wholly AI-generated, unrefereed claim —
  track the vetting outcome, not the claim.
- evidence:
  - 2026-11-24 — https://github.com/openai/math/blob/main/preprints/Strongly-polynomial-linear-programming-November-24-2026/paper.pdf
    — OpenAI, "Strongly polynomial linear programming": Theorem 1, a deterministic strongly
    polynomial algorithm for LP over arbitrary real coefficients, answering Smale's ninth problem;
    also gives strongly-polynomial convex QP and strongly-polynomial/polynomial-bit algorithms for
    deterministic/stochastic perfect-information mean-payoff games. PDF opened directly via
    `raw.githubusercontent.com` and read (`pdftotext`) this session.
  - 2026-11-28 — https://gilkalai.wordpress.com/2026/11/28/the-polynomial-hirsch-conjecture-is-false-and-other-big-news-on-linear-programming/
    — Gil Kalai, "...and Other Big News on Linear Programming": independent exposition of Theorem 2
    (strongly polynomial LP) and Theorem 3 (strongly polynomial stochastic-game solving), with
    historical context (Khachiyan 1979, Karmarkar 1984, his own 2011 "Is Backgammon in P?" post)
    and Ilan Adler's commentary; reports Jesus De Loera is convening a seminar. Opened directly
    this session.
- notes: 2026-12-01 (daily, seed creation + capture-leak backfill): this result sat uncaptured for
  ~7 days despite the 2026-11-30 daily having READ Kalai's blog post in full (it captured only the
  post's Hirsch-conjecture half, missing that the post's own title — "...and Other Big News on
  Linear Programming" — flagged a second, separate, arguably bigger claim) — a genuine capture
  leak, found this session via a `mathhelm.org` full read (newly re-healed this session, see
  `logs/strategy_notes.md`) surfacing the companion thread directly. Also surfaces a candidate
  THIRD sub-result (Backgammon/stochastic-perfect-information-games) from the same paper, folded in
  here rather than split out (same theorem statement, same evidence). Watch for: De Loera's seminar
  outcome; any further specialist (LP-complexity / combinatorial-optimization) commentary beyond
  Kalai/Adler.

### OpenAI's claimed resolution of the Erdős–Rado sunflower conjecture
- stage: seed | confidence: medium | first_seen: 2026-12-01 | last_evidence: 2026-11-24
- what: axis-1 LANDMARK CLAIM (extremal combinatorics), CAPTURE-LEAK BACKFILL (~7 days stale): the
  Erdős–Rado sunflower conjecture (1960) asks whether, for each fixed number of petals $r$, the
  largest family of $k$-element sets containing no $r$-sunflower is bounded by $B_r^k$ for a
  constant $B_r$ depending only on $r$ (not $k$) — i.e. a bound EXPONENTIAL in $k$ with a FIXED
  base, sharpening the classical $k!(r-1)^k$ bound. (The 2019 Alweiss–Lovett–Wu–Zhang near-
  exponential bound, widely covered including by Quanta, was itself treated as a major breakthrough
  without fully resolving the fixed-base form.) This OpenAI preprint claims a full proof, with an
  explicit bound $\log B_r = O((\log r)^4(\log\log(2r))^{5/2})$. Part of the same Nov-24 release
  bundle (result family) as the already-tracked matrix-multiplication-exponent trend (the bundling
  paper, "Euclidean tensor geometry and its applications to complexity and combinatorics," packages
  the sunflower bound alongside the $\omega=9/4$ claim and circuit-lower-bound claims; see that
  trend). Independently engaged the SAME DAY: Gil Kalai — who personally ran Polymath10 (2015/2016)
  specifically on this conjecture — states on his blog that "[t]he Erdos-Rado sunflower conjecture
  that we tried to solve in Polymath10 is correct!", crediting the Nov-24 OpenAI release. Clears the
  landmark bar: long-standing (66 years, ≥15) AND celebrated (one of extremal combinatorics' most
  famous open problems) AND independently engaged by a non-author expert with direct personal
  history on the exact question. MAXIMUM hype-skepticism caution: a 7-day-old, wholly AI-generated,
  unrefereed claim — Kalai's post endorses the PROBLEM'S significance and his own history with it,
  not (yet) a line-by-line verification of the proof.
- evidence:
  - 2026-11-24 — https://github.com/openai/math/blob/main/preprints/An-exponential-bound-for-sunflowers-November-24-2026/paper.pdf
    — OpenAI, "An exponential bound for sunflowers": Theorem 1.1, for every $r\ge3$ a family of
    distinct sets of size $\le k$ with no $r$-sunflower has at most $B_r^k$ members, $B_r$
    depending only on $r$ — the fixed-petal sunflower conjecture of Erdős and Rado. PDF opened
    directly via `raw.githubusercontent.com` and read (`pdftotext`) this session.
  - 2026-11-28 — https://gilkalai.wordpress.com/2026/11/28/the-polynomial-hirsch-conjecture-is-false-and-other-big-news-on-linear-programming/
    — Gil Kalai's post names this as resolving "both problems" he posed in Polymath3/Polymath10,
    linking directly to this paper for the sunflower half. Opened directly this session (same post
    as the Smale's-ninth-problem trend above — a single post independently engaging THREE distinct
    landmark claims from the same Nov-24 batch).
- notes: 2026-12-01 (daily, seed creation + capture-leak backfill): found via the same `mathhelm.org`
  re-heal (see the Smale's-ninth-problem trend above) and confirmed directly against
  `github.com/openai/math`'s own `CONTENTS.md` (result family #379). Distinct from, but bundled in
  the same source family as, the already-tracked matrix-multiplication-exponent trend (ω=9/4) — a
  one-line cross-reference added there. Watch for: any extremal-combinatorics specialist reaction
  beyond Kalai; whether Alweiss/Lovett/Wu/Zhang or other 2019-breakthrough authors comment.

### Resolution of the Manickam–Miklós–Singhi conjecture (1988)
- stage: seed | confidence: medium | first_seen: 2026-12-02 | last_evidence: 2026-11-30
- what: axis-1 DOMAIN-CADENCE LANDMARK (extremal/additive combinatorics): a full proof of the
  Manickam–Miklós–Singhi conjecture (1988) — for $n\ge4k$, every set of $n$ real numbers with
  nonnegative sum has at least $\binom{n-1}{k-1}$ nonnegative-sum $k$-element subsets — a
  38-year-old, well-known named conjecture in the field (surveyed repeatedly as a benchmark
  extremal-set-theory problem). The authors also prove uniqueness of the extremal family and a
  quantitative stability theorem. Ordinary human-authored result, no AI involvement disclosed —
  standard unrefereed-preprint caution only, no hype-skepticism escalation needed.
- evidence:
  - 2026-11-30 (v1) — https://arxiv.org/abs/2611.41040 — Liangdong Fan, Yaojun Chen, "A proof of
    the Manickam–Miklós–Singhi conjecture": full resolution, extremal-family uniqueness, and a
    stability theorem. Abstract + authors + date verified via direct arXiv page fetch this session
    (math.CO, Tue 1 Dec 2026 listing batch).
- notes: 2026-12-02 (daily, seed creation): caught via today's math.CO recent-listing title-triage
  sweep. Clears the landmark bar on long-standing grounds alone (38 years, ≥15); well-known enough
  within extremal combinatorics to likely draw expert commentary. Watch for: referee outcome,
  independent citation/engagement, and whether Yaojun Chen's group (Nanjing University) has
  further related work.

### First evidence of neutrino absorption on argon via ⁸B solar neutrinos (DEAP-3600 Collaboration)
- stage: seed | confidence: high | first_seen: 2026-12-03 | last_evidence: 2026-11-30
- what: axis-3 DOMAIN-CADENCE LANDMARK (first-of-kind measurement): the DEAP-3600 dark-matter
  detector (SNOLAB) reports the first evidence for electron-neutrino charged-current interactions
  (neutrino absorption, $\nu_e$ CC) from $^8$B solar neutrinos on $^{40}$Ar — a channel
  "unobserved until now." 6 candidate events in a 10.5-13.0 MeV region of interest against a
  background expectation of $0.48^{+0.16}_{-0.15}$, a 4σ significance (evidence-tier, not yet
  5σ discovery-tier — held at `high` confidence, not treated as a discovery claim, per this
  ledger's own N-sigma caution rule), with a measured cross-section
  $\langle\sigma_{CC}\rangle_{ROI}=4.0^{+2.2}_{-1.7}\times10^{-41}\,\mathrm{cm}^2$. Published in
  Physical Review Letters (peer-reviewed, not a bare preprint) — confidence `high` reflects the
  collaboration/peer-review authority, while the "evidence not discovery" significance caveat is
  carried explicitly in the trend text per the hard-rule N-sigma caution.
- evidence:
  - 2026-11-30 — https://journals.aps.org/prl (PRL RSS, title "Solid-State Nuclear Clock..." batch
    also carried this item) + https://arxiv.org/abs/2605.12769 — DEAP-3600 Collaboration, "First
    evidence of neutrino absorption on argon using $^8$B solar neutrinos in DEAP-3600": abstract,
    event counts, significance, and cross-section verified via direct fetch this session (today's
    PRL RSS sweep).
- notes: 2026-12-03 (daily, seed creation): caught in today's routine PRL RSS sweep (axis-3,
  under-floor no longer after this catch). A legitimate first-of-kind measurement from an
  established, already-tracked experiment class (DEAP-3600 was promoted to this ledger's
  Experiments block 2026-09-05 for dark-matter results; this is its first neutrino-physics
  result). Watch for: an independent second measurement (e.g. a competing argon-based detector)
  and whether the significance grows toward 5σ discovery-tier with more exposure.

### Confirmation of the Fyodorov–Mirlin critical-crossover prediction for 1D band matrices (Ghosal–Remy, AxiomMath-formalized)
- stage: seed | confidence: medium | first_seen: 2026-12-04 | last_evidence: 2026-11-11
- what: axis-1/2 DOMAIN-CADENCE LANDMARK (mathematical physics, random matrix theory): Promit
  Ghosal (University of Chicago) and Guillaume Remy (Axiom Math) prove quantum unique ergodicity
  for bulk eigenvectors of 1D Gaussian band matrices (periodic block form) whenever $W^2/N\to\infty$,
  and at the critical threshold $N/W^2\to\tau\in(0,\infty)$ show the joint eigenvalue/eigenvector
  law depends only on $\tau$, interpolating between the delocalized (sine-process) and localized
  (Poisson) regimes — CONFIRMING, for this specific band-matrix model, the 1991 Fyodorov–Mirlin
  prediction for the Anderson localization-delocalization critical crossover (the mobility-edge
  universality question tied to P.W. Anderson's 1958 localization theory, a cornerstone of
  condensed-matter physics). A specific-model confirmation, not the fully general conjecture.
  Credibility note: unlike several other AxiomMath claims, this has a REAL, named, established
  academic co-author (Ghosal, U Chicago) alongside AxiomMath's Remy, materially stronger than an
  internal-model-only claim; the full 302-page proof was additionally autoformalized in Lean4 by
  AxiomProver, which the announcement says caught and required repair of missing steps/overstated
  claims in the AI-assisted first draft (a self-reported error-catch, a point in favor of the
  formalization's value, track-don't-adjudicate on the underlying math itself).
- evidence:
  - 2026-11-11 (v1) — https://arxiv.org/abs/2611.15085 — Ghosal, Remy, "Quantum unique ergodicity
    and the critical crossover for 1-d Gaussian band matrices" (math.PR/math-ph, 302pp): abstract,
    authors, and the Fyodorov-Mirlin confirmation claim verified via the arXiv API this session.
  - 2026-11-30 — https://axiommath.ai/research/conductors-insulators-and-a-referee-made-of-silicon/
    — AxiomMath's own announcement, naming the companion Lean formalization
    (`github.com/AxiomMath/BandMatrixQUE`, ~1.2M lines) and the self-reported Lean-caught-errors
    detail above. Opened directly via `WebFetch` this session (axiommath.ai/research/blog routine
    sweep).
- notes: 2026-12-04 (daily, seed creation, CAPTURE-LEAK fix): the arXiv preprint itself is 3+ weeks
  old and was not previously on this ledger; caught only via today's routine axiommath.ai blog
  sweep pointing back to it. Clears the landmark bar on long-standing (35y) grounds; "celebrated"
  within random-matrix-theory/mesoscopic-physics specifically rather than universally beyond
  physics, but the parent Anderson-localization phenomenon it bears on is Nobel-tied and
  famous well beyond its own subfield — confidence set to `medium` (not the usual fresh-claim
  `low`) given the named academic co-author and the specific, falsifiable mathematical content.
  Watch for: independent random-matrix-theory community commentary; extension beyond the 1D
  periodic-block model to the general band-matrix conjecture.

### First measurements of quantum entanglement between Z bosons in Higgs decays (ATLAS + CMS)
- stage: seed | confidence: medium | first_seen: 2026-12-04 | last_evidence: 2026-12-04
- what: axis-3/4 crossover DOMAIN-CADENCE LANDMARK (first-of-kind measurement): ATLAS and CMS each
  independently report the first measurements of quantum entanglement between massive spin-1
  particles (Z bosons, described as "spin qutrits") produced in $H\to ZZ^*\to4\ell$ decays at the
  LHC. ATLAS's own abstract states these are "the first measurements of quantum entanglement
  between spins in pairs of $Z$ bosons," disfavoring the separable (non-entangled) hypothesis at
  4.7σ (peer-reviewed, Phys. Rev. Lett. 137 (2026) 111804). CMS's independent polarization-matrix
  analysis (138 fb⁻¹ at 13 TeV + 62 fb⁻¹ at 13.6 TeV) excludes the only non-entangled configuration
  at >6σ, assuming CP conservation (which it separately tests and finds consistent). This extends
  the collaborations' prior top-quark-pair entanglement measurements (spin-½) to a higher-spin
  (spin-1) system for the first time, at the electroweak scale.
- evidence:
  - 2026-03-27 (v1, pub. 2026) — https://arxiv.org/abs/2603.26463 — ATLAS Collaboration,
    "Measurements of Z-boson pair entanglement in decays of Higgs bosons at the ATLAS experiment":
    abstract, significance (4.7σ, expected 4.9σ), and journal reference (PRL 137, 111804) verified
    via the arXiv API this session.
  - 2026-11-13 — https://cerncourier.com/a/z-bosons-entangle-in-higgs-decays/ — CERN Courier's
    joint ATLAS+CMS writeup, with on-record quotes from Alan Barr (Oxford, ATLAS), Zhiyuan Huang
    (Johns Hopkins, CMS) and Leyun Gao (Peking, CMS) giving the CMS significance (>6σ) and dataset
    (138 fb⁻¹ @ 13 TeV + 62 fb⁻¹ @ 13.6 TeV); CMS's own arXiv id not yet independently located —
    follow up next session. Opened directly via `curl` this session (routine CERN Courier sweep;
    the feed's own dated entries have not advanced past 2026-11-13, a standing staleness already
    on file for this source, but this specific item had not previously been captured).
- notes: 2026-12-04 (daily, seed creation): caught in today's routine CERN Courier sweep (the feed
  itself is stale — unchanged since 2026-11-13 across multiple sessions — but this article had not
  been individually opened/captured before today). Clears the landmark bar on first-of-kind
  grounds (ATLAS's own abstract claims the "first" measurement of this kind). Held at `medium`
  (not `high`) pending: (1) locating CMS's own arXiv preprint directly; (2) independent
  quantum-foundations commentary beyond the collaborations' own papers. Distinct from, but
  axis-4-adjacent to, the quantum-entanglement-at-colliders line of work generally (top-quark
  entanglement was not previously tracked on this ledger either — checked, no existing trend).

### hexagonmath.org's sustained AI-generated mathematics disclosure stream (BATCH PRODUCERS collection)
- stage: seed | confidence: low | first_seen: 2026-10-24 | last_evidence: 2026-12-31
- what: axis-5 AI-WATCH-LANE BATCH PRODUCER (AGENTS.md/daily.md → BATCH PRODUCERS): hexagonmath.org
  (Hexagon Mathematics Foundation) publishes a sustained ~45-50-item/day batch of claimed
  mathematical results across every discipline, almost all wholly or primarily AI-generated and
  explicitly self-disclosed as largely or entirely unchecked by any human ("No human has checked
  the mathematics" is hexagonmath's own standing disclosure on many items). Promoted to the swept
  registry 2026-10-24 (W43 weekly); this collection trend formalizes the STREAM/EVENT itself at its
  sustained ≥10/week volume (far exceeding the daily routine's BATCH PRODUCERS bar), not any
  individual claim. Per-run protocol: the daily triages at most 5 of the day's items individually
  (most significant first); items clearing this radar's own trend/seed bar on their own merits
  (independent human engagement, a long-standing/celebrated conjecture, a named academic
  co-author) are promoted OUT to their own trend block — already repeated several times (Smale's
  mean value conjecture, the Erdős maximum-term problem, the claimed VP≠VNP disproof, the claimed
  Zilber–Pink-for-tori resolution, the Hopf-problem-on-S⁶ reactivation, the ℓ² invariant-subspace-
  problem counterexample, among others — see Active trends above). Everything else — the
  overwhelming majority of the daily volume — is bundled one line per day in
  `logs/results_catalog.md` under this producer's own heading. A recurring per-submitter
  concentration pattern (e.g. Robert Kadlec, Christopher D. Long, Floris Alderliefste each
  producing same-day multi-paper clusters) is flagged per-item per the Amendment-M per-submitter-
  concentration note, not tracked as separate evidence here. HEAVIEST hype-skepticism caution
  applies to the stream as a whole: no referee process, frequent "primarily/fully AI-generated"
  self-disclosure, and at least two internally-DISPUTED items already logged in the catalog (a
  cubic-grid-conjecture refutation, a partial Grünbaum-2010-conjecture refutation).
- evidence:
  - 2026-12-02 — https://hexagonmath.org/rss/all — a ~50-item same-day batch (hexagon ids
    ≈2612.00136–2612.00181), bundled in `logs/results_catalog.md`; includes two same-day
    per-submitter clusters (Kadlec, 6 papers; Long, 5 papers).
  - 2026-12-03 — https://hexagonmath.org/rss/all — a further ~45-item same-day batch, bundled in
    `logs/results_catalog.md`.
  - 2026-12-04 — https://hexagonmath.org/rss/all — a further ~50-item same-day batch; 3 items
    individually promoted out ("Alien Hodge Motives I-IV"; a Mason-Elliott/Smith/Stahl-Nuttall/
    Gonchar-Chudnovskies four-conjecture paper; the Shareshian-Wachs chessboard-complex conjecture
    proof), remainder bundled in `logs/results_catalog.md`.
  - 2026-12-17 — https://hexagonmath.org/rss/all — a ~40-item same-day batch (hexagon ids
    ≈2612.03090–2612.03219); 4 items individually queued (the balanced colouring conjecture of
    Erdős and Gyárfás; a Banach-space norm-attaining-operators question; a Heisenberg-manifold/
    Wang's-question result; a mean-curvature-flow tangent-flow-uniqueness claim — see
    `observation_queue`), none promoted to a trend; remainder bundled in `logs/results_catalog.md`.
  - 2026-12-21 — https://hexagonmath.org/rss/all — a ~50-item same-day batch; 4 items individually
    queued (a Sato-Tate/strong-Tate-conjecture result mistitled "Generalized Riemann Hypothesis
    Proven for Abelian Varieties..."; the integral Mumford-Tate conjecture for mixed motives; a
    linked Kronheimer-Mrowka-rank-conjecture/sutured-instanton=sutured-Heegaard-Floer pair; the
    Poonen-Voloch 2010 conjecture over function fields — see `observation_queue`), ONE item routed
    as ADDITIONAL EVIDENCE to the new OpenAI BSD/RH/Tate seed trend above (a same-week, independent-
    venue convergence on BSD/Tate–Shafarevich-finiteness over positive-characteristic fields — see
    that trend), none promoted to its own trend; remainder bundled in `logs/results_catalog.md`.
  - 2026-12-25 — https://hexagonmath.org/rss/all — a ~50-item same-day batch; 2 items individually
    queued ("Isotopically homogeneous knots are tame: a solution of Bing's problem" — see
    `observation_queue`; "The multiplicative complexity of $2\times2$ matrix multiplication over
    $\mathbb{F}_2$ is seven" bundled below as not independently notable), and Jaden Wong's 5-item
    same-day sub-batch of basic Lean formalizations (symmetric groups, context-free grammars, graph
    coloring, comparison sorting, computability foundations) noted as axis-5 formalization-artifact
    activity (not landmark — formalizing already-known results) and bundled in
    `logs/results_catalog.md`; none promoted to its own trend.
  - 2026-12-28 — https://hexagonmath.org/rss/all — a ~50-item same-day batch; 2 items individually
    queued (Shub's entropy conjecture finite-smoothness counterexample; six Peres-Schramm-Steif
    questions on dynamical percolation on trees answered — see `observation_queue`), remainder
    bundled in `logs/results_catalog.md`; none promoted to its own trend.
  - 2026-12-29 — https://hexagonmath.org/rss/all — a ~49-item same-day batch; 1 item individually
    queued (a disproof of the generalized Andrews-Curtis conjecture — see `observation_queue`),
    remainder bundled in `logs/results_catalog.md`; none promoted to its own trend.
  - 2026-12-30 — https://hexagonmath.org/rss/all — a ~50-item same-day batch (hexagon ids
    ≈2612.11963–2612.12022); 1 item routed as ADDITIONAL EVIDENCE to the OpenAI BSD/Tate seed
    trend above (an independent-method confirmation of special cases via $p$-adic Hodge theory,
    2612.11984), 3 items individually queued (Hadwiger's illumination conjecture for
    three-antipodal-set polytopes, Goss's RH for genus-≤2 curves over $\mathbb F_2$, a further
    Zilber–Pink/André–Oort-for-Drinfeld-modules special case — see `observation_queue`), 1 item
    cross-referenced into the standing Claude-zeta-zeros-simplicity queue note (a new
    >67.388% record); remainder bundled in `logs/results_catalog.md`. Separately, this session
    traced a Gil Kalai round-up pointer to two further hexagonmath items dated 2026-12-14 (Chan's
    "finite roadmap to the 1/3–2/3 conjecture" and Heilman's AI-generated completion), appended as
    major evidence to the "Advances in poset linear-extension theory" trend above — a backfill
    catch via community pulse, not today's fresh batch.
  - 2026-12-31 — https://hexagonmath.org/rss/all — a 50-item same-day batch; 2 items individually
    queued (a Mather's time-periodic differentiability conjecture counterexample, 2612.12956,
    AI-generated/unchecked by any human; new methods toward the Tate and BSD conjectures over
    function fields, 2612.11994, partial/conditional progress noted as relevant to the tracked
    OpenAI BSD/Tate trend — see `observation_queue`); remainder bundled in `logs/results_catalog.md`.
- notes: 2026-12-21 (daily): today's batch included two headline-dressed arithmetic-geometry
  titles (one literally claiming "GRH," on inspection a restricted Sato-Tate/error-bound result,
  not the Riemann hypothesis) — a reminder that this producer's own titles can overstate scope;
  triage must read the abstract, not just the title, before queuing. last_evidence 2026-12-04 to
  2026-12-21.
- notes: 2026-12-05 (weekly, W49, seed creation): creates the standing BATCH PRODUCERS collection
  trend for hexagonmath.org, closing a decision flagged every daily this week (11-30 through
  12-04) and already standing unresolved from the W48 report — the source has sustained ~45-50
  items/day since at least late November, far past the ≥10/7-days BATCH PRODUCERS bar, and the
  daily routine's own bundling into `logs/results_catalog.md` (beginning 2026-12-02) already
  matches this trend's intended function; this block formalizes it with a proper stage/confidence/
  evidence home, consistent with the OpenAI-mass-disclosure precedent above. `first_seen` set to
  2026-10-24 (the source's own promotion date, W43), not the date catalog-bundling began, since
  individual hexagonmath items were already being tracked/triaged from that date onward.

### OpenAI's September 2026 disproofs of Kaplansky's zero-divisor, Kadison–Kaplansky, Baum–Connes, and quasitrace conjectures
- stage: seed | confidence: medium | first_seen: 2026-12-08 | last_evidence: 2026-12-04
- what: axis-1 DOMAIN-CADENCE LANDMARK CLUSTER, CAPTURE-LEAK CLOSURE (~2.5 months stale): a
  same-week (2026-09-23) OpenAI release disproved FOUR textbook-famous, long-standing group-ring/
  operator-algebra conjectures via explicit constructions: (1) Kaplansky's
  zero-divisor conjecture (posed in Higman's 1940 thesis, formalized in Kaplansky's 1956 Problem 6
  — ~70-86 years old, one of the most cited open problems in the field); (2) the Kadison–Kaplansky
  projection conjecture (1950s, the companion "idempotent" question for reduced group C*-algebras);
  (3) the coefficient-free reduced Baum–Connes conjecture (Baum–Connes 1982) — both its surjectivity
  (via an irrational-trace projection) and its rational injectivity (via an infinite-order kernel
  class), disproved separately; (4) Kaplansky's quasitrace conjecture (whether every 2-quasitrace
  on a unital C*-algebra is a trace — a decades-old question in the AW*-algebra/W*-algebra
  classification program), via a separable unital C*-algebra admitting only nonadditive normalized
  2-quasitraces, with a consequence for tensor-product stable finiteness. The first three were named only in passing inside this ledger's already-
  tracked `Kaplansky's group-ring conjectures fail in positive characteristic` trend's evidence
  description (`arXiv:2611.04599`, which explicitly builds on "OpenAI's random construction") —
  never given their own evidence/queue line, a genuine capture leak closed 2026-12-08; the fourth
  (quasitrace) prong, from the SAME September 23 batch, was a separate capture leak closed THIS
  session (found via the math.OA exploration slot, not the positive-characteristic trend). INDEPENDENT
  ENGAGEMENT, clearing the landmark bar on top of age/fame alone: (a) 2611.04599's own text reports
  "Ivanov...a line-by-line check of OpenAI's proofs" of the zero-divisor construction, plus an
  independent extension to odd characteristic — already tracked as its own seed trend above; (b) a
  2026-12-06 survey by Wolfgang Lück and Thomas Schick (both leading, uninvolved Baum–Connes
  experts) reviews the Baum–Connes disproof directly ("In September 2026, OpenAI announced
  counterexamples to the reduced Baum–Connes Conjecture without coefficients") and proves new
  related inheritance results; (c) a 2026-12-04 exposition by Bruce Blackadar and Mikael Rørdam
  (two of the field's most senior operator-algebra classification experts — Blackadar is the
  conjecture's own namesake) presents "the OpenAI proof" of the quasitrace result directly.
  HYPE-SKEPTICISM CAUTION applies in full (AI-generated, OpenAI
  unrefereed preprints, same source as the already-tracked OpenAI mass-disclosure BATCH PRODUCER
  trend) — confidence `medium`, not `high`, since the Kadison–Kaplansky, Baum–Connes, and
  quasitrace prongs
  individually have only expert commentary/exposition/survey engagement so far, not a full independent
  re-verification (unlike the zero-divisor prong's Ivanov check).
- evidence:
  - 2026-09-23 — https://github.com/openai/math/blob/main/preprints/A-Torsion-Free-Group-Algebra-with-Zero-Divisors-September-23-2026/paper.pdf — OpenAI, "A Torsion-Free Group Algebra with Zero Divisors": constructs a finitely presented torsion-free group $G$ with nonzero $\alpha,\beta\in\mathbb F_2[G]$, $\alpha\beta=0$, disproving Kaplansky's zero-divisor conjecture. Full manuscript opened and read directly this session.
  - 2026-09-23 — https://github.com/openai/math/blob/main/preprints/A-Torsion-Free-Counterexample-to-the-Kadison-Kaplansky-Projection-Conjecture-September-23-2026/paper.pdf — OpenAI, "A torsion-free counterexample to the Kadison–Kaplansky projection conjecture": a torsion-free discrete group whose reduced group C*-algebra has a projection other than 0 and 1. Full manuscript opened and read directly this session.
  - 2026-09-23 — https://github.com/openai/math/blob/main/preprints/An-Irrational-Trace-Counterexample-to-Reduced-Baum-Connes-September-23-2026/build/introduction.tex — OpenAI, "An irrational-trace counterexample to reduced Baum–Connes": a projection of irrational canonical trace whose K0-class lies outside the coefficient-free reduced Baum–Connes assembly image. Introduction section opened and read directly this session.
  - 2026-09-23 — https://github.com/openai/math/blob/main/preprints/A-Torsion-Free-Counterexample-to-Reduced-Baum-Connes-Injectivity-September-23-2026/paper.pdf — OpenAI, "A torsion-free counterexample to reduced Baum–Connes injectivity": disproves rational injectivity of the coefficient-free reduced assembly map via an infinite-order kernel class. Full manuscript opened and read directly this session.
  - 2026-12-06 — https://arxiv.org/abs/2612.09636 — Wolfgang Lück, Thomas Schick, "Perspectives concerning the conjectures of Bost, Baum–Connes, Farrell–Jones, and Novikov, and the Stable Gromov–Lawson–Rosenberg Conjecture": independent-expert survey reviewing the OpenAI Baum–Connes disproof and proving new inheritance properties for the assembly map's injectivity. Abstract + authors verified via arXiv API this session.
  - 2026-09-23 — https://github.com/openai/math/blob/main/preprints/A-counterexample-to-Kaplanskys-quasitrace-conjecture-September-23-2026/paper.pdf — OpenAI, "A counterexample to Kaplansky's quasitrace conjecture and failure of tensor-product stable finiteness" (result #294): a separable unital C*-algebra with normalized 2-quasitraces but no tracial state, disproving Kaplansky's quasitrace conjecture; consequence that a minimal tensor product of two unital simple stably finite C*-algebras can be properly infinite. Located via `openai/math`'s own `CONTENTS.md`, opened directly this session.
  - 2026-12-04 — https://arxiv.org/abs/2612.08292 — Bruce Blackadar, Mikael Rørdam, "On the OpenAI resolution of the quasitrace problem for C*-algebras": an independent exposition by two of the field's leading experts, presenting the OpenAI proof as a negative answer to the Kaplansky-credited question of whether a type II$_1$ AW*-factor must be a W*-algebra. Abstract + authors verified via arXiv API this session.
- notes: 2026-12-08 (daily, seed creation, CAPTURE-LEAK CLOSURE): found while doing this session's
  math.AG/AC/RA/KT category-rotation triage — the Lück–Schick survey's own prose ("OpenAI announced
  counterexamples...") was the thread pulled to locate and verify the three original manuscripts
  directly. Source is `github.com/openai/math`, already a tracked GitHub-watch/AI-disclosure
  PRIMARY (not a new source). Watch for: a referee/vetting outcome on either the zero-divisor or
  Kadison–Kaplansky manuscripts specifically (as opposed to the already-independently-checked
  positive-characteristic extension), and any further Lück–Schick-style expert engagement with the
  Baum–Connes disproof.
- notes: 2026-12-09 (daily, CAPTURE-LEAK CLOSURE, title updated to add "quasitrace"): found via
  today's math.OA off-axis exploration slot (arXiv:2612.08292, Blackadar–Rørdam), which led to
  locating the underlying OpenAI manuscript (result #294, same 2026-09-23 batch as the other three
  prongs) directly in `openai/math`'s own `CONTENTS.md`. `last_evidence` advances 2026-09-23 →
  2026-12-04. Watch for: any further expert engagement with the quasitrace result specifically
  (Blackadar/Rørdam's piece is exposition, not a stated correctness verdict), and whether this
  batch holds any further uncaptured prongs (not fully re-swept this session).

### OpenAI's claimed disproof of the smooth 4-dimensional Poincaré conjecture (exotic four-spheres, unrefereed preprint — claim)
- stage: seed | confidence: medium | first_seen: 2026-12-08 | last_evidence: 2026-12-13
- what: axis-1 LANDMARK CLAIM, HEAVY HYPE-SKEPTICISM CAUTION. The smooth 4-dimensional Poincaré
  conjecture — whether every smooth homotopy 4-sphere is diffeomorphic to the standard $S^4$ — is
  the LAST open case of the Poincaré-conjecture family (Perelman settled the smooth 3D case 2002-03,
  already tracked above via its Lean formalizations; Freedman settled the TOPOLOGICAL 4D case in
  1982; higher dimensions were settled by Smale 1961/1962). Open since the 1950s-60s (≥60 years),
  repeatedly described as topology's most notorious remaining open problem. An OpenAI internal model
  claims a DISPROOF: six manuscripts (Dec 4, 2026) construct smooth homotopy 4-spheres distinguished
  from the standard sphere via framed-Khovanov-homology skein-lasagna-module invariants (a 177-page
  lead paper) and, separately, via a nonabelian-monopole count (a second, independent-argument
  route) — giving an EXOTIC smooth structure on $S^4$ and hence a counterexample. UNLIKE several
  other AI-claimed landmarks on this ledger, this one carries NO named human co-author at all
  (credited only "OpenAI") and NO independent human verification yet: OpenAI's own Lean
  formalization proves only the narrower existence statement (one exotic-four-sphere construction,
  via the monopole route, not the full Khovanov-homology argument), and the separate, independently-
  rebuildable "Comparator Challenge" Lean stub for the same statement
  (`lean/ComparatorChallenges/SmoothPoincare.lean`) is UNFILLED (ends in `sorry` — i.e. not yet
  independently proof-checked by anyone outside OpenAI). Flagged "unrefereed preprint — claim" per
  the hard rules; track the vetting outcome, do not treat as resolved.
- evidence:
  - 2026-12-04 — https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/README.md — OpenAI, "Exotic four-spheres detected by Khovanov homology" (part of "Exotic four-spheres and the smooth Poincaré conjecture"): constructs smooth homotopy 4-spheres whose every handle decomposition requires both 1- and 3-handles, giving an exotic compact 4-ball that cannot smoothly embed in the standard 4-sphere — disproving the smooth 4D Poincaré conjecture. README + citation metadata opened and read directly this session.
  - 2026-12-04 — https://github.com/openai/math/blob/main/lean/OAI/Geometry/SmoothPoincare.lean — OpenAI's own Lean formalization of `smooth_dimension_four_false`, via a separate nonabelian-monopole/Yamabe-invariant argument (not the Khovanov-homology route); file opened and read directly this session — a completed proof term (not `sorry`), but OpenAI-internal, not independently rebuilt.
  - 2026-12-04 — https://github.com/openai/math/blob/main/lean/ComparatorChallenges/SmoothPoincare.lean — the companion independent-verification "Comparator Challenge" stub for the identical statement: opened and read directly this session, body is `sorry` (UNPROVEN/unverified by the independent-challenge track as of this session) — the concrete evidence that no outside Lean check has yet landed.
  - 2026-12-07 — https://raw.githubusercontent.com/manolesc/ExoticFourSphere/main/README.md — a SECOND, independent construction of an exotic 4-sphere: Lean code and write-up produced by Levent Alpöge at Anthropic using an internal version of Claude, shared with his permission and posted by "a group of topologists." Uses a different gauge group ($SU(2)\times SU(2)\times U(1)\times U(1)$ vs. OpenAI's $SU(2)^4$) and a different construction (one surgery on a knotted torus, distinguished via signed Seiberg–Witten-type solution counts). The posters explicitly state they "do not claim to understand these documents yet," and the outline omits the invariant-computation proofs. README + outline abstract opened and read directly this session (also discovered via mathhelm.org thread t/405).
  - 2026-12-13 (v1) — https://arxiv.org/abs/2612.24357 — Akbulut, Akhmedov, Yildiz, "Absolutely
    Exotic Stein Domains and the Smooth Four-Dimensional Poincaré Conjecture": builds new exotic-
    4-manifold structure directly atop the stated hypotheses of "the construction of Alpöge-Claude"
    (quoted verbatim) — the first named, senior-expert engagement with either side of this trend.
    Abstract + authors verified via direct arXiv API fetch this session.
- notes: 2026-12-08 (daily, seed creation): caught via this session's math.AG/AC/RA/KT category-
  rotation triage trail (a citation in an unrelated hyperkähler paper led to checking what else
  openai/math had posted recently). Given the complete absence of a named human author or any
  completed independent verification, this sits at the extreme caution end of this ledger's
  AI-claimed-landmark spectrum (contrast the Komlós/Beck-Fiala, Linear Hadwiger, or Poincaré-3D-Lean
  trends, all of which have independent human/Lean engagement within days). Watch for: the
  Comparator Challenge Lean file being filled in (independent proof-check), any named mathematician
  publicly engaging with the Khovanov-homology or monopole arguments, and whether the claim survives
  scrutiny at all — a gap here would not be surprising given the total absence of human review so
  far.
- notes: 2026-12-17 (daily, CONFIDENCE RAISED low→medium — first genuine named-expert engagement):
  Selman Akbulut (Michigan State — one of the most senior, established researchers in exotic
  smooth 4-manifold topology; the "Akbulut cork" bears his name), with Anar Akhmedov and Eylem
  Zeliha Yildiz, posted "Absolutely Exotic Stein Domains and the Smooth Four-Dimensional Poincaré
  Conjecture" (https://arxiv.org/abs/2612.24357, v1 2026-12-13, opened and read directly via the
  arXiv API this session — found in today's math.SG category-rotation title-triage): the paper's own
  abstract states explicitly "[u]nder the geometric and analytic hypotheses specified for the
  construction of Alpöge-Claude, we can prescribe exactly which powers give spheres admitting no
  metric of nonnegative scalar curvature" — a credentialed, senior human topologist constructing
  NEW mathematics directly on top of (not merely commenting on) the Alpöge-Claude side of this
  trend's two competing constructions. This is the first engagement by a named expert with an actual
  track record in exactly this subfield, materially stronger than the "do not claim to understand
  these documents yet" caveat the manolesc/ExoticFourSphere posters themselves attached — though it
  still does not constitute a correctness verdict on the base Alpöge-Claude construction (the paper
  builds additional structure ASSUMING the stated hypotheses, not independently re-deriving them).
  Confidence raised `low`→`medium` on this basis; still short of `high` (no referee outcome, no
  explicit "I have checked this and it holds" statement, and OpenAI's own competing Khovanov-
  homology/monopole route remains completely unengaged by any named human). last_evidence advances
  2026-12-07 → 2026-12-13.
- notes: 2026-12-09 (daily, two-construction convergence, no stage/confidence change): a SECOND,
  methodologically independent construction surfaced (Alpöge/Anthropic-Claude, evidence above),
  via a different gauge group and surgery than OpenAI's. This is the same "two-lab convergence"
  pattern already treated elsewhere on this ledger (e.g. the VP≠VNP trend) as a corroboration
  SIGNAL, not a vetting OUTCOME: BOTH constructions remain unrefereed, AI-produced, and — by their
  own posters' admission — not yet understood by any human who has examined them. Confidence held
  `low` (not raised to `medium`) until at least one construction receives genuine independent
  human engagement with its actual argument, not just its existence. `last_evidence` advances
  2026-12-04 → 2026-12-07. Watch for: whether Alpöge's own write-up gets read/checked by a named
  topologist, and whether the two constructions are shown compatible or in tension.

### Anonymous claimed Lean proof of resolution of singularities and semistable reduction in positive and mixed characteristic (relayed by Bhatt & Kollár; unrefereed preprint — claim)
- stage: seed | confidence: low | first_seen: 2026-12-09 | last_evidence: 2026-12-06
- what: axis-1/5 LANDMARK CLAIM, MAXIMUM HYPE-SKEPTICISM CAUTION. Resolution of singularities and
  semistable reduction in positive and mixed characteristic is one of algebraic geometry's most
  famous long-open problems: Hironaka resolved the characteristic-0 case in 1964 (a result that
  contributed to his Fields Medal); the positive- and mixed-characteristic cases have been open for
  60+ years, with major partial progress by de Jong, Kollár, Temkin, and others, but no claimed
  complete resolution until now. An anonymous submitter sent Lean code (~4.5 million lines) for a
  complete proof to Bhargav Bhatt (IAS/Princeton, a leading arithmetic/algebraic geometer) and János
  Kollár (Princeton, one of the field's foremost experts specifically on resolution of
  singularities), who state they compiled the code themselves (over several days) and are relaying
  it "with the sender's authorization." CLEARS THE LANDMARK BAR on long-standing (≥60 years) AND
  independently engaged by experts — but the engagement is RELAY, not endorsement: Bhatt and Kollár
  explicitly state "we do not claim to have made any mathematical contributions to the results,"
  the LLM-generated PDF expositions accompanying the Lean code are explicitly NOT guaranteed
  correct or faithful to the code ("we have only had a quick look"), and the author is anonymous
  (no named human to credit or question). This sits even further out on the caution spectrum than
  the exotic-four-sphere trend above: there, OpenAI/Anthropic at least stand behind their own
  releases; here, two of the most qualified experts on Earth for this exact problem have confirmed
  only that 4.5M lines of Lean COMPILE, not that the formal statements correctly capture the
  intended mathematics, nor that the mathematics is correct.
- evidence:
  - 2026-12-06 — https://www.math.ias.edu/~bhatt/resolutions/ — Bhargav Bhatt & János Kollár,
    "Resolutions": relay a claimed complete Lean 4 proof (8 tar.gz parts, ~4.5M lines, compiled on
    their own machine over several days) of resolution of singularities and semistable reduction in
    positive and mixed characteristic, from an anonymous source. Page opened and read directly this
    session (via `tvly extract`, since direct `curl`/`WebFetch` both hit a Cloudflare JS challenge
    on this exact URL). Amendment M index check done same session: Bhatt's own top-level page
    (`math.ias.edu/~bhatt/`) is his standard CV/publications page, not a recurring announcement
    venue — this "resolutions" page is a dedicated one-off, same pattern as the Sutherland
    GRH-verification page already on this ledger.
- notes: 2026-12-09 (daily, seed creation): found via Peter Woit's 2026-12-08 "Not Even Wrong" post
  "The Singularity" (opened directly this session), which names this alongside the Alpöge RH claim
  and the OpenAI/Anthropic exotic-four-sphere claims as one of several AI-era results arriving "as
  X posts or large dumps of Lean code that humans can't easily read." TOP PRIORITY WATCH: no named
  mathematician has yet reported actually reading any of the five PDF expositions
  (`overview.pdf`, `res-local-uniformization.pdf`, `res-varieties.pdf`,
  `res-quasi-excellent.pdf`, `res-F-finite.pdf`) or engaging with the mathematical content as
  opposed to the Lean code's compilation. Chase for: the sender's identity (if ever revealed), any
  named expert's assessment of the actual mathematical argument, and whether Kollár or Bhatt (or
  anyone else) issues a substantive follow-up beyond the relay.

### Resolution of Moore's 1999 parity conjecture (Parity ∉ QAC⁰) — OpenAI, independently expounded
- stage: emerging | confidence: high | first_seen: 2026-12-11 | last_evidence: 2026-12-21
- what: axis-4 LANDMARK (BACKFILLED — a ~2.5-month-old capture gap, see notes): OpenAI's own
  mathematical-results disclosure channel (`github.com/openai/math`, item #274) proves that
  constant-depth quantum circuits with arbitrary one-qubit gates, unbounded-arity Toffoli gates and
  polynomially many qubits cannot compute parity with any fixed positive worst-case advantage — a
  resolution of Cristopher Moore's 1999 conjecture that PARITY $\notin$ QAC$^0$ (the quantum analog
  of the classical AC$^0$/parity separation), a long-standing (27-year) open problem in quantum
  circuit complexity, in the measured-output model. Independently and credibly ENGAGED: a
  self-contained human exposition by three named academics (one, Francisca Vasconcelos, an
  established quantum-complexity researcher with her own peer-reviewed-adjacent work on the same
  circuit class) develops the proof's core ideas, extends it to quantum pseudorandomness/learning/
  classical-simulation consequences, and situates it against "how close humans were" to the same
  result — meeting the domain-cadence landmark bar's "independently engaged by experts" prong
  despite the underlying OpenAI primary remaining unrefereed. Unrefereed-preprint caution applies
  to the OpenAI primary itself; the exposition is independent academic work, not a referee report.
- evidence:
  - 2026-09-24 — https://github.com/openai/math/blob/main/preprints/Product-projection-localization-and-the-QAC0-parity-lower-bound-September-24-2026/paper.pdf
    (item #274, `CONTENTS.md`) — OpenAI, "Product-projection localization and the QAC0 parity lower
    bound": proves constant-depth QAC$^0$ circuits (arbitrary 1-qubit + unbounded-arity Toffoli
    gates, zero-initialized ancillas, single measured output qubit, unrestricted garbage) cannot
    compute parity with fixed positive worst-case advantage, resolving Moore's parity conjecture in
    the measured-output model; a companion same-day OpenAI paper ("Regular trajectories, pruning and
    quantum parity") gives an independent proof of the same statement. README/`CONTENTS.md` opened
    directly via `raw.githubusercontent.com` this session.
  - 2026-12-08 (v1) — https://arxiv.org/abs/2612.13040 — Grier, Morris, Vasconcelos, "How OpenAI
    Proved Parity $\notin$ QAC$^0$ and the State of Quantum Circuit Complexity": an independent,
    self-contained human exposition and extension (quantum state preparation/learning,
    pseudorandomness, classical simulation, lower bounds beyond QAC$^0$), including a "how close
    were humans to the proof" retrospective against prior academic attempts. Abstract/authors
    verified via arXiv API; full text spot-checked via `arxiv.org/pdf/2612.13040v1` this session.
    Found via today's off-axis exploration-slot pass over cs.CC (a title-blind, category-blind miss
    for the daily's math/physics category sweep, same class as the 3SUM/APSP trend's cs.DS/cs.CC
    gap).
  - 2026-12-21 — https://arxiv.org/abs/2612.35356 — Fernando Granha Jeronimo, "An Exponential Lower
    Bound for Parity in QAC0": a THIRD, fully independent proof route (no connection to OpenAI or
    to the Grier-Morris-Vasconcelos exposition) — establishes an explicit exponential
    ($\exp(\Omega(n^{\alpha_d}))$ unbounded-arity-Toffoli-gate) lower bound for parity against
    constant-depth quantum circuits with arbitrary quantum advice, via a quantum analogue of the
    Linial-Mansour-Nisan theorem. Strengthens the result from "no fixed positive advantage" to an
    explicit exponential separation. Abstract + author verified via direct arXiv API fetch this
    session (quant-ph Amendment-J full-abstract pass, axis-4 priority given the 2-consecutive-daily
    under-floor flag in `logs/strategy_notes.md`).
- notes: 2026-12-23 (daily): stage moved seed → emerging, confidence medium → high on today's
  independent third proof route (Jeronimo) — now TWO independent authoritative corroborations
  (the Grier-Morris-Vasconcelos exposition, 2026-12-08; Jeronimo's independent exponential-bound
  proof, 2026-12-21) beyond the original OpenAI primary, clearing this ledger's confidence:high bar.
  Closes axis-4's 2-consecutive-daily under-floor streak (12-21, 12-22) flagged in
  `logs/strategy_notes.md`.
- notes: 2026-12-11 (daily, seed creation): a genuine ~2.5-month capture gap — the OpenAI primary
  (2026-09-24) predates this ledger's "OpenAI mass mathematical-results disclosure" collection
  trend's own creation (2026-10-07) and was never individually surfaced from that batch producer's
  372-result-family catalog (item #274 of 372; not named in `logs/results_catalog.md` or
  elsewhere on this ledger prior to today — checked by id/title this session). Surfaced only via
  today's cs.CC exploration slot catching the independent exposition paper, which is itself what
  clears the landmark bar (the bare OpenAI primary alone, unrefereed and un-engaged, would not have).
  Per the W42 precedent, this trend's own dormancy clock runs from `first_seen` (today), not from
  the primary's September date. Axis 4 (quantum foundations/QI theory — complexity of quantum
  systems, explicitly in scope; distinct from quantum-COMPUTING technology). Watch for: further
  independent engagement/citations, a referee outcome on the OpenAI primary, or a found gap.
  Also worth flagging for the weekly: cs.CC/cs.DS sit outside this ledger's swept math/physics
  arXiv category set entirely and have now produced TWO landmark-tier misses this way (this trend;
  the 3SUM/APSP trend, 2026-10-09) — consider whether cs.CC/cs.DS deserve a standing presence
  rather than relying on the off-axis exploration rotation to eventually land on them.

### A new bright trans-Neptunian dwarf-planet candidate (TESS TNO-2), independently found by an MIT team and by a Claude-assisted search
- stage: seed | confidence: medium | first_seen: 2026-12-17 | last_evidence: 2026-12-08
- what: axis-3 DOMAIN-CADENCE LANDMARK (first-of-kind detection in a decade): the brightest new
  trans-Neptunian object found in over ten years, independently discovered TWICE within days by
  unrelated methods. An MIT-led team (Te Han et al.) searched eight years of TESS exoplanet-survey
  images and reported eleven new TNOs plus eight candidates, including one ("TESS TNO-2") first
  detected in a December 2019 TESS field. Separately, Nolan Koblischke (a University of Toronto
  astrophysics PhD student with no prior TNO-search experience) directed Claude (Fable 5.2) to search
  public archival telescope data for Planet Nine; in under five hours Claude wrote its own
  shift-and-stack detection pipeline, tested 25,000 possible orbital paths per sky patch, and
  surfaced the same object independently in TESS (2022/2023), Zwicky Transient Facility, and
  Pan-STARRS (2010–2014) imagery — a purely archival, AI-assisted re-discovery, confirmed further via
  a targeted Subaru-telescope follow-up (arranged with specialists Matt Holman and Mario Jurić, who
  had separately found a related large TNO, 2026 ED138, via Vera Rubin Observatory data). The
  object is estimated at 700–900 km across (roughly a third of Pluto's diameter); Koblischke's
  independent measurements improved the MIT team's own orbit fit fourfold, leading to his inclusion
  as a co-author. A clean, non-AI-attributed discovery (the TESS survey itself) independently
  corroborated by an AI-assisted archival search — the AI-watch angle (axis-5) is the METHOD, not
  the astronomical result itself, which is this radar's beat.
- evidence:
  - 2026-11-13 — https://arxiv.org/abs/2611.18452 — Han, Audenaert, Shporer, Muthukrishna, Ricker,
    "Eleven Trans-Neptunian Objects and Eight Candidates Discovered by TESS": the MIT team's own
    discovery paper, naming TESS TNO-2 among eleven new TNOs from an eight-year TESS image search.
    Abstract + authors verified via direct arXiv API fetch this session.
  - 2026-10-28 — https://arxiv.org/abs/2610.38693 — Holman, Jurić, Napier, Kurlander, Heinze,
    "2026 ED138: A Large Trans-Neptunian Object in Early Rubin Observatory Data, and How Many More
    May Remain": the companion Vera Rubin Observatory discovery (the brightest TNO found in over a
    decade, per the Anthropic account below), independently establishing the context for the
    archival follow-up that led to the Claude-assisted re-discovery. Abstract + authors verified via
    direct arXiv API fetch this session.
  - 2026-12-08 — https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data —
    Anthropic's own account (Nolan Koblischke, "Using Claude to find a new dwarf planet candidate in
    public telescope data"): describes the Claude-directed archival search, the independent
    convergence with the MIT team's TESS TNO-2, the Subaru confirmation, and Koblischke's resulting
    co-authorship on the Han et al. paper. Opened and read directly via `WebFetch` this session
    (found via today's anthropic.com/research AI-watch-lane sweep).
- notes: 2026-12-17 (daily, seed creation): caught via today's full AI-watch-lane re-sweep of
  anthropic.com/research (routine re-check that surfaced a genuinely new, dated post, not
  previously on this ledger). A legitimate axis-3 astronomical landmark — the brightest new TNO in a
  decade, found independently twice — with a notable axis-5 human-AI-collaboration angle (a
  domain-outsider PhD student directing Claude to an archival re-discovery, independently
  corroborating a professional survey team's own find). Confidence `medium` (peer-reviewed-grade
  collaboration survey result, not yet a fully settled orbit/classification, and Koblischke's
  own contribution has not been separately published outside the joint paper as of this session).
  Watch for: the final joint paper's publication status, and whether official minor-planet
  designation/naming follows via the Minor Planet Center.

### A claimed proof of the Twin Prime Conjecture (unrefereed preprint — claim, EXTREME caution)
- stage: seed | confidence: low | first_seen: 2026-12-17 | last_evidence: 2026-12-15
- what: axis-1 EXTRAORDINARY-CLAIM (same tier as the abc/RH-magnitude items on this ledger). The
  Twin Prime Conjecture — infinitely many primes $p$ with $p+2$ also prime — is one of the oldest
  and most famous open problems in number theory (de Polignac 1849; a textbook staple, the subject
  of Zhang's 2013 bounded-gaps breakthrough and the Polymath8/Maynard-Tao sieve program, but never
  fully resolved). A single-author preprint claims a full, unconditional resolution via a dense,
  highly technical "unified sieve-theoretic, spectral, and cohomological framework" combining Chen's
  double sieve, Bombieri–Friedlander–Iwaniec and Bombieri–Vinogradov inputs, and a self-described
  "five-paper Kloosterman–monodromy series" of the author's own prior (unverified this session) work.
  MAXIMUM hype-skepticism caution: the abstract's density of named classical techniques strung
  together with no visible independent track record, and the self-referential citation to an
  unverified "five-paper series," are exactly the structural red flags this ledger's hard rules ask
  to be weighed before any credibility is extended — no corroborating context on the author was
  found this session. Flag "unrefereed preprint — claim"; track the vetting outcome only.
- evidence:
  - 2026-12-15 (v1) — https://arxiv.org/abs/2612.25640 — Hamed Ebadi, "On the Proof of the Twin
    Prime Conjecture." Abstract + author verified via direct arXiv API fetch this session (math.NT
    category-rotation title-triage, "Twin Prime Conjecture" keyword hit).
- notes: 2026-12-17 (daily, seed creation): caught via today's math.NT category-rotation sweep.
  Seeded under the domain-cadence landmark bar (a 175-year-old, maximally celebrated conjecture)
  despite zero independent engagement and a provenance profile that warrants the heaviest caution on
  this ledger's own spectrum — the hard rules do not permit silently dropping a claim of this
  magnitude from the record, only flagging it correctly. Watch for: any response from analytic
  number theorists (Maynard, Tao, Polymath-adjacent specialists), a found gap, or a withdrawal.

### A Lean-formalized proof of the Brocard–Ramanujan conjecture (Erdős Problem #398)
- stage: seed | confidence: medium | first_seen: 2026-12-17 | last_evidence: 2026-12-16
- what: axis-1/5 DOMAIN-CADENCE LANDMARK (formalized mathematics): the Brocard–Ramanujan problem
  (posed by Brocard in 1876 and independently by Ramanujan in 1913 — now Erdős Problem #398, ~150
  years old) asks for all solutions of $n!+1=m^2$; it has long been known/conjectured that
  $n\in\{4,5,7\}$ are the only ones, but a full proof (not merely strong computational/heuristic
  evidence) had not previously appeared. This preprint gives an unconditional, machine-checked Lean
  4 proof: a degree-six cyclic spectral height inequality applied twice, in opposite orientations,
  to the coprime factors $(m-1)/2$ and $(m+1)/2$, forces $n<10^6$ via elementary bounds, with a
  modular certificate checked inside the Lean kernel excluding every $8\le n<10^6$. Depends only on
  Lean's three standard axioms. Single author, unrefereed-preprint caution applies to the human-
  written proof narrative even though the Lean artifact itself is machine-checked (the ζ(5)/Lehmer
  precedent on this ledger).
- evidence:
  - 2026-12-16 (v1) — https://arxiv.org/abs/2612.26449 — Florent Tariolle, "A Lean Proof of the
    Brocard-Ramanujan Conjecture." Abstract + author verified via direct arXiv API fetch this
    session (math.NT category-rotation title-triage).
- notes: 2026-12-17 (daily, seed creation): caught via today's math.NT sweep. A genuinely old
  (150-year), textbook-named conjecture resolved with a complete Lean formalization — clears the
  domain-cadence landmark bar on long-standing grounds, with the Lean artifact as a positive
  (self-)vetting signal per the ζ(5)/Lehmer/Verhoeff precedent. Watch for: the Lean repository
  itself opened and independently rebuilt, and any number-theory community reaction.

### Proof of the full Dynamical André–Oort conjecture (Baker–DeMarco, 2011)
- stage: seed | confidence: medium | first_seen: 2026-12-18 | last_evidence: 2026-12-17
- what: axis-1 DOMAIN-CADENCE LANDMARK (pure mathematics, arithmetic dynamics): the Dynamical
  André-Oort conjecture (DAO), proposed by Matthew Baker and Laura DeMarco in 2011 as a dynamical
  analogue of the classical André-Oort conjecture (itself a landmark resolved by Tsimerman et al.
  2014), asks for the classification of subvarieties of moduli spaces of rational maps containing
  a Zariski-dense set of postcritically-finite (PCF) points. 15 years old, independently engaged by
  many groups proving special cases over that period (Baker-DeMarco themselves, Ghioca-Hsia-Tucker,
  DeMarco-Wang-Ye, and others), described as "a bridge between Complex Dynamics and Arithmetic
  Dynamics." This preprint proves the FULL conjecture for arbitrary algebraic families of split
  rational maps, via a new relative ergodic theory, a higher-dimensional renormalization procedure,
  and arithmetic equidistribution — also resolving the relative dynamical Manin-Mumford and
  Bogomolov conjectures (DeMarco-Mavraki) in the same setting. Unrefereed preprint — claim.
- evidence:
  - 2026-12-17 — https://arxiv.org/abs/2612.28537 — Zhuchao Ji, Junyi Xie, "A proof of DAO." Abstract
    + authors verified via direct arXiv API fetch this session (math.DS category-rotation
    title-triage); conjecture's 2011 origin and 15-year engagement history corroborated via
    independent survey/slide sources (Favre, Ghioca et al.) this session.
- notes: 2026-12-18 (daily, seed creation): caught via today's math.DS title-triage (cryptic title
  "A proof of DAO" decoded by fetching the abstract). Clears the domain-cadence landmark bar on
  long-standing (15-year) + independently-engaged grounds, same class as other named-conjecture
  resolutions on this ledger. Hype-skepticism caveat: single preprint, not yet refereed or
  independently checked by other dynamicists — watch for expert commentary (Baker, DeMarco
  themselves, or the broader arithmetic-dynamics community).

### Disproof of the Klingenberg–Sakai conjecture (injectivity-radius pinching, c. 1980) — two independent constructions
- stage: seed | confidence: medium | first_seen: 2026-12-18 | last_evidence: 2026-12-17
- what: axis-1 DOMAIN-CADENCE LANDMARK (pure mathematics, Riemannian geometry): the Klingenberg-Sakai
  conjecture asks whether, for a closed simply-connected manifold $M$ and $\delta>0$, there is a
  constant $i_0(M,\delta)>0$ bounding the injectivity radius from below for every metric with
  $0<\delta\le\mathrm{Sec}(g)\le1$. A classical (decades-old, Klingenberg's own injectivity-radius
  estimates date to the 1960s-70s) open problem in comparison/pinching geometry, independently
  engaged for decades (Petrunin-Rong-Tuschmann's "Collapsing vs. positive pinching," Fang-Rong, and
  others proving partial/bounded cases). TWO independent groups, within a day of each other, now
  construct counterexamples on $S^2\times S^3$: sequences of uniformly $\delta$-pinched,
  diameter-bounded metrics whose injectivity radius nonetheless collapses to zero.
- evidence:
  - 2026-12-17 — https://arxiv.org/abs/2612.28939 — Jian Ge, Zuohai Jiang, Chao Qian, Wilderich
    Tuschmann, "A counterexample to the Klingenberg-Sakai conjecture." Abstract + authors verified
    via direct arXiv API fetch this session (math.DG category-rotation title-triage). Tuschmann is
    also a co-author of the standing "Collapsing vs. positive pinching" partial-case literature on
    this exact conjecture, per independent-engagement corroboration this session.
  - 2026-12-16 — https://arxiv.org/abs/2612.27612 — Mohammad Alattar, Diego Corro, John Harvey,
    "The Klingenberg-Sakai conjecture and uniform positive pinching on $S^2\times S^3$." Abstract +
    authors verified via direct arXiv API fetch this session (same math.DG sweep) — an independent,
    differently-constructed counterexample one day earlier, same ambient manifold.
- notes: 2026-12-18 (daily, seed creation): caught via today's math.DG title-triage. Two independent
  groups disproving the same decades-old named conjecture within 24 hours clears the domain-cadence
  landmark bar (long-standing + independently engaged) decisively; below the ≥3-group DIRECTION bar
  but a landmark on its own merits. Watch for: a third independent treatment (would also satisfy the
  multi-group convergence bar), and commentary from the comparison-geometry community
  (Petrunin/Rong/Tuschmann circle).

### OpenAI's claimed proof of the STRONG (full) Birch–Swinnerton-Dyer conjecture over every number field, Sato-Tate equidistribution, finiteness of Tate–Shafarevich groups, the Riemann hypothesis for elliptic curves and symmetric powers, and the Tate conjecture for divisors in positive characteristic (families 386/387, unrefereed)
- stage: seed | confidence: high | first_seen: 2026-12-21 | last_evidence: 2026-12-29
- what: axis-1 LANDMARK CLAIM (arithmetic geometry), MAJOR ESCALATION this session —
  the single item this ledger's OpenAI mass-disclosure collection trend has explicitly watched
  for since 2026-10-07 ("the single biggest story this radar could register"), now claimed in
  FULL, not just its rank-equality half: on 2026-12-25, `github.com/openai/math` added
  result-family #387 (7 manuscripts, incl. 4 "Synthetic arithmetic cohomology" papers), claiming
  the EXACT BSD leading-coefficient formula — not merely rank equality — for EVERY abelian
  variety over EVERY number field (`The Birch and Swinnerton-Dyer conjecture for abelian
  varieties over number fields`), and specifically for every elliptic curve over ℚ (`The strong
  Birch and Swinnerton-Dyer conjecture for elliptic curves over ℚ`): this is the COMPLETE Clay
  Millennium Prize statement, closing exactly the gap the 2026-12-19 family #386 release (below)
  left open ("the leading Taylor coefficient itself is left undetermined"). Independent
  engagement arrived within 2 days: Andrew Sutherland (MIT — the same independent verifier
  already tracked on this ledger's RH/GRH and abc/Vojta trends) is running his comparator/
  multi-kernel Lean-verification protocol on an 11-challenge bundle drawn from scope document
  387, which ALSO includes two further named claims beyond BSD itself — Sato-Tate equidistribution
  for abelian varieties over number fields, and a partial case of Kato's main conjecture (a
  cyclotomic zeta-class length formula) — as of this session (2026-12-27 17:27 UTC) 70/88 checks
  have passed, 2 of 11 challenges fully verified (8/8), the rest at 6/8 with the comparator/
  paranoid-kernel runs still in progress; Sutherland's own page states explicitly that kernel
  verification does NOT confirm the Lean statements match the Clay Institute's official problem
  description, nor adjudicate the mathematics — a formal-consistency check, not a proof review.
  EXTREME hype-skepticism caution unchanged: wholly AI-generated (an unreleased OpenAI internal
  model), completely UNREFEREED prose, and even the in-progress Lean verification is explicitly
  NOT a correctness confirmation. Still, this is the single most significant claim this radar has
  tracked to date if any part holds — raised confidence low→medium given the live, named,
  independent verification activity (not mathematical confirmation) now underway, track the
  vetting OUTCOME.
  Below (family 386, 2026-12-19) is the original, narrower rank-equality release this family 387
  escalation supersedes in scope but does not retract — kept as the origin of this thread: on
  2026-12-19, `github.com/openai/math` added result-family #386, FOUR manuscripts claiming: (1) Theorem 1.1, "For every elliptic curve
  $E/\mathbb{Q}$, $\mathrm{rank}\,E(\mathbb{Q}) = \mathrm{ord}_{s=1}L(E,s)$" — the RANK EQUALITY
  half of the Birch and Swinnerton-Dyer conjecture (1965), ONE OF THE SEVEN CLAY MILLENNIUM PRIZE
  PROBLEMS, for EVERY elliptic curve over $\mathbb{Q}$ (the leading Taylor coefficient itself is
  left undetermined — the "refined" BSD formula is not claimed); (2) finiteness of the
  Tate–Shafarevich group $Ш(A/k)$ for EVERY abelian variety over EVERY number field (Tate's
  finiteness conjecture, itself famous and open since the 1960s, previously known only in cases
  of Mordell-Weil/Selmer rank $\le1$ — see the companion BSD-case entry already tracked on the
  parent collection trend below); (3) the Riemann hypothesis for the Hasse–Weil $L$-function of
  every elliptic curve $E/\mathbb{Q}$ AND all its symmetric powers $\mathrm{Sym}^mE$ (a restricted
  case of the Grand Riemann Hypothesis); (4) the Tate conjecture for divisors on smooth proper
  varieties of any dimension over finitely generated fields of positive characteristic (Tate,
  1963), with the corollary that BSD rank equality and $Ш$-finiteness ALSO hold for every abelian
  variety over every global function field. EXTREME hype-skepticism caution, the HEAVIEST this
  ledger applies: wholly AI-generated (an unreleased OpenAI internal model), completely
  UNREFEREED, zero independent engagement found this session (the disclosure is 2 days old at
  fetch time). If even the rank-equality half of BSD over $\mathbb{Q}$ held up to scrutiny, this
  would be the single most significant mathematical claim this radar has tracked to date — track
  the vetting OUTCOME, do not adjudicate the mathematics.
- evidence:
  - 2026-12-19 — https://raw.githubusercontent.com/openai/math/main/history.md — OpenAI's own
    changelog, opened directly via `raw.githubusercontent.com` this session: confirms the Dec 19
    date, the four-manuscript family, and the stated scope (rank equality over ℚ; general
    Tate–Shafarevich finiteness; RH for elliptic curves/symmetric powers; Tate conjecture for
    divisors in positive characteristic with the function-field BSD/Ш corollary).
  - 2026-12-19 — https://raw.githubusercontent.com/openai/math/main/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/paper.pdf
    — OpenAI, "On the Birch and Swinnerton-Dyer Conjecture for elliptic curves over ℚ": PDF opened
    and read (introduction + Theorem 1.1) directly via `raw.githubusercontent.com`/`pdftotext` this
    session. States the rank conjecture as Wiles's Clay Millennium formulation, surveys the prior
    partial-case literature (Coates–Wiles, Gross–Zagier–Kolyvagin, Kato, Skinner, W. Zhang,
    Bhargava–Skinner–Zhang, and this ledger's own already-tracked Selmer-corank-$\le1$ BSD-case
    preprint [37]) at length, and sketches a new arithmetic-intersection-theoretic approach (a
    Frobenius-graph analogue of the function-field case) distinct from the Euler-system methods
    used in all prior partial cases.
  - 2026-12-19 — https://raw.githubusercontent.com/openai/math/main/preprints/Finiteness-of-Tate-Shafarevich-groups-of-abelian-varieties-over-number-fields-December-19-2026/paper.pdf
    — OpenAI, "Finiteness of Tate–Shafarevich groups of abelian varieties over number fields":
    PDF opened directly this session (title/abstract/opening section); states the Cassels/Tate
    finiteness conjecture as its target and claims it in full generality.
  - 2026-12-19 — https://raw.githubusercontent.com/openai/math/main/preprints/The-Riemann-hypothesis-for-elliptic-curves-over-Q-and-their-symmetric-powers-December-19-2026/paper.pdf
    — OpenAI, "The Riemann hypothesis for elliptic curves over ℚ and their symmetric powers": PDF
    opened directly this session; abstract claims all zeros of the completed $L$-function of
    $\mathrm{Sym}^mE$ have real part $(m+1)/2$ for every $m\ge1$, via an arithmetic analogue of
    Frobenius-graph intersection theory.
  - 2026-12-19 — https://raw.githubusercontent.com/openai/math/main/preprints/The-Tate-conjecture-for-divisors-in-positive-characteristic-December-19-2026/paper.pdf
    — OpenAI, "The Tate conjecture for divisors in positive characteristic": PDF opened directly
    this session; Main Theorem claims surjectivity (integrally, over finite fields) of the divisor
    cycle class map for smooth proper varieties of any dimension over characteristic-$p$
    finitely-generated fields, with the function-field BSD/Sha corollary stated explicitly.
  - 2026-12-21 — https://hexagonmath.org/2612.05102v1 — a SEPARATE, same-week claim from a
    DIFFERENT AI-watch-lane venue (hexagonmath.org, not OpenAI): "The Birch-Swinnerton-Dyer Rank
    Conjecture Holds; Tate-Shafarevich Groups Are Finite Across Finitely Generated
    Positive-Characteristic Fields" — proves the Tate-Shafarevich group finite (including its
    $p$-primary part, no reduction/transcendence-degree hypotheses) for every abelian variety over
    every finitely generated positive-characteristic field $K$, with the corresponding
    Mordell-Weil rank equality. Abstract opened directly via `curl` this session (today's
    hexagonmath batch triage). STRIKING CONVERGENCE SIGNAL: two independent, unaffiliated
    AI-disclosure venues published essentially the SAME positive-characteristic BSD/
    Tate-Shafarevich result within days of each other (OpenAI 2026-12-19, hexagonmath 2026-12-21)
    — doubled hype-skepticism caution applies (neither is independent human verification; this
    could reflect a genuinely "in the air" technique becoming tractable, both models drawing on
    the same recent literature, or one echoing the other), but it is nonetheless the kind of
    same-target convergence this ledger's trend bar watches for. Does NOT independently
    corroborate the ℚ-rank-equality or RH-for-elliptic-curves claims above, only the
    positive-characteristic/Tate-conjecture-for-divisors corner.
  - 2026-12-25 — https://raw.githubusercontent.com/openai/math/main/preprints/The-Birch-and-Swinnerton-Dyer-conjecture-for-abelian-varieties-over-number-fields-December-25-2026/paper.pdf
    — OpenAI, "The Birch and Swinnerton-Dyer conjecture for abelian varieties over number fields"
    (family 387): PDF opened and read (abstract + Theorem 1.1) directly via
    `raw.githubusercontent.com`/`pdftotext` this session. Theorem 1.1 gives the FULL BSD formula
    $L^{(r)}(A/K,1)/r! = \Omega_K(A)R_K(A)\#Ш(A/K)\prod_v c_v(A) / (\#A(K)_{tors}\#A^\vee(K)_{tors})$
    for every abelian variety $A$ over every number field $K$ — the exact leading-coefficient
    formula, using a new "synthetic arithmetic cohomology" volume-comparison technique (companion
    papers Synthetic arithmetic cohomology I–IV, same-day release, not independently opened this
    session).
  - 2026-12-25 — https://raw.githubusercontent.com/openai/math/main/preprints/The-strong-Birch-and-Swinnerton-Dyer-conjecture-for-elliptic-curves-over-Q-December-25-2026/paper.pdf
    — OpenAI, "The strong Birch and Swinnerton-Dyer conjecture for elliptic curves over ℚ"
    (family 387): PDF opened and read (abstract + Theorem 1.1) directly this session. Theorem 1.1
    gives the exact BSD leading-coefficient formula for every elliptic curve $E/\mathbb{Q}$ of
    every rank, also claiming algebraic independence of the values $L(E,m)$, $m\ge2$, over the
    field of periods.
  - 2026-12-29 (page "last updated 2026-12-29 06:46 UTC") — https://math.mit.edu/~drew/full-bsd —
    Andrew Sutherland (MIT), "Verification of Lean proofs of the Birch and Swinnerton-Dyer and
    Sato-Tate conjectures for abelian varieties over number fields": page re-opened directly this
    session — COMPLETE: ALL 88 of 88 checks now PASS across all eleven comparator challenges (up
    from 70/88, only 2/11 fully verified, at the 12-27 snapshot). Two challenges passed on the
    published commit; the other nine required two patches the authors supplied — NOT correctness
    fixes: the page states plainly that on the commit as published "Lean's own kernel could not
    complete its check of their exports for lack of memory," and the patches are memory/
    performance fixes, not changes to the mathematical content. Every one of the eleven challenge
    statements — the full BSD formula for every abelian variety over every number field, the
    strong BSD formula for every elliptic curve over ℚ, RH for elliptic curves over ℚ, Sato–Tate
    equidistribution, ℓ-independence of monodromy groups, a prescribed-Tate–Shafarevich-group
    existence result, and a partial case of Kato's main conjecture, among others — now depends
    only on the three standard Lean axioms (`propext`, `Classical.choice`, `Quot.sound`), checked
    via comparator plus four further kernels on isolated machines. The page repeats, unchanged,
    that this does NOT establish the Lean statements match the Clay Institute's official problem
    description, nor adjudicate the mathematics — a kernel/comparator consistency check, not a
    proof review. A `WebSearch` this session found no named mathematician beyond Sutherland
    commenting yet, and press coverage (DataCamp, The Next Web, Cryptobriefing) confirms the
    claim remains independently unconfirmed at the mathematics level; under Clay's own rules a
    solution must additionally be published, survive 2 years, and win general acceptance before
    the Institute would consider the prize.
  - 2026-12-28 (hexagonmath pubDate) — https://hexagonmath.org/2612.11984v1 — "The Tate Conjecture
    for Every Member of Families of Cyclic Covers, and the Birch and Swinnerton-Dyer Conjecture
    over Function Fields": proves the Tate conjecture for divisors for every smooth member of
    several families of cyclic-cover surfaces (explicit characteristic ranges), deducing cases of
    BSD over function fields — the paper's own meta-description states explicitly "these divisor
    Tate and Birch–Swinnerton-Dyer conclusions are special cases of more general results proved by
    OpenAI on 19 December 2026; the arguments given here are INDEPENDENT of that work," using
    integral $p$-adic Hodge theory rather than OpenAI's synthetic-arithmetic-cohomology machinery.
    A genuine independent-method confirmation of special cases of the already-tracked family-386
    Tate/BSD-over-function-fields claim — the first of this trend's claims to receive an
    independently-derived (not merely independently-checked) corroboration. Opened and read
    directly via `curl` this session (today's hexagonmath `/rss/all` batch triage).
- notes: 2026-12-30 (daily, CONFIDENCE RAISED medium→high): Sutherland's verification of OpenAI's
  family-387 Lean challenges is now COMPLETE (88/88 checks, all eleven challenges, standard axioms
  only — see evidence above), the strongest kernel-level signal this ledger's evidentiary scale
  offers; combined with the SAME-WEEK independent human derivation (via an unrelated method,
  $p$-adic Hodge theory) of special cases of the Tate/BSD-over-function-fields claim
  (hexagonmath 2612.11984, evidence above), this now meets the "≥2 independent authoritative
  sources... on concrete artifacts" confidence-to-high bar this ledger applied to the abc-
  conjecture trend on the same evidentiary combination (a completed outside kernel audit plus an
  independent derivation). Still held short of a correctness read of the mathematics itself: no
  named mathematician beyond Sutherland has commented, and per Clay's own rules a Millennium Prize
  resolution requires publication, a 2-year survival period, and general community acceptance —
  this raise reflects the formal-verification/independent-derivation evidentiary bar this ledger
  tracks, not a claim that BSD is settled. last_evidence advances 2026-12-27 → 2026-12-29.
- notes: 2026-12-27 (daily): MAJOR ESCALATION — OpenAI's 2026-12-25 family 387 claims the
  COMPLETE Birch–Swinnerton-Dyer conjecture (exact leading coefficient, not just rank equality)
  for every abelian variety over every number field, closing the gap family 386 (2026-12-19) left
  open; caught this session via the routine AI-watch-lane re-check of `github.com/openai/math`'s
  `history.md`. Independent engagement found THE SAME SESSION: Andrew Sutherland's in-progress
  Lean-kernel verification (math.mit.edu/~drew/full-bsd, 2026-12-27) is the first outside
  engagement with this specific family-387 escalation — raised confidence low→medium on the
  strength of this live, named verification activity (not a correctness confirmation). Chase as
  the TOP priority every future session: watch for (a) Sutherland's verification completing (9
  challenges still running at fetch time), (b) any comparison of the Lean statements against the
  Clay Institute's official problem description, (c) named mathematician commentary beyond
  kernel-check mechanics (Wiles, Kato, Bhargava, Skinner, W. Zhang, or the broader
  arithmetic-geometry community).
- notes: 2026-12-21 (daily, seed creation): caught via today's routine re-check of
  `github.com/openai/math`'s own `history.md` (the AI-watch-lane sweep this ledger has performed
  every run since Oct 7 specifically to catch this). Split out of the parent "OpenAI's mass
  mathematical-results disclosure" collection trend below, same precedent as abc/Vojta/Yang-Mills/
  quasi-RH/matrix-multiplication-exponent, given the extraordinary, Millennium-Prize-tier scale of
  this specific family. FLAG "unrefereed preprint — claim," maximum caution across all four
  component claims. Chase as the TOP priority every future session until a vetting signal
  (referee report, independent human re-derivation, or named-expert commentary — Wiles, Kato,
  W. Zhang, Bhargava, Skinner, or the broader arithmetic-geometry community) appears; also watch
  the already-tracked parent collection trend's existing "BSD case" partial-result evidence for
  any cross-reference or retraction triggered by this broader claim.

### OpenAI's claimed proof of Talagrand's conjecture (expectation vs. fractional-expectation thresholds), with the Ascoli–He–Park–Talagrand graph-decomposition conjecture
- stage: seed | confidence: medium | first_seen: 2026-12-30 | last_evidence: 2026-12-30
- what: axis-1 LANDMARK CLAIM, split from the OpenAI mass-disclosure trend (same precedent as the
  quasi-RH/spacetime-Penrose/Propeller/Harary-Hill splits). Talagrand's 2010 conjecture — that the
  expectation and fractional-expectation thresholds of a down-closed family are always within a
  universal constant factor of each other, a further refinement of the threshold-theory circle
  that includes the Kahn–Kalai expectation-threshold conjecture resolved by Park–Pham (2022
  Breakthrough Prize-cited work) — is claimed proved by OpenAI's internal model (result-family
  #175 per `CONTENTS.md`), with constant $25\cdot512^4$, plus a derived graph-decomposition
  conjecture of Ascoli, He, Park, and Talagrand (every graph's edges split into a universally
  bounded number of fixed pieces, each with bounded containment threshold). 16 years old (≥15) and
  a named conjecture directly in the lineage of a Breakthrough-Prize-adjacent result (Park, a
  co-author of the derived conjecture, is also a co-prover of the Kahn–Kalai resolution) —
  independently engaged the same day this session found it: an anonymous exposition restructures
  OpenAI's proof as an explicit randomized construction, simplifies several steps, "improves the
  constant considerably," and gives an explicit example showing the true constant cannot be
  smaller than $6/5$ — a genuine technical improvement, not mere restatement. MAXIMUM
  unrefereed-preprint + AI-disclosure-lane caution: the OpenAI primary is wholly AI-generated and
  unrefereed; the improving exposition is itself a fresh, uncited preprint.
- evidence:
  - 2026-09-23 (per `CONTENTS.md`; disclosed 2026-10-06) — https://raw.githubusercontent.com/openai/math/main/CONTENTS.md
    — result-family #175, "Talagrand's expectation thresholds, discrete convexity, and graph
    decompositions": states the universal-constant-factor bound between expectation and
    fractional-expectation thresholds, resolving "Talagrand's discrete-convexity conjecture," with
    the Ascoli–He–Park–Talagrand graph-decomposition corollary. `CONTENTS.md` opened directly via
    `raw.githubusercontent.com` this session.
  - 2026-12-29 (v1) — https://arxiv.org/abs/2612.46441 — "Fractional vs. expectation thresholds:
    An exposition of a variation of OpenAI's proof of Talagrand's Conjecture": restructures
    OpenAI's proof as an explicit randomized fractional-cover-to-cover construction, simplifies
    several steps, "improves the constant considerably," and gives an explicit lower bound of
    $6/5$ on the true optimal constant. Abstract + full description verified via direct arXiv
    page fetch this session (math.CO category-rotation title-triage, "conjecture" keyword hit).
- notes: 2026-12-30 (daily, seed creation/split): caught via today's math.CO category-rotation
  title-triage sweep, which named the OpenAI connection directly; confirmed against
  `github.com/openai/math`'s own `CONTENTS.md` (result family #175) before splitting out, per this
  ledger's standing practice for an individually-famous named conjecture inside the batch
  producer's disclosure. Watch for: whether the exposition's improved constant draws further
  engagement, a referee outcome, or commentary from Kahn/Kalai/Park on the threshold-theory
  connection.

### OpenAI's claimed counterexample to the coarse Novikov conjecture
- stage: seed | confidence: medium | first_seen: 2026-12-30 | last_evidence: 2026-12-30
- what: axis-1 LANDMARK CLAIM, split from the OpenAI mass-disclosure trend (same precedent as
  Talagrand's conjecture above). The coarse Novikov conjecture — a large-scale-geometry analogue
  of the classical Novikov conjecture, formulated within John Roe's coarse Baum–Connes framework
  developed in the 1990s and the primary vehicle (via Guoliang Yu's property-A/coarse-embeddability
  results) for the strongest unconditional partial resolutions of the Novikov conjecture itself —
  long-standing (≥15 years, tracing to 1990s coarse-geometry foundations) and a central, actively
  studied question in coarse geometry/operator K-theory. OpenAI's internal model claims a
  disproof: a uniformly discrete, bounded-geometry space (a coarse disjoint union of finite,
  uniformly-bounded-degree graphs over discs in $\mathbb Z^2$) whose maximal/ordinary coarse
  assembly map is not rationally injective (result family #307 per `CONTENTS.md`), via an
  infinite-order class in coarse $K$-homology whose image under the assembly map vanishes, proved
  using the uniform spectral gap (property $(T)$) of $\mathrm{SL}_3(\mathbb Z)$. Independently
  engaged the same day this session found it: an anonymous human exposition reconstructs the
  averaging-over-fibers argument for why the coarse index vanishes and the Rips-complex argument
  for why the class has infinite order — a worked re-derivation, not mere restatement. MAXIMUM
  unrefereed-preprint + AI-disclosure-lane caution: wholly AI-generated, unrefereed.
- evidence:
  - 2026-09-23 (per `CONTENTS.md`; disclosed 2026-10-06) — https://raw.githubusercontent.com/openai/math/main/CONTENTS.md
    — result-family #307, "Failure of rational injectivity for maximal coarse assembly": states
    the construction (a coarse disjoint union of finite graphs, infinite-order kernel class) and
    its companion, "disproving the rational coarse Novikov conjecture" for reduced coarse
    assembly. `CONTENTS.md` opened directly via `raw.githubusercontent.com` this session.
  - 2026-09-23 — https://raw.githubusercontent.com/openai/math/main/preprints/A-counterexample-to-the-coarse-Novikov-conjecture-September-23-2026/paper.pdf
    — OpenAI, "A counterexample to the coarse Novikov conjecture": states the disproof directly —
    "ordinary coarse assembly need not be rationally injective for uniformly discrete spaces of
    bounded geometry" — via an infinite-order class in degree-one coarse $K$-homology whose image
    under assembly in the $K$-theory of the reduced, locally compact Roe algebra vanishes.
    Confirmed present in `CONTENTS.md` this session; PDF path verified, not independently
    `pdftotext`-read in full this session (time-budget).
  - 2026-12-29 (v1) — https://arxiv.org/abs/2612.46773 — "Notes on a Counterexample to the Coarse
    Novikov Conjecture": an independent exposition reconstructing the construction in detail —
    the coarse disjoint union of finite connected graphs over discs in $\mathbb Z^2$, the oriented
    boundary-circle class $\alpha\in KX_1(X)$, the averaging-over-fibers argument (using the
    uniform spectral gap of $\mathrm{SL}_3(\mathbb Z)$) for why the coarse index of $\alpha$
    vanishes, and the Rips-complex-to-$S^1$ map argument for why $\alpha$ has infinite order.
    Abstract + full description verified via direct arXiv page fetch this session (math.OA
    category-rotation title-triage, "counterexample" + "conjecture" keyword hit).
- notes: 2026-12-30 (daily, seed creation/split): caught via today's math.OA category-rotation
  title-triage sweep; confirmed against `github.com/openai/math`'s own `CONTENTS.md` (result
  family #307) before splitting out. Watch for: independent engagement from coarse-geometry/
  operator-K-theory specialists (Yu, Willett, Weinberger, Dadarlat), a referee outcome, or a found
  gap.

### Refutation of Thomas' Conjecture (1991) for homogeneous structures of finite relational signature
- stage: seed | confidence: medium | first_seen: 2026-12-30 | last_evidence: 2026-12-28
- what: axis-1 DOMAIN-CADENCE LANDMARK (model theory). Simon Thomas's 1991 conjecture states that a
  countable homogeneous structure in a FINITE RELATIONAL language has only finitely many
  first-order reducts up to interdefinability (equivalently, finitely many closed supergroups of
  its automorphism group inside the full symmetric group). 35 years old and independently engaged
  for decades — Thomas himself settled the random graph/hypergraph cases, Bodirsky–Pinsker–
  Pongrácz the random ordered graph, and others the binary-branching $C$-relation and further
  classes — the conjecture's finite-relational-language form specifically had survived a 2016
  Bodor–Cameron–Szabó counterexample (which used a non-relational signature, e.g. the countable
  atomless Boolean algebra, and so left the relational case explicitly open per that paper's own
  caveat, confirmed via `WebSearch` this session). This preprint closes that remaining case:
  constructs a countably infinite homogeneous structure in a FINITE RELATIONAL language with
  $2^{\aleph_0}$ reducts up to first-order interdefinability, refuting the conjecture outright in
  its hardest, still-open form. Human-authored, no AI-assistance disclosed — standard
  unrefereed-preprint caution only.
- evidence:
  - 2026-12-28 (v1) — https://arxiv.org/abs/2612.46848 — "Encodings into finitely homogeneous
    structures: Thomas' Conjecture": constructs the $2^{\aleph_0}$-reduct finite-relational-
    language counterexample. Abstract verified via direct arXiv page fetch this session (math.LO
    category-rotation title-triage).
- notes: 2026-12-30 (daily, seed creation): caught via today's math.LO category-rotation
  title-triage sweep; the conjecture's 1991 origin, decades of partial-case engagement, and the
  non-relational-signature caveat on the 2016 Bodor–Cameron–Szabó counterexample (which left the
  relational form open) confirmed via `WebSearch` this session before seeding, per the hard rule
  against guessing significance. Watch for: referee outcome, and any commentary from the model-
  theory community (Bodirsky, Pinsker, Macpherson, Simon) on whether the construction is
  considered to close the conjecture cleanly.

### A solution to the closed geodesic problem for simply connected manifolds (unrefereed preprint — claim)
- stage: seed | confidence: low | first_seen: 2026-12-21 | last_evidence: 2026-12-16
- what: axis-1 LANDMARK CLAIM (Riemannian geometry/dynamics): claims that every simply connected
  closed Riemannian manifold $M$ of dimension at least two admits infinitely many geometrically
  distinct prime closed geodesics — the general "closed geodesic conjecture," open in this
  generality since Poincaré-era questions on closed geodesics and Gromoll–Meyer's 1969 partial
  criterion (free-loop-space Betti numbers unbounded $\Rightarrow$ infinitely many closed
  geodesics), with further partial progress by Vigué-Poirrier–Sullivan (rational-homotopy
  criterion), Hingston (generic/bumpy metrics), Rademacher, Bangert, and Franks's 1992 resolution
  for $S^2$ specifically — ~57+ years old on the Gromoll–Meyer formalization, longer on the
  underlying question, and independently engaged by that entire multi-decade partial-cases
  literature. The method combines Morse theory on the free loop space, length/filling estimates
  from string topology, and $S^1$-equivariant localization under $p$-fold iteration, deriving a
  contradiction (if only finitely many closed geodesics existed) from a mod-$p$ reduction of a
  rational Sullivan-model trace computation. Unrefereed preprint — claim.
- evidence:
  - 2026-12-16 — https://arxiv.org/abs/2612.26942 — Yi Wang, "A solution to the closed geodesic
    problem for simply connected manifolds." Abstract + author verified via direct arXiv API fetch
    this session (math.AT category-rotation title-triage — the first sweep of math.AT in this
    lap; a GENUINE multi-day capture-leak closed same-day, not a stale miss, since this category
    had not yet been covered since the 12-18 lap began).
- notes: 2026-12-21 (daily, seed creation): caught via today's math.AT title-triage. Clears the
  domain-cadence landmark bar on long-standing + independently-engaged grounds (a famous,
  textbook-level open problem in dynamics/differential geometry, not merely a technical named
  conjecture). Hype-skepticism caveat: single preprint, no co-authors, not yet refereed or
  independently checked — watch for commentary from the closed-geodesics community (Hingston,
  Bangert, Rademacher, or the broader symplectic/Morse-theory circle).

### An exact solution to the three-dimensional Ising model (unrefereed preprint — claim, EXTREME caution)
- stage: seed | confidence: low | first_seen: 2026-12-21 | last_evidence: 2026-12-30
- what: axis-2/3 LANDMARK CLAIM (mathematical/statistical physics): claims an exact closed-form
  solution for the dimensionless pressure (free energy) of the three-dimensional Ising model with
  ferromagnetic nearest-neighbour interactions on the simple cubic lattice, valid at all positive
  temperatures and for arbitrary real uniform magnetic fields including the critical point, with
  explicit formulas for the critical temperature, spontaneous magnetization, and the critical
  exponent of specific heat derived via differential Galois theory applied to a series
  representation of the pressure. The exact solution of the 3D Ising model has been one of the
  single most famous open problems in statistical mechanics since Onsager's 1944 exact solution of
  the 2D case — ~80+ years open, textbook-famous far beyond its own subfield (arguably THE
  canonical "hard problem" of classical statistical physics, unlike the exactly-solvable 2D case).
  The authors state the main theorems were "formally verified in Lean 4" (self-reported this
  session, not independently confirmed via a separate Lean-checker run). MAXIMUM hype-skepticism
  caution, on a par with the BSD/RH claim above: an extraordinary claim of this magnitude in a
  mature, heavily-studied field demands extraordinary independent scrutiny before any weight is
  given to its correctness; "formally verified" claims in this ledger's own experience (e.g. the
  AxiomMath/hexagonmath AI-watch lane) have sometimes concealed obfuscated or incomplete
  formalizations.
- evidence:
  - 2026-12-18 — https://arxiv.org/abs/2612.31314 — Jinzheng Li, Yuqi Li, Yidi Qi, Hao-Yu Sun, "An
    exact solution to the three-dimensional Ising model: the arithmetic construction." Abstract +
    authors verified via direct arXiv API fetch this session (hep-lat title-triage, physics-
    priority standing sweep).
  - 2026-12-30 — https://arxiv.org/abs/2612.48504 — Murray T. Batchelor, Yuguan Li, "Is the
    three-dimensional Ising model integrable?": independent community engagement — proves the
    maximum number of spins in a non-scalar conserved-charge term grows at least logarithmically
    with layer period, restricting regular Yang-Baxter and tetrahedron constructions for the
    nearest-neighbour simple-cubic model. Does not address the claim directly but is the first
    independent technical response found on this trend, probing the integrability structure the
    claim would require. Abstract + authors verified via direct arXiv fetch this session (nlin.SI/
    math-ph title-triage).
- notes: 2026-12-21 (daily, seed creation): caught via today's hep-lat title-triage. Clears the
  domain-cadence landmark bar decisively on fame/age grounds (this is a first-of-kind resolution
  of arguably the most celebrated open exact-solvability problem in classical statistical
  mechanics). Zero independent engagement found this session (2-3 days old at fetch time) — flag
  "unrefereed preprint — claim" at MAXIMUM caution; chase next session for any statistical-
  mechanics/mathematical-physics community reaction (this would likely draw rapid, prominent
  commentary if the result is genuine, given the problem's fame — the ABSENCE of any reaction yet
  is itself unremarkable at 2-3 days' age but should be watched closely).
  - 2026-12-31 (daily): first independent technical engagement found (Batchelor-Li, evidence
    above) — restricts but does not refute the claim's integrability picture; still zero direct
    commentary on the original paper itself. last_evidence 2026-12-18 → 2026-12-30. Stage/
    confidence unchanged (`seed`/`low`) — one adjacent technical paper is not yet a vetting
    outcome.

### A frontier de Sitter model in M-theory, and companion chiral-lattice-gauge-theory work (OpenAI's new "GPT-Ada"/"Voyager" disclosure program)
- stage: seed | confidence: low | first_seen: 2026-12-22 | last_evidence: 2026-12-21
- what: axis-2 DOMAIN-CADENCE LANDMARK (string/M-theory, quantum gravity): a new construction of a
  metastable de Sitter vacuum at large radius in M-theory — the "simplest model yet of stable,
  accelerating expansion in M-theory" per OpenAI's own account — developed by three named,
  credentialed human physicists (G. Bruno De Luca, Eva Silverstein, Gonzalo Torroba; Silverstein is
  among the most senior figures in string cosmology) working with "GPT-Ada," the first model
  released through a new OpenAI program, "Voyager." The construction targets one of theoretical
  physics' most famous and long-contested open problems: finding a consistent, stable de Sitter
  (accelerating) vacuum within string/M-theory, a question tied directly to the 1998 discovery of
  cosmic acceleration (Nobel Prize 2011) and debated since at least KKLT (2003) — 20+ years old,
  made sharper and more contested by the "swampland"/dS-conjecture literature (Obied–Ooguri–
  Spodyneiko–Vafa, 2018) that argues such vacua may not exist in consistent quantum gravity at all.
  AI-ASSISTED (not purely AI-generated): named human co-authors with their own track record on
  this exact problem (an earlier, non-AI De Luca–Silverstein–Torroba paper on Casimir-force
  stabilization is cited as the immediate predecessor). Drew IMMEDIATE, pointed skepticism from a
  leading critic of the string landscape program (Peter Woit) the same day — independent expert
  engagement, albeit critical, not confirmatory. Unrefereed preprint — claim; flag accordingly.
- evidence:
  - 2026-12-18 (v1) — https://arxiv.org/abs/2612.30255 — G. Bruno De Luca, Eva Silverstein, Gonzalo
    Torroba, "A Frontier de Sitter model in M theory": abstract states the model is "developed with
    a frontier OpenAI model," combines OM5-plane/negatively-curved-twisted-torus/flux/Casimir/E8-
    wall-energy contributions, and finds "a metastable de Sitter minimum at large radius." Abstract
    + authors + date verified via direct arXiv API fetch this session.
  - 2026-12-21 — https://openai.com/index/gpt-ada-physics/ — OpenAI's own press release, "GPT-Ada
    helps physicists make progress on decades-old problems": confirms the de Sitter result and a
    companion Craig chiral-lattice-gauge-theory paper (routed as evidence on the existing Craig
    trend above) as the first two outputs of the new "Voyager" program's "GPT-Ada" model; names the
    classical antecedents the construction builds on (Giddings–Kachru–Polchinski; Horava–Witten).
    Page opened and read directly via `curl`/`WebFetch` this session.
  - 2026-12-21 — https://www.math.columbia.edu/~woit/wordpress/?p=16057 — Peter Woit, "The Anti-
    Singularity": names the paper directly, calls the research program it exemplifies "pseudo-
    science" (Woit's long-standing, named critical position on the string landscape), and separately
    notes the companion Craig chiral-fermion paper as "certainly not pseudoscience" by contrast —
    the first named-expert public reaction, critical rather than confirmatory. Post opened and read
    directly via `curl` this session (found via today's Not Even Wrong RSS sweep).
- notes: 2026-12-22 (daily, seed creation): caught via today's community-pulse sweep of Not Even
  Wrong, which named both the arXiv primary and the OpenAI press release directly; corroborated via
  Hacker News front page (same-day "OpenAI Voyager" / "GPT-Ada" stories). Clears the domain-cadence
  landmark bar on both fame (a Nobel-Prize-linked, 20+-year, famously contested problem) and
  independent-engagement grounds (Woit's immediate, named critical commentary) — the AI-ASSISTED
  (not purely AI-generated) and named-senior-co-author profile (Silverstein) distinguishes this from
  the ledger's more extreme "wholly AI-generated, anonymous/unreleased-model" entries, but the
  underlying de Sitter-in-string-theory question remains genuinely, deeply contested within the
  field independent of any AI involvement — track the vetting outcome, do not adjudicate the
  physics. A new OpenAI disclosure vector worth noting for SOURCES.md: "GPT-Ada" / the "Voyager"
  program, announced via `openai.com/index/` (not the `github.com/openai/math` channel already
  tracked) — same parent organization, no new source staging needed. Watch for: string-theory
  community technical engagement beyond Woit's non-technical skepticism, and further "Voyager"/
  GPT-Ada disclosures.

### A Lean 4 formalization of BCHM's existence of minimal models theorem (AxiomMath)
- stage: seed | confidence: medium | first_seen: 2026-12-22 | last_evidence: 2026-12-21
- what: axis-5 DOMAIN-CADENCE LANDMARK (formalized mathematics): AxiomMath released a complete Lean
  4 formalization of the main theorem of Birkar–Cascini–Hacon–McKernan (BCHM, 2010) — the landmark
  paper establishing existence of minimal models (and, under stronger hypotheses, canonical models)
  for varieties of general type in any dimension over the complex numbers, and finite generation of
  the canonical ring for every smooth projective (and, by extension, smooth proper) complex variety.
  BCHM is one of the central results of the minimal model program in birational algebraic geometry:
  it fed directly into Caucher Birkar's 2018 Fields Medal and Christopher Hacon & James McKernan's
  2018 Breakthrough Prize in Mathematics (Shigefumi Mori's 1990 Fields Medal covered the
  3-dimensional case BCHM generalized) — long-standing (16 years) and celebrated far beyond its own
  subfield by any reasonable reading of the landmark bar. This is a FORMALIZATION of an already-
  published, already-refereed theorem (not a new mathematical result), built on AxiomMath's own
  prior Mathlib-based Minimal Model Program and Stacks Project formalizations — the same
  "complete-Lean-formalization-of-a-major-existing-theorem" pattern as this ledger's CFSG, Faltings,
  and Weil Conjectures trends.
- evidence:
  - 2026-12-21 — https://axiommath.ai/research/bchm-formalization/ — AxiomMath, "Existence of
    Minimal Models, Formalized in Lean": states all three parts of BCHM's main theorem (minimal-
    model existence; canonical-model existence under stronger hypotheses; finite generation of the
    section/canonical ring) are formalized over ℂ, extended to smooth proper (not just projective)
    varieties, built atop AxiomMath's prior Minimal Model Program and Stacks Project Lean work, via
    the "spiraling induction" technique of the original BCHM proof. Page opened and read directly
    via `curl`/`WebFetch` this session (today's AI-watch-lane resumption of the axiommath.ai sweep,
    flagged owed since 2026-12-21).
- notes: 2026-12-22 (daily, seed creation): caught via today's resumed full AI-watch-lane sweep of
  `axiommath.ai/research/blog` (flagged incomplete in yesterday's report). Independent verification
  (a third party rebuilding/checking the Lean code outside AxiomMath) not yet found this session —
  standard caution for a self-published formalization claim, though a Lean kernel check is itself a
  meaningful self-vetting signal per this ledger's ζ(5)/Lehmer precedent. Watch for: third-party
  rebuild confirmation, and any commentary from birational geometers (Birkar, Hacon, McKernan, or
  the broader algebraic-geometry community) on the formalization's fidelity to the original proof.

### Resolution of Yates's Problem (minimal Turing degrees without strong minimal covers)
- stage: seed | confidence: medium | first_seen: 2026-12-22 | last_evidence: 2026-12-18
- what: axis-1 DOMAIN-CADENCE LANDMARK (mathematical logic, computability theory): Yates's Problem —
  described in the paper's own abstract as "one of the oldest open problems in computability
  theory" — asks whether every minimal Turing degree has a strong minimal cover. This preprint
  answers it NEGATIVELY, constructing a hyperimmune-free minimal Turing degree with the cupping
  property that provably has no strong minimal cover, via an explicit perfect-tree construction.
  C.E.M. Yates was a foundational figure in computability theory in the 1960s–70s; a problem bearing
  his name and still open after this long is textbook-level famous within the subfield. Single
  author; no AI-assistance disclosed in the abstract (a useful, non-AI counterpoint to most of this
  ledger's recent landmark catches). Unrefereed preprint — claim, standard caution.
- evidence:
  - 2026-12-18 (v1) — https://arxiv.org/abs/2612.30458 — Keshav Srinivasan, "Resolution of Yates's
    Problem: minimal degrees without strong minimal covers." Abstract + author + date verified via
    direct arXiv API fetch this session (math.LO listing-page title-triage, the exploration-slot's
    off-axis rotation incidentally landing on-axis — see today's coverage log). Srinivasan has a
    prior independent-set-theory track record already on this ledger (Sacks's Embedding Conjecture
    shown independent of ZFC, Lean-formalized).
- notes: 2026-12-22 (daily, seed creation): caught via today's math.LO title-triage (part of the
  category-rotation lap). Clears the domain-cadence landmark bar on fame-within-subfield + age
  grounds (the paper's own framing as "one of the oldest open problems" in a well-established field,
  consistent with Yates's 1960s-era work). Watch for: independent engagement from computability
  theorists (the Cooper/Lerman/Slaman/Soare circle), and whether Srinivasan's now-recurring presence
  on this ledger (Sacks's Embedding Conjecture; this) warrants a per-submitter note for a future
  retrospective.

### Group isomorphism testable in time polynomial in the group order (Qiao–Zhang; unrefereed preprint — claim)
- stage: seed | confidence: low | first_seen: 2026-12-23 | last_evidence: 2026-12-20
- what: axis-1/4-adjacent DOMAIN-CADENCE LANDMARK (algebra/complexity theory). The Group
  Isomorphism Problem — given two finite groups of order $N$ (by multiplication table), decide in
  polynomial time whether they are isomorphic — has been open since the 1970s (the
  Tarjan–Zalcstein generator-enumeration bound, $N^{\log N+O(1)}$, cited since Miller, STOC '78),
  with the best prior general bound only $N^{(1/4+o(1))\log N}$ (Rosenbaum, 2013) despite
  substantial recent progress on the related $n\times n\times n$-tensor-isomorphism problem
  (Sun, STOC '23; Ivanyos–Mendoza–Qiao–Sun–Zhang, FOCS '24). This preprint claims a
  $\mathsf{poly}(N)$-time algorithm for the general case, removing the long-standing
  quasi-polynomial barrier entirely — a first-of-kind resolution of a famous, ~48-year-old open
  algorithmic problem, long treated (alongside graph isomorphism) as a canonical hard case in
  complexity theory (surveyed repeatedly in CACM/ECCC; Babai's 2015 quasipolynomial graph-
  isomorphism result, which group isomorphism reduces TO but not FROM, is the closest precedent
  for the scale of this claim). UNREFEREED PREPRINT — CLAIM, high caution per the hard rules: 3
  days old at fetch time, no independent verification or expert commentary found this session.
  Track the vetting outcome; do not treat as resolved.
- evidence:
  - 2026-12-20 — https://arxiv.org/abs/2612.33273 — Youming Qiao, Chuanqi Zhang, "Testing
    isomorphism of finite groups in time polynomial in the group order": presents a
    $\mathsf{poly}(N)$-time algorithm deciding isomorphism of two order-$N$ finite groups; as a
    corollary, isomorphism of $n\times n\times n$ tensors over $\mathbb F_q$ is solvable in
    $q^{O(n)}$ time. Abstract + authors verified via direct arXiv API fetch this session
    (cs.DS Amendment-U standing-lane title-triage); fame/age of the Group Isomorphism Problem
    independently confirmed via `WebSearch` this session (CACM/ECCC/Wikipedia coverage of the
    Tarjan–Zalcstein-era open status and the Rosenbaum/Sun/Babai lineage).
- notes: 2026-12-23 (daily, seed creation): caught via today's cs.DS standing-lane title-triage
  (Amendment U). Clears the domain-cadence landmark bar on fame+age grounds (a problem open since
  the 1970s, treated as a canonical complexity-theory landmark alongside graph isomorphism) despite
  zero independent engagement yet — the magnitude of the claim (removing a 48-year quasi-polynomial
  barrier entirely) warrants tracking from day one rather than waiting in the queue, per this
  ledger's own practice for similarly outsized claims (cf. the 3SUM/APSP refutation, the matrix-
  multiplication-exponent claim). Watch for: a flaw report, independent code/proof verification, or
  expert commentary (Babai, Grochow, Rosenbaum, or the broader TCS community) in either direction.

### Proof of Birkhoff's 1915 retrograde orbit conjecture in the restricted three-body problem (Liu–Salomão; unrefereed preprint — claim)
- stage: seed | confidence: medium | first_seen: 2026-12-24 | last_evidence: 2026-12-19
- what: axis-1/2 DOMAIN-CADENCE LANDMARK (dynamical systems / symplectic geometry / celestial
  mechanics). George D. Birkhoff's 1915 conjecture on the planar circular restricted three-body
  problem — that the retrograde periodic orbit he proved exists on each bounded energy-surface
  component (for energies below the first Lagrange value) bounds a disk-like global surface of
  section — is 111 years old and has drawn decades of independent partial-result engagement by
  major symplectic geometers (Hofer–Wysocki–Zehnder's finite-energy-foliation methods;
  Hryniewicz–Salomão's prior work on the simply-covered case; numerical evidence from Ligon),
  beyond being tied to the broadly famous three-body problem itself. This preprint claims the FULL
  conjecture for all mass ratios and all energies below the first Lagrange value — Birkhoff's own
  original parameter range — via explicit symplectic coordinate changes verified with rigorous
  interval arithmetic, plus a companion 3-2-3 foliation result just above the critical energy.
  UNREFEREED PREPRINT — CLAIM: one of the two authors (Salomão) has a research history in this
  exact sub-area (prior partial results), which strengthens informed-attempt confidence but is not
  independent verification; zero outside engagement found this session (paper is 5 days old).
- evidence:
  - 2026-12-19 — https://arxiv.org/abs/2612.32098 — Lei Liu, Pedro A. S. Salomão, "Birkhoff's
    retrograde orbit conjecture in the planar circular restricted three-body problem": full proof
    for all mass ratios and energies below the first Lagrange value, via explicit symplectic
    coordinate changes and interval-arithmetic-verified convexity estimates. Abstract + authors
    verified via direct arXiv page fetch this session (math.DS/math.SG category-rotation
    title-triage); conjecture's 1915 origin, fame, and decades of independent partial-result
    engagement (Hofer–Wysocki–Zehnder, Hryniewicz–Salomão, Ligon) confirmed via `WebSearch` this
    session (MathWorld + arXiv prior-work citations).
- notes: 2026-12-24 (daily, seed creation): caught via today's math.SG category-rotation
  title-triage. Clears the domain-cadence landmark bar on fame+age grounds (111-year-old
  conjecture tied to G. D. Birkhoff and the classically famous three-body problem, with
  substantial independent engagement across decades by major symplectic geometers) despite the new
  proof itself being a single unrefereed preprint. Watch for: expert commentary from the
  symplectic-geometry/celestial-mechanics community (Hofer, Wysocki, Zehnder, or others who worked
  the partial cases), or an independent interval-arithmetic re-check given the proof's reliance on
  computer-verified estimates.

### First observation of a narrow H-dibaryon resonance-like structure between the $ΛΛ$ and $Ξ^-p$ thresholds (J-PARC E42; unrefereed preprint — claim)
- stage: seed | confidence: medium | first_seen: 2026-12-25 | last_evidence: 2026-12-25
- what: axis-3 DOMAIN-CADENCE LANDMARK (first-of-kind detection). The H-dibaryon — a hypothetical
  flavor-singlet six-quark (uuddss) state — was first proposed by Jaffe's 1977 MIT bag-model
  calculation (~49 years ago); his specific mass prediction was later excluded by double-Λ
  hypernuclei events, but a state near the $ΛΛ$ threshold has remained an actively pursued,
  experimentally unconfirmed target across decades (BNL, STAR, Belle, HAL QCD lattice
  calculations, and this experiment's own J-PARC E42 program). Using kaon-induced reactions on
  carbon nuclei at 1.8 GeV/c to cleanly populate the $S=-2$ channel, the collaboration observes a
  narrow resonance-like structure between the $ΛΛ$ and $Ξ^-p$ (not $ΞN$) thresholds: mass
  $2250.6\pm1.5$ (stat.) MeV/$c^2$, width $9.4\pm4.3$ (stat.) MeV, local significance $6.1σ$,
  global significance $5.6σ$ (look-elsewhere-effect-corrected). A genuine collaboration result
  (not solo/AI-assisted), but a discovery-tier claim — PROVISIONAL per the hype-skepticism rule
  until independent confirmation (an independent experiment, or a lattice-QCD calculation matching
  this specific mass/width) and peer review.
- evidence:
  - 2026-12-24 — https://arxiv.org/abs/2612.40369 — Jung et al. (J-PARC E42 collaboration), "First
    observation of an H-dibaryon state between the $ΛΛ$ and $Ξ^- p$ thresholds": abstract, author
    list, and statistics verified via direct arXiv API fetch this session (hep-ex category-rotation
    title-triage); H-dibaryon's 1977 Jaffe origin and subsequent experimental/lattice history
    (Nagara event exclusion of the original prediction, Belle's null $\Upsilon$-decay search, HAL
    QCD lattice results favoring a near-threshold state) confirmed via `WebSearch` this session.
- notes: 2026-12-25 (daily, seed creation): caught via today's hep-ex category-rotation
  title-triage (part of the physics-priority standing set). Clears the domain-cadence landmark bar
  as a first-of-kind detection (regardless of the conjecture-age/fame prong, which governs
  resolved-conjecture landmarks, not detections). Watch for: independent confirmation by another
  experiment (e.g. a J-PARC follow-up run, or a BNL/future facility search), a matching lattice-QCD
  calculation, and the referee outcome — a $5$–$6σ$ single-experiment claim for an exotic hadron is
  exactly the profile the hype-skepticism rule exists for (cf. this field's history of contested
  multiquark-state claims).

### A Lean-formalized proof of the cobordism hypothesis (Baez–Dolan, 1995), within Anthropic/David Jordan's quantum-topology "golden library"
- stage: seed | confidence: low | first_seen: 2026-12-26 | last_evidence: 2026-12-23
- what: axis-1/2/5 DOMAIN-CADENCE LANDMARK + AI-WATCH LANE, caught via a WEEKLY coverage-gap heal
  (anthropic.com/research went unswept by every daily this entire week — see this session's
  coverage review). David Jordan (quantum topologist, Univ. of Edinburgh, paid Anthropic
  consultant Jul–Dec 2026) and Anthropic engineers (lead: Shayne Longpre) publish a guest post
  describing a large-scale effort ("golden library") to formalize the current state of quantum
  topology in Lean: 421 "pinnacle" results (385 landmark theorems + 36 high-profile conjectures),
  1,819 supporting theorems, 24,957 definitions, ~77M lines of Lean, with a four-agent
  (cataloger/author/referee/auditor) pipeline and an nLab-style wiki explorer. The single
  landmark-bar-clearing item within it: a Lean treatment of the COBORDISM HYPOTHESIS (Baez–Dolan,
  1995 — foundational in quantum topology/TQFT, famously hard to even STATE correctly; Lurie
  sketched a proof in 2009 with disclosed gaps, Calaque–Scheimbauer supplied a key 2015
  definition), stated in ~15,661 lines/83 modules reducing to a ~10-line final statement. Jordan
  and Agnes Beaudry state they received, Dec 8, what they describe as "a complete referee report"
  of Lurie's proof (enhanced by the later Calaque–Scheimbauer work) — NOT independently verified
  this session. The library also claims coverage of geometric Langlands (no further detail given)
  and restates (not re-derives) the already-tracked FLT/RH Lean results as worked examples. HEAVY
  hype-skepticism + provenance caution: the post's own appendix states agents were instructed NOT
  to prove open conjectures, leaving the cobordism-hypothesis result's exact status ambiguous
  (theorem given Lurie's sketch as a license, or a fresh proof?); scale, error-rate, and the
  cobordism/RH claims are self-reported; an internal adversarial audit of 11 Anthropic-adjacent
  Lean libraries (incl. this one, FLT, RH, and a Hironaka resolution-of-singularities library)
  flagged 3,916 suspected critical/major-error items, NOT yet human-confirmed. Several listed
  contributors (Jordan, Beaudry, Nima Afkhami-Jeddi) are disclosed paid Anthropic contractors.
- evidence:
  - 2026-12-23 — https://www.anthropic.com/news/tools-for-a-golden-library — Jordan's guest post
    (Anthropic Science), opened directly via `WebFetch` this session: full scale/method/caveat
    detail as above.
  - 2026-12-23 — https://github.com/formal-math-library/quantum-topology/tree/4934c65 — the
    repository itself (commit 4934c65), referenced but NOT independently opened/audited this
    session (time-budget) — chase next session: confirm the cobordism-hypothesis Lean file
    actually compiles against a clean Mathlib checkout and locate the referee-report document
    Jordan/Beaudry describe.
- notes: 2026-W52 recalibration (weekly, seed creation): caught only via this session's coverage-
  gap heal of anthropic.com/research, which EVERY daily this week (12-21 through 12-25) logged as
  "not independently re-swept" — a genuine week-long coverage lie on a DAILY-tier source, now
  closed (see this week's report, Source strategy section). Seeded at `low` confidence (not
  `medium`): the cobordism hypothesis is long-standing (31 years) and famous within its subfield,
  clearing the landmark bar on age/fame, but the "complete referee report" claim is wholly
  unverified this session and the agents-told-not-to-prove-open-conjectures caveat directly
  undercuts confidence that this is a clean new resolution rather than a formalization of Lurie's
  already-sketched argument. Watch for: independent opening of the repository/referee-report
  document, any technical reaction from quantum-topology specialists (Jacob Lurie, Dan Freed,
  Claudia Scheimbauer, David Calaque), and whether the geometric-Langlands coverage claim resolves
  to anything citable. The two black-hole-physics results from the same coverage-gap heal
  (Hawking-Page transition abruptness at weak coupling in N=4 SYM; an exact modular-bootstrap mass
  bound M₁≤c/9.1266 for spinless 3D gravity, Anthropic, 2026-11-17) are routed to
  `observation_queue` instead — technical completions of a specific calculation, not named-
  conjecture resolutions, below this trend's own bar.

### OpenAI's claimed stable finite-time blowup for unforced 3D Navier–Stokes at every positive viscosity (family 388)
- stage: seed | confidence: low | first_seen: 2027-01-01 | last_evidence: 2026-12-31
- what: axis-1/2 DOMAIN-CADENCE LANDMARK CLAIM, direct Clay Millennium Problem relevance.
  `github.com/openai/math` disclosed (2026-12-31) a five-paper family claiming STABLE finite-time
  singularity formation for the unforced, incompressible 3D Navier–Stokes equations at EVERY
  positive viscosity ν>0: open balls of initial data (in H^3, L^∞, and L^3) around a fixed smooth
  compactly-supported velocity all blow up at a single point, with the blowup time/location
  depending Hölder-continuously on the data (Type-I blowup rate). This is a SECOND, independently
  produced claim of unforced 3D Navier–Stokes blowup this ledger tracks — a different
  author/method from the already-tracked Alpöge–Buckmaster–Coiculescu claim (above): OpenAI's is a
  stability/robustness result (an open ball of data, not one example) via pressure-feedback
  stabilizing a self-sustaining cascade, vs. that trend's vorticity-preparation route. Two
  independent groups now claim the same headline phenomenon within ~6 weeks — flagged for the
  weekly convergence check. Millennium-Problem-adjacent (Navier–Stokes existence/smoothness is a
  Clay Problem) — maximally celebrated, long-standing. MAXIMUM hype-skepticism caution: wholly
  AI-generated, UNREFEREED, zero independent engagement found this session (a same-day
  mathhelm.org discussion thread exists, intake only, not itself engagement).
- evidence:
  - 2026-12-31 — https://raw.githubusercontent.com/openai/math/main/history.md — OpenAI, "Robust
    blowup in unforced 3D Navier–Stokes" (family 388, Papers I–V): disclosure entry naming the
    five-paper family (vorticity preparation, harmonic fields, pressure feedback, stability of the
    cascade, returning profiles). Opened directly via `raw.githubusercontent.com` this session.
  - 2026-12-28 — https://github.com/openai/math/blob/main/preprints/Robust-blowup-in-unforced-3D-Navier-Stokes-IV-Stability-of-a-self-sustaining-cascade-December-28-2026/paper.pdf
    — Paper IV, "Stability of a self-sustaining cascade": Theorem 1.1 states the stable-first-
    singularity result (open H^3/L^∞/L^3 balls, Hölder-continuous blowup time/site). PDF opened
    and read directly (`curl`/`pdftotext`) this session.
- notes: 2027-01-01 (daily, seed creation): caught via the AI-watch-lane `openai/math` `history.md`
  check — the 12-31 daily explicitly logged "still family 387, no new family," so this entire
  388–391 batch posted after that session's check. Cross-reference: see the "Unforced finite-time
  blowup claimed for 3D incompressible Euler and Navier-Stokes (Alpöge-Buckmaster-Coiculescu)"
  trend (note added there this session) and the "OpenAI's mass mathematical-results disclosure"
  collection trend (last_evidence updated). Watch for: any response/comparison between the two
  NS-blowup claims; referee/expert reaction; this family's Lean-formalization status (not checked
  this session).

### OpenAI's claimed proof of the Grand Riemann Hypothesis and generalized Ramanujan conjecture for GL_n over every number field ("the arithmetic tensor curve," family 389)
- stage: seed | confidence: low | first_seen: 2027-01-01 | last_evidence: 2026-12-30
- what: axis-1 DOMAIN-CADENCE LANDMARK CLAIM — the single most sweeping Riemann-Hypothesis-class
  claim this ledger has logged. A 29-paper OpenAI family (`github.com/openai/math`, disclosed
  2026-12-31) claims that for EVERY number field F, every n≥1, and every unitary cuspidal
  automorphic representation π of GL_n(A_F): (a) every zero of its completed standard L-function
  lies on Re s=1/2 (the GRAND Riemann Hypothesis, not merely the extended-RH-for-Dirichlet-
  L-functions form already tracked), and (b) π is tempered at every place (the GENERALIZED
  RAMANUJAN CONJECTURE), with Selberg's 1/4 eigenvalue conjecture as a corollary. The series also
  claims a full global Langlands group with reciprocity/functoriality for GL_n, the strong Artin
  conjecture, Hasse–Weil for smooth proper varieties, Fontaine–Mazur (Hodge–Tate weights 0/1), and
  Bloch–Kato on orders of vanishing. This is OpenAI's THIRD distinct attack on RH-class statements
  this ledger tracks, landing in the SAME ~10-day window as TWO OTHER independent GRH/Langlands-
  reciprocity-class claims: the Alpöge-anonymous-Claude cluster (top of this ledger) and the
  `constantterm/gln` claim (new trend below, with a genuine independent Sutherland verification
  signal) — THREE separate groups now claiming Langlands-reciprocity/GRH-class results within
  about two weeks, flagged for the weekly's convergence check (each uses a distinct
  method/corpus, so not itself a merged multi-group trend). GRH is among the most famous open
  problems in mathematics — maximally celebrated, ancient. MAXIMUM hype-skepticism caution:
  wholly AI-generated, UNREFEREED, zero independent verification of THIS specific family found
  this session.
- evidence:
  - 2026-12-31 — https://raw.githubusercontent.com/openai/math/main/history.md — OpenAI, "The
    arithmetic tensor curve" (family 389, Papers I-XXIX plus sub-parts, with a reading guide):
    disclosure entry describing the claimed GRH/generalized-Ramanujan/Langlands-
    reciprocity/Fontaine-Mazur/Bloch-Kato results. Opened directly via `raw.githubusercontent.com`
    this session.
  - 2026-12-30 — https://github.com/openai/math/blob/main/preprints/The-arithmetic-tensor-curve-December-30-2026/VII/paper.pdf
    — Paper VII, "The grand Riemann hypothesis and the generalized Ramanujan conjecture": states
    the theorem exactly as above, introducing a coefficient V_π on "the arithmetic tensor curve."
    PDF opened and read directly (`curl`/`pdftotext`) this session.
- notes: 2027-01-01 (daily, seed creation): caught via the same `openai/math` `history.md` check as
  family 388. Cross-reference: the Alpöge-anonymous-Claude cluster and the new `constantterm/gln`
  seed trend below are independent, concurrent claims in the same problem space — flag for the
  weekly's convergence check and for whether any of the three groups cross-cite or dispute the
  others. Watch for: an independent verifier (e.g. Sutherland) running a comparator pass
  specifically on family 389's own Lean formalization (not located this session).

### OpenAI's claimed disproof of weak and strong cosmic censorship in vacuum general relativity ("Vacuum gravitational collapse," family 390)
- stage: seed | confidence: low | first_seen: 2027-01-01 | last_evidence: 2026-12-30
- what: axis-2 DOMAIN-CADENCE LANDMARK CLAIM. A six-paper OpenAI family (`github.com/openai/math`,
  disclosed 2026-12-31) claims an open set of smooth vacuum initial data in four spacetime
  dimensions for which BOTH Penrose's weak and strong cosmic censorship conjectures (1969) fail:
  no black hole forms in the maximal Cauchy development; light from arbitrarily large curvature
  reaches every direction at infinity before a finite last Bondi time; almost every freely-falling
  observer crosses a SMOOTH portion of the resulting Cauchy horizon into a continuum of
  conformally-inequivalent maximal smooth vacuum extensions; and the collapse can be produced from
  an exactly flat early past by incoming gravitational radiation alone. Cosmic censorship is one of
  the oldest, most famous open problems in mathematical GR — squarely celebrated beyond its own
  subfield and long-standing (57 years) — clears the landmark bar outright. MAXIMUM
  hype-skepticism caution: wholly AI-generated, UNREFEREED, zero independent engagement found this
  session; a VACUUM (matter-free) counterexample, if correct, would be an extraordinary result
  (known heuristic cosmic-censorship violators typically require matter/scalar fields) and should
  draw strong specialist scrutiny (none found yet from Christodoulou, Dafermos, or other named
  cosmic-censorship researchers).
- evidence:
  - 2026-12-31 — https://raw.githubusercontent.com/openai/math/main/history.md — OpenAI, "Failure
    of weak and strong cosmic censorship in vacuum" (family 390, Papers I-VI): disclosure entry
    describing the six-paper structure. Opened directly via `raw.githubusercontent.com` this
    session.
  - 2026-12-30 — https://github.com/openai/math/blob/main/preprints/Vacuum-gravitational-collapse-I-Failure-of-weak-and-strong-cosmic-censorship-in-vacuum-December-30-2026/paper.pdf
    — Paper I, "Failure of weak and strong cosmic censorship in vacuum": states the construction
    and the smooth-Cauchy-horizon/continuum-of-extensions/flat-early-past claims exactly as above.
    PDF opened and read directly (`curl`/`pdftotext`) this session.
- notes: 2027-01-01 (daily, seed creation): caught via the same `openai/math` `history.md` check as
  families 388/389/391. Closes any lingering axis-2 thinness for today decisively. Watch for: any
  reaction from mathematical-GR specialists (the cosmic-censorship literature is small and
  well-identified, so a lack of comment within a few weeks would itself be notable); scrutiny of
  the vacuum (no-matter) qualifier specifically.

### Claimed Lean proof of Langlands reciprocity, the Ramanujan/Selberg conjectures, and the grand Riemann hypothesis for GL_n over number fields (anonymous `constantterm/gln` repository; independent Sutherland comparator verification)
- stage: seed | confidence: low | first_seen: 2027-01-01 | last_evidence: 2026-12-31
- what: axis-1 DOMAIN-CADENCE LANDMARK CLAIM, PROMOTED from `observation_queue` (queued 2026-12-31
  at EXTREME caution after the prior session found its `Challenge.lean` file's VISIBLE portion —
  the first ~100k of ~1.79M chars — riddled with `sorry` placeholders and axiomatized
  Langlands-program hypotheses). This session found an independent verification page by Andrew
  Sutherland (MIT — the same verifier already tracked on the Alpöge-anonymous-Claude RH/GRH
  cluster), "last updated 2026-12-31," running his standard comparator-challenge protocol against
  `constantterm/gln` at commit `2e2c0bfdd88e` (129,496 Lean files, ~18.2M lines, Lean
  v4.34.1/Mathlib v4.34.1) against the repo's own `Challenge.lean`/`comparator.json` (3,858
  theorems, 29 in a `Results` namespace). RESULT: 6 of 8 checks PASS (challenge export, comparator,
  con-leche [±--compare], Lean paranoid, nanoda); 2 gave NO VERDICT for purely technical capacity
  reasons (con-ron's checker hit a capacity limit on a 99.7GB export — not a rejection); NOTHING
  was rejected; only the three standard Lean axioms (propext, Classical.choice, Quot.sound) were
  used. This is a MATERIAL UPDATE, not a resolution, of the tension flagged in the prior queue
  item: Sutherland's page explicitly notes the checks confirm the challenge STATEMENTS typecheck
  "but not whether those statements match their names" (the same statement-faithfulness caveat
  already tracked on the Alpöge cluster). UNRESOLVED: this session did NOT reconcile the prior
  day's direct-inspection finding (sorries in the visible portion of `Challenge.lean`) against
  today's finding (a full kernel pass with no extra axioms) — possible explanations include a repo
  update between sessions, or the visible portion read being unrepresentative scaffolding; flagged
  explicitly for the next session to re-open `Challenge.lean` in full and reconcile, rather than
  silently dropping the EXTREME-caution framing. A separate same-day Hexagon exposition paper by a
  named, credentialed mathematician (Michael O. Rubinstein, University of Waterloo, ORCID
  0000-0003-4607-0453) explaining the gln arguments "in classical terms" is independent-expert
  engagement, satisfying the landmark bar's "independently engaged by experts" prong on top of the
  claims' own celebrated/long-standing status (Langlands reciprocity ~1967, Ramanujan conjecture
  1916, Selberg 1965, RH 1859).
- evidence:
  - 2026-12-31 — https://github.com/constantterm/gln — the repository itself (README; file tree
    incl. `Challenge.lean`, `comparator.json`, folders AbcConjecture/ZilberPink/Reciprocity/
    Motives/PadicHodgeTheory): re-opened directly this session (3.0k stars, 623 forks — up from
    2.6k/544 the prior session, still gaining attention). Opened via `WebFetch` this session.
  - 2026-12-31 (page "last updated 2026-12-31") — https://math.mit.edu/~drew/gln/ — Andrew
    Sutherland's independent verification-status page: the 6-of-8-pass/2-no-verdict result
    described above, standard-axioms-only, commit `2e2c0bfdd88e`. Opened and read directly via
    `WebFetch` this session.
  - 2027-01-01 — https://hexagonmath.org/2701.00220v1 — Michael O. Rubinstein (U. Waterloo), "The
    Langlands program over number fields: ideas and structure of the proofs": an AI-assisted
    (Claude/Codex/Gemini) classical-terms exposition of the gln arguments, citing Sutherland's
    check result directly in its provenance statement; distinguishes steps the authors followed
    from statements used without independent verification. Opened and read directly via
    `WebFetch`/`curl` this session.
- notes: 2027-01-01 (daily, promoted from observation_queue to seed): the promotion is driven by
  the Sutherland verification + the Rubinstein exposition, both opened fresh this session — NOT by
  any change in this ledger's own view of the prior day's sorry-finding, which stays on record
  unreconciled (see "what," above). Held at confidence `low` (not `medium`, unlike the Alpöge
  cluster's `medium`): the unreconciled sorry-vs-kernel-pass tension is a genuine, unresolved red
  flag specific to this claim that the Alpöge cluster's own obfuscation controversy does not carry
  (that controversy is about naming, not about unproven content). Watch for: this session's own
  flagged re-open-and-reconcile task; whether Sutherland's page updates once con-ron's capacity
  limit is worked around; any cross-reference between this repository and the Alpöge-anonymous-
  Claude cluster (both anonymous, overlapping topic folders, never yet found citing each other).

## observation_queue

Signals not yet promoted to a trend. Format: `date — description — link if available`
(marked unverified unless the primary was opened this session).
- 2026-12-29 (v1) — OpenAI, "Newtonian explosions, computation and the semiclassical limit"
  (family 391, Papers I-V) — https://raw.githubusercontent.com/openai/math/main/history.md — Paper
  I settles Simon's (celestial-mechanics) Problem 1A on almost-everywhere global motion: for N≥6
  gravitating bodies, noncollision singularities occur on a set of POSITIVE phase volume for every
  choice of positive masses (disproving Simon's conjecture); for N≤5 the conjecture holds
  (proved). Further papers claim a traveling-binary construction, universal-computation/
  algorithmic-randomness results, and a semiclassical (ℏ→0) entanglement-divergence statement.
  Axis 1/2 (celestial mechanics/math-ph). Below landmark bar: Simon's conjecture is a respected,
  long-standing celestial-mechanics problem but not celebrated beyond its own subfield, and no
  independent engagement found this session (part of the same 388-391 `openai/math` batch as the
  three trends seeded above — see the "OpenAI's mass mathematical-results disclosure" collection
  trend). Disclosure entry + Paper I's abstract/Theorem 1.1 (arXiv-style PDF at
  `preprints/Sharp-phase-volume-thresholds-for-Newtonian-explosion-and-superhyperbolic-escape-December-29-2026/paper.pdf`)
  opened and read directly this session.
- 2027-01-01 (v1) — a bright trans-Neptunian-object/dwarf-planet CANDIDATE (provisionally "TESS
  TNO-2"), ~700-910 km across (~1/3 Pluto's diameter), independently co-discovered by an MIT team
  (Te Han et al., TESS blind search) and a University of Toronto PhD student (Nolan Koblischke)
  using Claude in under 5 hours — https://arxiv.org/abs/2611.18452 (Han, Audenaert, Shporer,
  Muthukrishna, Ricker, "Eleven Trans-Neptunian Objects and Eight Candidates Discovered by TESS,"
  2026-11-13, astro-ph.EP: 11 new TNOs + 8 candidates, diameters ~120-910 km) —
  https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data (Anthropic's
  2026-12-08 writeup of the Claude-assisted independent co-discovery and MPC submission). Axis 3
  (with an axis-5 AI-ASSISTED-DISCOVERY watch note per AGENTS.md — note the assistance, don't
  track the AI method itself). NOT yet MPC-designated/confirmed. Below landmark bar: a notable but
  not first-of-kind TNO detection (the underlying Han et al. paper reports eleven such objects in
  one batch). Both URLs opened and read directly this session; arXiv metadata cross-checked via
  the arXiv API.
- 2026-12-31 (v1, EXTREME CAUTION — self-admitted unchecked AI output) — Qiyuan Gu, "Lattice
  sphere packings of density d^{3-o(1)}2^{-d} in high dimensions" —
  https://hexagonmath.org/2612.02192v4 — claims a lattice-sphere-packing density lower bound of
  d^3·2^{-d} (up to a subexponential correction), improving the prior d²·log log d·2^{-d} bound
  (Gargava-Gröbner-Simkin) and disproving an upper bound conjectured by Akshay Venkatesh; the
  page states explicitly that "no part has been checked or understood by a human." Axis 1. Below
  bar (incremental density-exponent improvement, wholly AI-generated and self-admittedly
  unverified). Opened and read directly via `WebFetch` this session.
- 2027-01-01 (v1, EXTREME CAUTION) — a same-day AI-re-proof claim of the ALREADY-SOLVED sphere-
  packing theorems in dimensions 8 and 24 (Viazovska 2016/2017 et al., Fields Medal 2022) via "a
  theta function identity of Odlyzko and Sloane with the maximum principle" — Lark Song (contrib.),
  proof "largely due to GPT-6.3 Astra" — https://hexagonmath.org/2701.00234v1. Axis 1. Below bar
  (re-derivation of an already-resolved, already-celebrated theorem by a new method, not a new
  resolution; method's correctness not independently checked). Possible `study_shelf` candidate if
  an independent check later confirms the method is genuinely distinct from Viazovska's modular-
  form approach. Opened and read directly via `WebFetch` this session.
- 2027-01-01 (v1, EXTREME CAUTION — self-admitted unchecked AI output) — two hexagonmath
  elliptic-curve discrete-logarithm papers, both explicitly flagged by their authors/pages as
  practically irrelevant to current cryptographic curve sizes (large hidden constants; the authors'
  own estimates put the break-even point far beyond NIST P-256/secp256k1): Kaiyi Zhang (Tsinghua,
  OpenAI Codex-assisted), "Elliptic Curve Discrete Logarithms in L[1/2] Time" (claimed bound
  L_q[1/2,√12]; reported 2026-12-15/16 via secondary press, NOT independently opened this
  session — flag to locate the exact hexagon/GitHub URL next session) — and a same-week follow-up,
  Eike Kiltz (contrib., OpenAI Codex-assisted), "Elliptic Curve Discrete Logarithms in L[1/2, 2]
  Time" — https://hexagonmath.org/2612.03048v1 (2026-12-16) — improving Zhang's constant from √12
  to 2, with a deterministic and a Las Vegas variant. Axis 1/5-adjacent (computational number
  theory), cross-referenced to the already-tracked "Google Cogentic" unconditional
  factorization/finite-field-discrete-log trend (a different problem — elliptic-curve DLP, not
  finite-field DLP). Below bar: purely asymptotic, self-admittedly unchecked, and explicitly NOT a
  practical cryptographic break per the authors' own estimates. Kiltz page opened and read directly
  via `WebFetch` this session; Zhang's original page not independently opened (secondary-press only
  this session).
- 2026-12-09 through 2026-12-22 (unverified — found via Gil Kalai's 2026-12-25 roundup post,
  `gilkalai.wordpress.com`, opened directly this session; NONE of the individual primaries below
  independently opened this session — flagged for the next session to verify/drop) — four further
  specialist combinatorics/geometry items named in that roundup, none yet clearing the landmark
  bar on their face: (a) a Claude-assisted improvement to the polytope-diameter bound,
  Δ(d,n)≤n^{O(√log d)}, sharpening the Kalai–Kleitman quasi-polynomial bound (2026-12-22); (b) two
  independent Kronecker-coefficient results — Guo/Kang/Xiong's colored-tableaux interpretation and
  Pak/Slonim's #P-function matching result; (c) Ryan Alweiss's 511-page AI-generated proposed proof
  of the polynomial density Hales–Jewett conjecture (2026-12-16), explicitly "not yet verified"
  per the roundup; (d) Yu Feng's polynomial-decay result for the one-arm probability in critical
  percolation, d≥3. Axis 1. All below bar pending independent verification; intake only (never
  evidence) per the community-pulse rule.
- 2026-12-15 (v1) — LIGO-Virgo-KAGRA Collaboration, "GWTC-6.0: Observations Up to the End of the
  Fourth LIGO-Virgo-KAGRA Observing Run" — https://arxiv.org/abs/2612.23563 — the third and final
  part of the O4 catalog: 100 new compact-binary events (cumulative total ~490 since 2015).
  Highlights: GW250207 (SNR 68.9, second-loudest signal on record); GW250813/GW250818 (negative
  effective spin, possible dense-cluster formation); GW250830 (best sky localization to date, ~3
  sq. deg.); seven events with component masses ≳100 solar masses; and — the most notable single
  claim — the FIRST gravitational-wave-only Hubble-constant measurement (no electromagnetic
  counterpart) more precise than the original GW170817 standard-siren measurement. Axis 3. Below
  the landmark bar as a catalog-series UPDATE (not itself first-of-kind, same precedent as prior
  GWTC releases), but a major axis-3 catch on a day this axis was under floor — also added to
  `study_shelf`. Found via the monthly LIGO-news re-test (`ligo.org/news`, due ~2026-12-21, healed
  this session after the standing 403/stale-content pattern); arXiv id confirmed directly via the
  arXiv abstract page this session.
- 2026-12-09 (v1) — IceCube Collaboration (R. Abbasi et al.), "Search for Coincidences between
  IceCube Sub-TeV Neutrinos and Sub-Threshold Gravitational Wave Events in the LIGO-Virgo-KAGRA
  Third Observing Run" — https://arxiv.org/abs/2611.41349 — a null result: no significant
  neutrino-GW coincidence found across 103 archival sub-threshold O3 GW events (10-100 GeV
  neutrinos), reported as 90% CL flux upper limits. Axis 3, multi-messenger vetting-relevant.
  Opened directly via `WebFetch`/arXiv this session (IceCube news-feed sweep).
- 2026-12-31 (v1) — Teresa Xueshan Li, Yong Liao, Houyi Yu, "A Proof of Stanley's $P$-Partition
  Conjecture" — https://arxiv.org/abs/2612.49002 — proves Stanley's 1972 conjecture that every
  finite labeled poset with a symmetric $P$-partition generating function is isomorphic to a
  Schur-labeled skew-shape poset (i.e. symmetric $P$-partition generating functions are precisely
  skew Schur functions). Axis 1 (algebraic combinatorics). A named, 54-year-old conjecture by a
  famous combinatorialist (Richard Stanley), but specialist/subfield-specific rather than
  celebrated beyond symmetric-function theory — below the landmark bar pending any broader
  engagement. Abstract + authors verified via direct arXiv fetch this session (math.CO
  title-triage, baseline sweep).
- 2026-12-31 (v1) — Hua Li, "Counterexamples to Rouse's generalized Lehmer conjecture" —
  https://arxiv.org/abs/2612.48513 — disproves Jeremy Rouse's generalized Lehmer-type conjecture
  (nonvanishing of Hecke-operator traces $t_k(m,N)$ for weight 12 and even $k\ge16$) at weight 12,
  prime index $m=5843$, constructing a positive-density family of counterexamples. Axis 1 (modular
  forms/number theory). A modern (contemporary-author), non-long-standing generalization of the
  classical Lehmer conjecture, not itself Lehmer's original 1947 conjecture — below the landmark
  bar on age grounds. Abstract + author verified via direct arXiv fetch this session (math.NT
  title-triage).
- 2026-12-31 (v1) — Thuy Nguyen, "From degree 104 to degree 107 in the two-dimensional complex
  Jacobian conjecture" — https://arxiv.org/abs/2612.42914 — proves $JC_2(100) \Leftrightarrow
  JC_2(104) \Leftrightarrow JC_2(107)$ (degree-bound equivalences for the 2D complex Jacobian
  conjecture), extending the author's own published proof via regular-corner theory. Axis 1. A
  further increment in this ledger's standing Jacobian-conjecture/Keller-map queue cluster (see
  other entries below) — below bar, cross-referenced to that cluster. Abstract + author verified
  via direct arXiv fetch this session (math.AG title-triage).
- 2026-12-31 (v1) — "The Magic Hierarchy Collapses" — https://arxiv.org/abs/2612.47533 — proves
  that alternating Clifford/constant-depth-quantum-circuit computation ("the magic hierarchy")
  collapses to its 14th level (6th with exponentially small error); consequence: 3 rounds of
  measurement + classical parity feedback suffice to simulate any constant-depth adaptive circuit
  in $TC^0$. Axis 4-adjacent (quantum circuit complexity). Below the landmark bar (technical
  complexity-collapse result, no named long-standing conjecture). Abstract verified via direct
  arXiv fetch this session (cs.CC standing-lane title-triage, Amendment U).
- 2026-12-31 (v1) — Brandon Smith, "Refuting the Strong SetIntersection Conjecture" —
  https://arxiv.org/abs/2612.48857 — gives a deterministic word-RAM data structure beating the
  conjectured $\tilde\Omega(N^2/T)$ space bound for intersection-reporting by a polynomial factor
  across the whole range of query-time/space tradeoffs, also separating word-RAM from the pointer
  machine for this problem. Axis 1/4-adjacent (fine-grained complexity/data structures). Below the
  landmark bar (a specialist, non-long-standing conjecture in data-structure lower bounds, single
  author). Abstract + author verified via direct arXiv fetch this session (cs.DS standing-lane
  title-triage, Amendment U).
- 2026-12-31 (v1, hexagonmath) — Akram Younso (OpenAI Codex agents, wholly AI-generated, "none of
  this contribution has been checked and understood by any human"), "A Counterexample to Mather's
  Differentiability Conjecture and Irrational Corners of Stable Norms" —
  https://hexagonmath.org/2612.12956v1 — disproves Mather's time-periodic differentiability
  conjecture (as recorded by D. Massart, math/0612019) for prescribed irrationality $p\ge1$ in
  dimension $d\ge2p+4$. Axis 1 (dynamical systems/symplectic geometry). Below the landmark bar
  (specialist conjecture, wholly AI-generated with zero human verification). Opened directly via
  `WebFetch` this session (hexagonmath batch triage, BATCH PRODUCERS individual pick).
- 2026-12-31 (v1, hexagonmath) — Dakota Charles Baker (mixed human/AI-drafted, author-reviewed),
  "New methods for the Tate and Birch–Swinnerton-Dyer conjectures over function fields" —
  https://hexagonmath.org/2612.11994v1 — partial, several-conditional results: a degree-bounded
  criterion yielding strong Tate for powers of varieties over finite fields in specific families
  (Fermat varieties, Artin–Schreier curves), a full BSD formula for a trace kernel in symmetric-
  group covers, and elliptic surfaces reaching Mordell–Weil rank $13^r-1$ in characteristic 13;
  states its proofs are independent of OpenAI's later, more general work. Axis 1. Below the
  landmark bar (partial/family-specific, several results conditional on ERH for Dedekind zeta
  functions) but directly relevant to the tracked OpenAI BSD/Tate seed trend (family #386/387) —
  cross-referenced there. Opened directly via `WebFetch` this session (hexagonmath batch triage).
- 2026-12-29 (v1) — Jian Ge, Zuohai Jiang, Chao Qian, Wilderich Tuschmann, "Polytopes Whose
  Vertices Split into Three Antipodal Sets Satisfy Hadwiger's (1957) Illumination Conjecture" —
  https://hexagonmath.org/2612.12002v1 — proves Hadwiger's 69-year-old illumination conjecture
  ($2^d$ directions always suffice, necessary only for parallelotopes) for the restricted class of
  polytopes whose vertices admit a three-antipodal-set division; the general conjecture remains
  open. Axis 1 (convex geometry). PARTIAL (one polytope class, not the general conjecture) —
  below the landmark bar despite the conjecture's considerable fame. Opened directly via `curl`
  this session (hexagonmath `/rss/all` batch triage, BATCH PRODUCERS individual pick).
- 2026-12-28 (v1) — "Goss's Riemann hypothesis for the full zeta function of curves of genus at
  most two over $\mathbb F_2$" — https://hexagonmath.org/2612.11988v1 — proves that, past a
  computable threshold, zeros of Goss's zeta function (ordered by absolute value) are simple,
  have pairwise distinct absolute values, and lie on finitely many "vertical" lines, for genus-≤2
  curves over the two-element field specifically. Axis 1 (function-field arithmetic). PARTIAL
  (one field/genus range, not the general Goss RH) — below the landmark bar. Opened directly via
  `curl` this session (hexagonmath batch triage).
- 2026-12-28 (v1) — "Unlikely intersections for Drinfeld modules: André–Oort, uniform Bogomolov,
  and Zilber–Pink in special cases" — https://hexagonmath.org/2612.11983v1 — extends known
  André-Oort-type results for Drinfeld modular varieties (previously due to Hubschmid for
  separable CM fields, Breuer for the curve case) to inseparable CM fields, plus conditional
  results in generic characteristic. Axis 1. A THIRD distinct AI/human-disclosure-lane
  Zilber-Pink-adjacent claim this ledger now holds (after Tangli Ge's algebraic-tori claim and the
  strong-Zilber-Pink-for-VMHS claim) — flagged for the weekly's convergence check, not merged
  (each is a genuinely distinct special case). PARTIAL — below the landmark bar. Opened directly
  via `curl` this session.
- 2026-12-30 — hexagonmath's recurring Claude/Anthropic zeta-zeros-simplicity saga (already a
  long-standing queue item below, originally 2026-08-10): a further increment —
  https://hexagonmath.org/2612.12014v1, "More than 67.388236% of the Nontrivial Zeros of the
  Riemann Zeta Function Are Simple and Lie on the Critical Line" — raises the unconditional bound
  from the already-tracked >67.25% (Claude/Anthropic, independently re-derived by Lamzouri) via
  the same bounded-inertia spectral-inequality technique beyond the unit band, using Pratt–Robles'
  shifted twisted second moment (arXiv:1706.xxxx) for the sharper of its two internal bounds.
  Opened directly via `curl` this session; not merged into the main queue entry below (which is
  already extensively annotated) to avoid disrupting its history — cross-referenced here instead.
- 2026-12-28 (v1) — Iván Sadofschi Costa, "Counterexamples to the relative Andrews-Curtis
  conjecture" — https://arxiv.org/abs/2612.45227 — constructs finite contractible 2-complexes
  $X_1,X_2$ sharing a subcomplex $L$ with no 3-deformation between them relative to $L$ (though a
  4-deformation exists), disproving the RELATIVE generalized Andrews-Curtis conjecture — a variant
  distinct from both the original (still-open) 1965 Andrews-Curtis conjecture and the Borovik–
  Lubotzky–Myasnikov "generalized" AC conjecture disproved by Sayed Barez (hexagonmath, already
  queued 2026-12-29). Same author as this ledger's Whitehead-asphericity/Casacuberta-Dicks seed
  trend — a per-submitter note, not evidence for that unrelated trend. Axis 1. Age/fame of this
  specific relative variant not established this session — below the landmark bar. Abstract +
  author verified via direct arXiv page fetch this session (math.AT/GT category-rotation
  title-triage).
- 2026-12-29 (v1) — Uri Bader, Alon Dogon, Michael Glasner, Yuval Gorfine, "On the strong spectral
  gap conjecture" — https://arxiv.org/abs/2612.46985 — proves a corrected version of Bader and
  Sauer's own strong spectral gap conjecture for irreducible lattices in higher-rank semisimple
  groups, with consequences for character rigidity and Stuck–Zimmer rigidity. Axis 1. The
  conjecture is recent-vintage (posed by two of this paper's own co-authors), not long-standing —
  below the landmark bar. Abstract + authors verified via direct arXiv page fetch this session
  (math.AT/DS/OA/RT category-rotation title-triage).
- 2026-12-28 (v1) — Daniel Ruberman, Nikolai Saveliev, "Monopole Lefschetz numbers and the
  Triangulation Conjecture" — https://arxiv.org/abs/2612.44232 — gives a second, independent proof
  (via monopole Floer homology) of Manolescu's already-settled 2013 disproof of the (manifold)
  triangulation conjecture, specifically re-deriving vanishing of the Rohlin invariant on
  order-two elements of the integral homology cobordism group. A new PROOF TECHNIQUE for an
  already-resolved result, not a fresh resolution. Axis 1. Below the landmark bar. Abstract +
  authors verified via direct arXiv page fetch this session.
- 2026-12-29 (v1) — "Counterexamples to the Massey Vanishing Conjecture for odd primes" —
  https://arxiv.org/abs/2612.45703 — for every odd prime $p$, constructs a field extension and
  independent characters disproving the Massey Vanishing Conjecture of Mináč and Tân, and
  separately answering a question of Merkurjev and Scavia on formal Hilbert 90. Axis 1 (Galois
  cohomology). The conjecture dates to the 2010s — not long-standing (<15y) — below the landmark
  bar. Abstract verified via direct arXiv page fetch this session (math.NT category-rotation
  title-triage).
- 2026-12-29 (v1) — "A proof of the Lewis-Reiner-Stanton conjectures" —
  https://arxiv.org/abs/2612.45713 — proves a closed Hilbert-series formula, conjectured by Lewis,
  Reiner and Stanton, for invariant spaces of truncated polynomial rings under parabolic subgroups
  of $\mathrm{GL}_n(\mathbb F_q)$, extending the authors' own prior proof of the Borel-subgroup
  case. Axis 1. Specialist representation-theory conjecture, age/fame beyond its subfield not
  established — below the landmark bar. Abstract verified via direct arXiv page fetch this session
  (math.RT category-rotation title-triage).
- 2026-12-29 (v1) — "Integral Schur-finiteness and the Nerves-of-Steel Conjecture" —
  https://arxiv.org/abs/2612.47015 — proves the Nerves-of-Steel Conjecture for rigid
  tensor-triangulated categories whose objects are integrally Schur-finite. Axis 1. Age/fame not
  established this session — below the landmark bar. Abstract verified via direct arXiv page fetch
  this session (math.RT category-rotation title-triage).
- 2026-12-29 (v1) — "Lebesgue Measure Version of Martin Conjecture" —
  https://arxiv.org/abs/2612.38576 — proves a measure-theoretic analogue of (Donald) Martin's
  conjecture on Turing-degree-invariant functions, CONDITIONAL on the hypothesis of Martin's
  conjecture itself (building on work of Tomasz Steifer and Bjørn Kjos-Hanssen) — not an
  unconditional resolution. Axis 1 (computability theory/set theory). Below the landmark bar
  (conditional, partial). Abstract verified via direct arXiv page fetch this session (math.LO
  category-rotation title-triage).
- 2026-12-30 — "Settling the Complexity of Computing Approximate Nash Equilibria in Anonymous
  Games" — https://arxiv.org/abs/2612.41106 — pins down the exact approximation-ratio threshold
  at which computing an $\epsilon$-Nash equilibrium in anonymous games transitions from
  polynomial-time to PPAD-complete. Axis 4-adjacent (algorithmic game theory/complexity). Caught
  via the Amendment-U cs.CC standing lane; below the landmark bar (a complexity-class threshold
  result, not a named long-standing conjecture). Abstract verified via direct arXiv page fetch
  this session.
- 2026-12-30 — "DSSYK at infinite Temperature is Dual to the 't Hooft Model: A Proof" —
  https://arxiv.org/abs/2612.45765 — proves a 2026-proposed duality (double-scaled SYK at
  $\lambda=0$ and the 't Hooft model at the Fateev–Lukyanov–Zamolodchikov point) by matching the
  two models' bound-state/Bethe–Salpeter equations term for term. Axis 2 (theoretical physics).
  Below the landmark bar: proves a very recent (same-year) proposed duality, not a long-standing
  named conjecture. Abstract verified via direct arXiv page fetch this session (hep-th
  category-rotation title-triage).
- 2026-12-30 (unverified, EXTREME caution — a self-published, 5-year-long revision series by an
  author outside the relevant field) — Weicun Zhang, "A Proof of the Riemann Hypothesis via the
  Divisibility of Entire Functions" and its companion "On the Extended, Generalized, and Grand
  Riemann Hypotheses: A Unified Approach via the Divisibility Property of Entire Functions" —
  discussed on two same-day MathHelm threads, https://mathhelm.org/t/421/ and
  https://mathhelm.org/t/422/ (both opened directly via `curl` this session) — claims a full,
  independent, HUMAN (non-AI) proof of RH itself via pairing conjugate zeros in the Hadamard
  product of $\xi(s)$. Categorically DISTINCT from, and does not interact with, the already-
  tracked Alpöge/Claude RH–GRH trend. The underlying manuscript is hosted at
  `doi.org/10.20944/preprints202108.0146.v62` — first posted August 2021, now on its 62nd+
  revision over 5+ years, by an author (Weicun Zhang, USTB) whose other work is in control theory,
  not number theory (confirmed via `WebSearch` this session) — a classic crank-pattern profile;
  the DOI page itself was not independently opened this session (bot-blocked). FLAG "unrefereed
  preprint — claim," EXTREME caution; not seeded. Axis 1. Watch for: any number-theorist response
  on the MathHelm thread (none found this session).
- 2026-11-17 (found 2026-W52 via this session's anthropic.com/research coverage-gap heal — a
  5-week-old miss, the whole week's dailies having logged this DAILY-tier source as "not
  independently re-swept") — Anthropic, "Claude solves two open problems in black-hole physics" —
  https://anthropic.com/research/claude-black-hole-physics — (1) completes a 2003-era calculation
  showing the Hawking-Page transition stays abrupt (first-order) at weak coupling in N=4 super
  Yang-Mills; (2) finds an exact modular-bootstrap bound on the lightest black-hole mass for
  spinless 3D gravity, M₁≤c/Λ with Λ≈9.1266, improving the prior proven Hartman–Mazáč–Rastelli
  bound of c/8.5. Lean-verified (September 2026) and physicist-checked per Anthropic's own post;
  Anthropic itself caveats neither result describes our universe or settles quantum gravity. Axis
  2 (theoretical physics/quantum gravity) + axis-5 AI-WATCH. Below the landmark bar: technical
  completions of specific calculations, not resolutions of a named, long-standing conjecture.
  Opened directly via `WebFetch` this session.
- 2026-03-23 (CAPTURE-LEAK, found 2026-W52 mechanical sweep — named "already-tracked" on the
  lattice-Standard-Model trend's own notes since the 2026-10-17 W42 weekly, but never given a
  discrete queue/evidence line of its own) — Agrawal, Craig, Madden, Valenzuela Lombera, "The
  FERMIACC: Agents for Particle Theory" — https://arxiv.org/abs/2603.22538 — an agentic
  OpenAI-agents-based system that autonomously generates and quantitatively checks theory
  hypotheses against HEP data. Axis-5 AI-WATCH LANE ONLY (the tool, not a tracked math/physics
  result) — same author (Craig) as the lattice Standard Model trend. Abstract + authors verified
  via `export.arxiv.org` API this session.
- 2026-09-17 (CAPTURE-LEAK, found 2026-W52 mechanical sweep — named "correctly queued below-bar"
  on the Marton's-conjecture/PFR trend's own W38 note, but never given a discrete line) —
  Arunachalam, Dutt, Grewal, Gupte, "Marton's conjecture in polynomial time" —
  https://arxiv.org/abs/2609.20771 — an algorithmic (polynomial-time) version of the
  Gowers–Green–Manners–Tao proof of Marton's conjecture, enabling learning applications; an
  algorithmic contribution, not a tighter exponent constant, so does not count as a new group on
  that trend's own tracked sub-theme. Axis 1/4 (algorithmic additive combinatorics). Abstract +
  authors verified via `export.arxiv.org` API this session.
- 2026-05-04 (CAPTURE-LEAK, found 2026-W52 mechanical sweep — named "queued in its own right" on
  the Ramsey-number lower-bound trend's own W39 note, but never given a discrete line) — Fan, Li,
  Lin, Ning, "An improved double-exponential lower bound for $r_4(5,n)$" —
  https://arxiv.org/abs/2605.04105 — moves the hypergraph Ramsey number $r_4(5,n)$ closer to the
  Erdős–Hajnal conjecture; co-authored by Lin Qizhong, already one of the Ramsey trend's tracked
  authors (off-diagonal Lin–Niu evidence line) — an extension of an already-counted author's
  portfolio, not a clean independent group. Axis 1. Abstract + authors verified via
  `export.arxiv.org` API this session.
- 2026-07-01/07-02 (CAPTURE-LEAK PAIR, found 2026-W52 mechanical sweep — named "the
  deconfined-criticality queue thread" on the non-invertible-symmetries trend's own 2026-07-27
  creation note, but never given discrete lines) — (a) Chen, Sachdev, Zi Yang Meng, "Deconfined
  criticality between an antiferromagnetic insulator and a nodal d-wave superconductor: a quantum
  Monte Carlo study" — https://arxiv.org/abs/2607.00762 — quantum Monte Carlo evidence for a
  continuous deconfined transition between a Néel insulator and a d-wave superconductor; (b) Wang,
  Chen, "Evidence for Deconfined Magnetic Order in the Kitaev-$J_3$ Model" —
  https://arxiv.org/abs/2607.01815 — variational Monte Carlo evidence that ordered phases of the
  Kitaev-$J_3$ model retain remnant $\mathbb Z_2$ topological structure. Axis 3 (condensed matter);
  below bar (two single-system deconfined-criticality studies, not yet a multi-group DIRECTION
  convergence). Abstracts + authors verified via `export.arxiv.org` API this session.
- 2026-12-25 — Gabriel Fernandes, Renan Maneli Mezabarba, "The existence of Michael spaces is
  independent of ZFC" — https://arxiv.org/abs/2612.35402 — settles Michael's 1963 problem (whether
  a Michael space — a Lindelöf space whose product with the irrationals is not Lindelöf — can fail
  to exist in ZFC) by a countable-support iteration of proper forcings with the Laver property;
  shows the irrationals are consistently productively Lindelöf-but-not-Menger. Axis 1 (set
  theory/general topology). A genuinely 63-year-old named problem with decades of independent
  engagement (Alster 1983, Moore 1999, Tall–Tsaban, Duanmu–Tall–Zdomskyy, Aurichi–Zdomskyy) —
  flagged prominently for next session, but below the landmark bar for NOW: this specific
  resolution is a 4-day-old unrefereed 2-author preprint with zero outside commentary yet. Watch
  for a set-theoretic-topology expert's reaction (the field is small but active).
- 2026-12-25 — Niels Martin Møller, "Calabi's Conjectures for Hypersurfaces" —
  https://arxiv.org/abs/2612.41446 — constructs complete smooth minimal hypersurface immersions
  in $\mathbb{R}^{n+1}$ ($n\ge3$) that are bounded (and have bounded projections), disproving
  Calabi's 1965 conjecture (the "Calabi–Yau problem for hypersurfaces") in all higher dimensions,
  extending the Jorge–Xavier (1980)/Nadirashvili (1996) surface ($n=2$) counterexamples. Axis 1
  (differential geometry/minimal surfaces). Solo-author, unrefereed, zero independent engagement
  yet (paper is same-day) — below the landmark bar; the underlying conjecture is 61 years old but
  specific to minimal-surface theory, not broadly celebrated outside it. Track the vetting outcome.
- 2026-12-25 — Semeon Arthamonov, Daniil Sarafannikov, Dmitry Solovyev, "Proof of Thurston's
  positivity conjecture" — https://arxiv.org/abs/2612.36669 — proves D. Thurston's positive-basis
  conjecture for Kauffman bracket skein algebras of general (closed, genus≥2, and bounded)
  oriented surfaces, extending previously known torus/bounded cases, via induction on geometric
  intersection number combined with Queffelec's band positivity theorem. Axis 1 (topology/quantum
  algebra). Below the landmark bar: extends known partial cases rather than a first resolution,
  and the conjecture's age/fame is unclear (post-2010s skein-algebra positivity program, likely
  under the 15-year threshold) — queued for age/fame confirmation next session, not seeded.
- 2026-12-25 — Xiao-Lan Zong, Wei Song, "No Liouvillian Formula for the Relative Entropy of
  Entanglement of Two Qubits" — https://arxiv.org/abs/2612.41314 — shows that for almost all
  full-rank two-qubit entangled states, the relative entropy of entanglement (as a function of
  white-noise fraction on a fixed entangled interval) admits no closed Liouvillian expression —
  a negative/no-go result in entanglement theory. Axis 4 (entanglement theory). Below the landmark
  bar (a technical no-go result, not a first-of-kind or resolved named conjecture); routed to meet
  today's axis-4 floor (quant-ph Amendment-J-adjacent title-triage; no dedicated full-abstract
  pick found a landmark this session).
- 2026-12-25 — "A Counterexample to a Strong Form of the KRW Conjecture" —
  https://arxiv.org/abs/2612.41222 — refutes a strengthening of the 1991 Karchmer–Raz–Wigderson
  conjecture on formula complexity, leaving the original KRW conjecture itself open. Axis 4-adjacent
  (complexity), caught via the Amendment-U cs.CC standing lane. Below bar (refutes a strong form,
  does not resolve the named conjecture itself) — title-triage only this session, full abstract not
  read.
- 2026-12-25 — Lucas Alves de Almeida (hexagonmath), "Isotopically homogeneous knots are tame: a
  solution of Bing's problem" — https://hexagonmath.org/2612.07572v1 — per the abstract (opened
  this session): Bing asked whether a simple closed curve $K$ in 3-space must be tame if every
  point of $K$ can be carried to every other point by a $K$-preserving ambient isotopy; Shilepsky
  conjectured yes; this paper claims to prove it. Axis 1-adjacent (geometric topology). EXTREME
  caution: hexagonmath-sourced (recurring "none of this contribution has been checked and
  understood by any human" pattern per prior sessions' notes), and R.H. Bing's and Shilepsky's
  original dates not independently pinned this session (Bing died 1986; likely a 1960s-70s
  problem, which would clear the age bar, but age alone is not enough and zero expert engagement
  on this specific proof exists yet). Queued, not seeded — watch for geometric-topology community
  reaction.
- 2026-12-24 — Alejandro Poveda, "The failure of the Ultimate-L conjecture" —
  https://arxiv.org/abs/2612.36019 — proves Tower Sealing from a supercompact cardinal and a
  proper class of Woodin cardinals, implying no supercompact cardinals exist under Woodin's
  V=Ultimate-L; in particular, Woodin's Ultimate-L conjecture fails. Axis 1 (set theory/logic).
  EXTREME-significance claim by the author's own framing ("a major shift in paradigm in the
  foundations of mathematics") but below the landmark bar for now: solo author, unrefereed, zero
  independent engagement, and the conjecture's own age is ambiguous (Woodin's Ultimate-L program
  dates to ~2010-2011 talks, with the main published treatment only 2017 — under or barely at the
  15-year threshold per `WebSearch` this session). Flag prominently for next session: watch for
  any set-theorist's reaction (Woodin himself, or the inner-model-theory community). Abstract
  verified via direct arXiv page fetch this session (math.LO category-rotation title-triage).
- 2026-12-24 — Yifan Hu, Guokuan Shao, Guozhen Shen, "The Erdős–Szekeres conjecture up to a
  polynomial factor" — https://arxiv.org/abs/2612.37321 — proves ES(n) ≤ 2^{n+O(log n)} for the
  classical 1935 Erdős–Szekeres "happy ending" convex-position problem, tightening the error term
  on Suk's already-celebrated 2016 near-resolution (2^{n+O(√(n log n))}) by a further
  near-exponential factor. Axis 1 (combinatorial geometry). Below the landmark bar: NOT a
  resolution of the exact conjecture (ES(n)=2^{n-2}+1 itself remains open), an incremental
  tightening of a known near-resolution rather than itself the landmark. Flagged prominently given
  the conjecture's extreme fame. Abstract + authors verified via direct arXiv page fetch this
  session (math.CO category-rotation title-triage).
- 2026-12-24 — Mu Gao, Yu Lu, Fei Tao, Huicheng Yin, "A counterexample to 3D Majda conjecture" —
  https://arxiv.org/abs/2612.36492 — constructs a totally-linearly-degenerate 3D compressible
  Euler system (Chaplygin gases) where velocity stays bounded but vorticity blows up in finite
  time, disproving Andrew Majda's 1984 conjecture that such systems have global smooth solutions
  unless the solution itself blows up outright (no intermediate "bounded velocity, unbounded
  derivative" case). Axis 1/2 (PDE/mathematical fluid dynamics). 42 years old but a specialist
  hyperbolic-conservation-laws conjecture, not shown celebrated beyond its subfield this session —
  below the landmark bar. Abstract + authors verified via direct arXiv page fetch this session
  (math.AP category-rotation title-triage).
- 2026-12-24 — Serge Gaspers, "A Refutation of #ETH via Ring CSPs, and Its Algorithmic
  Consequences" — https://arxiv.org/abs/2612.34699 — refutes the Counting Exponential Time
  Hypothesis (#ETH) via a subexponential-time algorithm for counting Ring-CSP partition functions,
  recovering and generalizing prior #k-SAT counting algorithms. Axis 4-adjacent (complexity
  theory, general not quantum). Caught via the Amendment-U standing cs.CC title-triage lane. Below
  the landmark bar (a specialist complexity-theory hypothesis, distinct from the already-tracked
  plain-ETH refutation trend; no independent engagement found this session). Abstract + author
  verified via direct arXiv page fetch this session.
- 2026-12-24 (hexagonmath) — "Integer Factorization Reduces to Finding Nash Equilibrium" —
  https://hexagonmath.org/2612.06298v1 — gives a polynomial-time reduction placing integer
  factorization in PPAD, via a construction the authors state can be derandomized using "recent
  AI-led developments in analytic number theory"; explicitly does NOT imply CLS-hardness. Axis
  1/4-adjacent (complexity theory). Discovered via today's Hacker News front-page check (91
  points, 15 comments) — relates to, but is distinct from, this ledger's already-tracked Google
  Cogentic unconditional-factoring seed trend (same underlying problem, different question:
  structural complexity-class placement rather than an algorithm). Below the landmark bar (not
  itself a resolved conjecture; unrefereed, no independent engagement). Page opened directly via
  `curl` this session.
- 2026-12-24 — same-day high-pressure/high-Tc superconductivity claim cluster (NOT individually
  queued, bundled): "Superconductivity above 90 K in pressurized infinite-layer LaNiO2 single
  crystals" (arXiv:2612.33721), "Distinct Superconducting Transitions up to 272 K in Coexisting
  La-Sc-H Phases" (arXiv:2612.33320), "Signatures of superconductivity above 116 K in a pyramid
  nickelate under high pressure" (arXiv:2612.33008) — three independent same-day claims from
  today's cond-mat.supr-con sweep, all in the recurring high-Tc/hydride/nickelate hype-prone
  subfield. Axis 3. Below the landmark bar individually (none first-of-kind; this subfield has a
  history of claims later contested/retracted) and not a ≥3-group DIRECTION trend (three distinct
  materials/claims, not convergent confirmation of one result) — logged for visibility given the
  same-day clustering, per hype-skepticism caution. Titles + arXiv ids verified via direct
  listing-page fetch this session (cond-mat.supr-con physics-priority standing sweep).
- 2026-12-21 — Piotr Pstrągowski, "The Elementary Type Conjecture is True" —
  https://arxiv.org/abs/2612.34634 — proves Efrat's 1995 Elementary Type Conjecture (roots in
  Marshall's 1980 quadratic-forms conjecture, ~30-46 years old) for finitely generated maximal
  pro-$l$ quotients of absolute Galois groups of fields containing a primitive $l$-th root of
  unity. Long-standing by age (confirmed via `WebSearch` this session: credited to Ido Efrat,
  1995 pro-$p$ Galois statement, building on Marshall 1980) but a specialist Galois-
  cohomology/pro-$p$-group-theory conjecture; solo author (also the paper's only author, not an
  independent engager), zero outside engagement found this session — below the landmark bar for
  now per AGENTS.md's "being named is not enough, neither is age alone." Flag for promotion if
  independent commentary from the Mináč–Palaisti–Pasini–Tân–Quadrelli circle (cited in the
  abstract as the ones who would draw out the consequences) appears. Axis 1. Abstract + author
  verified via direct arXiv API fetch this session (math.KT category-rotation title-triage).
- 2026-12-23 (hexagonmath, Dave Goel, AI-generated, EXTREME caution — "None of this contribution
  has been checked and understood by any human" — same submitter already tracked via the Smale's-
  mean-value-conjecture seed trend; PER-SUBMITTER CONCENTRATION: 4 same-day items from this
  submitter today, see also the next 2 entries plus a turbulence paper not individually queued) —
  "3D Crystallization Proved for Steep Lennard-Jones Potentials; Pressure Flips Hexagonal Crystals
  to Cubic" — https://hexagonmath.org/2612.06405v1 — claims to determine the zero-temperature
  phase diagram (hcp→fcc transition) for 3D particle systems under the untruncated
  Lennard-Jones-type potential family $r^{-bs}-br^{-s}$, proving face-centered-cubic optimality
  for the Gaussian core model and large-exponent inverse powers. The 3D crystallization problem
  (rigorously proving realistic pair potentials force periodic order) is a famous, long-standing
  open problem in mathematical physics/discrete geometry — if genuine, landmark-tier — but zero
  human checking disclosed and this submitter's recurring unverified-claim track record on this
  ledger hold it below the bar pending independent engagement. Axis 1/2 (math-ph/math.MG). Page
  opened directly via `curl` this session (hexagonmath `/rss/all` daily batch sweep).
- 2026-12-23 (hexagonmath, Dave Goel, AI-generated, EXTREME caution, same submitter/concentration
  as above) — "Nash's Minimum Dimension to Embed Every Smooth Surface Without Stretching Equals 5"
  — https://hexagonmath.org/2612.06404v1 — claims five is the sharp minimal Euclidean dimension
  for smooth isometric embeddings of every closed smooth Riemannian surface, with partial results
  in dimension four. Touches the famous Nash-embedding-theorem program but the exact sharp-
  dimension framing's fame/age was not independently established this session; zero human
  checking disclosed — below the landmark bar pending independent engagement. Axis 1
  (math.DG/math.GT). Page opened directly via `curl` this session.
- 2026-12-23 (hexagonmath, Dave Goel, AI-generated, EXTREME caution, same submitter/concentration
  as above) — "Blackadar's (1985) Semiprojective Limit Question Solved for the Two-Sphere" —
  https://hexagonmath.org/2612.06406v1 — answers Blackadar's 1985 question (41 years old,
  singled out for the $C(S^2)$ case by Thiel 2019) for $C(S^2)$ specifically, not the general
  question. PARTIAL (one case) plus zero human checking disclosed — below the landmark bar.
  Axis 1 (math.OA/math.AT/math.FA). Page opened directly via `curl` this session.
- 2026-12-23 (hexagonmath, Junhui Choi, AI-generated ["Claude Opus 5.6"], "has not checked the
  mathematical argument" — contributor discloses no mathematical training beyond school level) —
  "A computer-assisted proof that Bloch's constant is at least 0.471" —
  https://hexagonmath.org/2612.06418v1 — improves the best known lower bound on Bloch's constant
  (open since Bloch 1925, ~100 years, a celebrated complex-analysis constant whose EXACT value
  remains unknown) from 0.458 (Zeng, Dec 2026, Lean-verified) to 0.471 via a computer-assisted
  box-certificate argument; upper bounds sit just below 0.47186. A PARTIAL numeric improvement,
  not a resolution of the constant's exact value — below the landmark bar on that count alone,
  compounded by zero human mathematical review. Axis 1 (math.CV). Page opened directly via `curl`
  this session.
- 2026-12-23 (hexagonmath, Matthew Kennedy, no AI-disclosure shown) — "The Stone-Weierstrass
  problem for non-separable C*-algebras" — https://hexagonmath.org/2612.06411v1 — constructs a
  proper unital inclusion of non-separable simple nuclear C*-algebras with identical pure-state/
  irreducible-representation restriction, giving a NEGATIVE resolution of the Stone-Weierstrass
  problem for non-separable C*-algebras. Named, apparently human author (an established operator
  algebraist); age/fame of this specific problem beyond operator-algebra specialists not
  established this session — below the landmark bar pending wider engagement. Axis 1 (math.OA/
  math.FA). Page opened directly via `curl` this session.
- 2026-12-21 — "Discovery of a compact 12,000 solar mass perturber in a quasar lens" —
  https://arxiv.org/abs/2612.31505 — reports an intermediate-mass-black-hole-scale perturber
  detected via quasar gravitational-lensing anomalies. Notable detection-technique result but
  first-of-kind status and independent engagement not established this session (title/author
  level only — full abstract not independently rendered this session, time-budget). Axis 3.
  Flag for a closer read next session. Title + arXiv id verified via direct listing-page fetch
  this session (astro-ph.CO physics-priority standing sweep).
- 2026-12-22 — Spencer Unger / unknown, "A proof of Miller's conjecture" — https://arxiv.org/abs/2612.28259
  — proves Chris Miller's conjecture on first-order expansions of the real field: if an expansion
  does not define ℤ, its open core satisfies the maximal generalization of o-minimality. Axis 1
  (model theory). Named, specific conjecture in a recognized subfield, but fame/age beyond
  o-minimality specialists not established this session — below the landmark bar for now. Abstract
  + title verified via direct arXiv fetch this session (math.LO title-triage).
- 2026-12-22 — "A counterexample to the Ramsey expansion conjecture" — https://arxiv.org/abs/2612.28215
  — constructs a relational finitely bounded strong amalgamation class with no precompact Ramsey
  expansion. Axis 1 (structural Ramsey theory). Terse abstract, no context found this session on the
  conjecture's age/originator — below bar, flagged for a closer look if named commentary surfaces.
  Abstract verified via direct arXiv fetch this session (math.LO title-triage).
- 2026-12-22 — "A Proof of the Flexible Atom Conjecture" — https://arxiv.org/abs/2612.27020 — proves
  Maddux's 1994 conjecture (32 years old) that every finite integral relation algebra with a flexible
  atom has a finite representation; explicitly AI-assisted (adapts a GPT-6.2-Sol-found, Carter-
  simplified construction; ChatGPT 6.3 Astra found an initial proof). Axis 1 (relation algebra/
  algebraic logic). Long-standing by age but not established as celebrated beyond its own subfield —
  below the landmark bar; flag given the explicit multi-model AI-assistance chain. Abstract verified
  via direct arXiv fetch this session (math.LO title-triage).
- 2026-12-22 — Ge, Jiang, Qian, Tuschmann-adjacent subfield note: hexagonmath.org, "Counterexamples to
  Lück's Torsion Approximation Conjectures on Closed Seven-Manifolds and Equivalence with Determinant
  Approximation" — https://hexagonmath.org/2612.05841v1 — unconditionally refutes three of Lück's
  2016 torsion-approximation conjectures (normalized analytic/topological/integral-homology torsion
  convergence) on an explicit family of closed 7-manifolds via parity-oscillating dyadic congruence
  covers; Lück's conjecture for closed ASPHERICAL manifolds remains explicitly open. Axis 1
  (geometric topology/L²-invariants). Only 10 years old and the aspherical case (the more famous
  one) is untouched — below the landmark bar. Abstract verified via direct fetch this session
  (hexagonmath batch triage).
- 2026-12-22 — hexagonmath.org, "First Failures of the Integral Hodge Conjecture on Products of
  Simple Abelian Varieties" — https://hexagonmath.org/2612.05852v1 — sharpens the known failure
  locus of the INTEGRAL Hodge conjecture (known to fail since Atiyah–Hirzebruch 1962) via explicit
  constructions on products of simple abelian varieties, attaining the elementary $2d$-factor upper
  bound. Axis 1 (algebraic geometry/Hodge theory). A technical refinement of long-known counter-
  example phenomena, not a first resolution — below the landmark bar. Abstract verified via direct
  fetch this session (hexagonmath batch triage).
- 2026-12-22 — hexagonmath.org, "The Strong Zilber–Pink Conjecture for Geometric Variations of Mixed
  Hodge Structure" — https://hexagonmath.org/2612.05830v1 — claims the full strong Zilber–Pink
  conjecture for admissible graded-polarizable integral VMHS of geometric origin on smooth
  quasi-projective complex varieties, distinct in scope from this ledger's already-tracked
  Zilber–Pink-for-algebraic-tori claim (Tangli Ge, hexagonmath, below bar). Axis 1 (arithmetic/
  Hodge-theoretic unlikely intersections). Unrefereed, no independent engagement found this
  session — below the landmark bar pending corroboration; flagged for the capture-leak/convergence
  check since this ledger now holds two distinct AI-disclosure-lane Zilber–Pink claims. Abstract
  verified via direct fetch this session (hexagonmath batch triage).
- 2026-12-22 — mathhelm.org thread, "OHSS-17: A Lean-Verified Framework for Structural Obstructions
  in Collatz Dynamics, Millennium Problem Models, and Relativistic–Quantum Relations" —
  https://mathhelm.org/t/420/ohss-17-a-lean-verified-framework-for-structural-obstructions-in-collat
  — explicitly NOT a resolution claim: a Lean-formalized (496 modules, 2,563 theorems/lemmas,
  standard axioms) map of what is provable vs. conditional vs. unprovable-by-this-method across
  Collatz dynamics and Millennium-Problem-adjacent models, by a recurring submitter ("OHSS-17," also
  posted 2026-12-13 — per-submitter concentration note). Axis 1/5 (formalized mathematics, WATCH).
  Exploratory/negative-result framing, not landmark-tier — below bar. Thread summary opened via
  direct fetch this session (AI-watch-lane sweep, mathhelm.org is a primary source per SOURCES.md).
- 2026-12-22 — math.GT title-triage, below-bar notes (not individually queued as separate lines,
  bundled here): "A Counterexample to the Double Soul Conjecture" (K. Grove's conjecture,
  arXiv:2612.31737 — Hermitian symmetric space $E_7/(E_6\cdot S^1)$ fails the double-disk-bundle
  decomposition; age/fame beyond the Cheeger–Gromoll soul-theorem circle not established this
  session) and "Homology cobordism and the triangulation problem" (arXiv:2612.31975, not opened in
  full this session, title-level flag only).
- 2026-12-22 — hexagonmath.org batch bundle: ~44 further fresh items from today's `/rss/all` batch
  (50 total, the 6 above individually triaged) — routine technical results across number theory,
  operator algebras, combinatorics, logic, and quantum information; none individually cleared the
  landmark bar on title/abstract triage. Full list in today's `logs/source_rotation.md` line; see
  `logs/results_catalog.md` for the bundled catalog entry under the hexagonmath collection trend.
- 2026-12-18 — Sanghoon Baek, Alexander Merkurjev, "Suslin's Conjecture on the group $\mathrm{SK}_1$
  of a central simple algebra" — https://arxiv.org/abs/2612.28954 — proves Suslin's 1991 conjecture
  (35 years old): if the index of a central simple algebra $A$ is not square-free, the reduced
  Whitehead group of $A$ is nontrivial generically; deduces that $\mathrm{SL}_1(A)$ is not a
  retract rational variety for such $A$. Axis 1. Long-standing (35y) but a technical algebra
  conjecture, not yet shown celebrated beyond its own subfield, and Merkurjev (a leading expert)
  is a co-author/discoverer here, not an independent engager — below the landmark bar for now per
  AGENTS.md's "being named is not enough, neither is age alone." Flag prominently given
  Merkurjev's stature (Merkurjev–Suslin theorem) — watch for any outside algebraist's commentary,
  which would likely promote this quickly. Abstract + authors verified via direct arXiv API fetch
  this session (math.KT category-rotation title-triage).
- 2026-12-18 — Alexander Kupers, Ismael Sierra, "The stable rank conjecture of Rognes is false" —
  https://arxiv.org/abs/2612.31285 — a counterexample to a SECOND John Rognes algebraic-K-theory
  conjecture (the stable-rank spectral sequence vs. the motivic spectral sequence, rationally,
  isomorphic from $E^2$ onward) — distinct from the already-queued 2026-12-10 disproof of Rognes'
  connectivity conjecture (arXiv:2612.16744) by a different author group, though Kupers
  co-authors both this and the Monod-conjecture item below. PER-SUBMITTER CONCENTRATION NOTE: 2nd
  Rognes-conjecture disproof this ledger has queued, and Kupers's 2nd item this week (after
  Monod's below) — not a bar change, a visible flag for a future retrospective. Below the landmark
  bar (technical K-theory result, discoverers not independent engagers). Axis 1. Abstract +
  authors verified via direct arXiv API fetch this session (math.KT/math.AT category-rotation
  title-triage).
- 2026-12-14 — Alexander Kupers, Daniil Rudenko, Ismael Sierra, "On the injectivity conjecture of
  Monod" — https://arxiv.org/abs/2612.22720 — uses polylogarithmic cocycles to give a
  counterexample to Monod's conjecture that the comparison map from bounded continuous cohomology
  to continuous cohomology is injective. Axis 1. Age/fame not established this session (Monod's
  conjecture dates to the 2000s bounded-cohomology literature); no independent engagement found.
  Kupers's 1st item this week (see the Rognes stable-rank-conjecture entry above for the
  per-submitter note). Abstract + authors verified via direct arXiv API fetch this session
  (math.KT category-rotation title-triage).
- 2026-12-18 — Huajun Huang, "The Marcus–de Oliveira conjecture for one spectrum on a circle or a
  line" — https://arxiv.org/abs/2612.30246 — proves the 1980s Marcus–de Oliveira conjecture
  (matrix theory: location of $\det(A+B)$ for normal $A,B$ with prescribed spectra) for normal
  matrices of arbitrary order WHEN the spectrum of either summand lies on a circle or a line, with
  no restriction on the other spectrum — a genuine partial advance on a ~40-year-old conjecture,
  not a full resolution. Below the landmark bar (partial case); watch for a full resolution or a
  third independent partial-case paper (convergence check). Axis 1. Abstract + author verified via
  direct arXiv API fetch this session (math.RA/math.FA category-rotation title-triage).
- 2026-12-18 — Yaojun Chen, Yanbo Zhang, Yunqing Zhang, "A short proof of the cycle–clique Ramsey
  conjecture" — https://arxiv.org/abs/2612.30807 — gives a shorter, human proof of the
  Erdős–Faudree–Rousseau–Schelp (1978) conjecture that $R(C_m,K_n)=(m-1)(n-1)+1$ for $m\ge n\ge3$
  (except $m=n=3$), explicitly stated as avoiding "OpenAI's computer check of 3,099 cases" from
  OpenAI's own prior 41-page proof. CAPTURE-LEAK CLOSURE: OpenAI's original manuscript (part of
  its already-tracked Oct-6 722-manuscript disclosure, per the paper's own framing) was never
  given its own evidence/queue line on this ledger — not located/opened this session (the
  `github.com/openai/math` `history.md` excerpt fetched today does not reach back to the original
  Oct-6 family listing); chase next session to pin the exact family number via `CONTENTS.md`. This
  independent, cleaner human reproof IS a genuine vetting-status/independent-engagement signal for
  that specific Oct-6 sub-result — below this ledger's own landmark bar on its own (a 48-year-old
  conjecture, independently reproved, but not yet shown celebrated beyond Ramsey theory), queued
  rather than promoted; a useful data point for the parent OpenAI mass-disclosure trend's
  per-result vetting tracking. Axis 1. Abstract + authors verified via direct arXiv API fetch this
  session (math.CO category-rotation title-triage).
- 2026-12-16 — Jialiang Tang, Xiaoming Sun, "Saving Comparisons with Extra Keys: Refuting Frances
  Yao's Selection Conjecture" — https://arxiv.org/abs/2612.27009 — disproves Frances Yao's 1974
  conjecture (adding extra input keys cannot reduce the optimal worst-case comparison complexity of
  selection) in the deterministic comparison model, for infinitely many ranks. 52 years old but a
  specialist algorithms-theory conjecture, not shown celebrated beyond TCS; no independent
  engagement found. Caught via the Amendment-U standing cs.CC/cs.DS title-triage (the lane added
  specifically to catch landmark TCS results this ledger's math/physics arXiv rotation would
  otherwise miss). Axis 4-adjacent (complexity theory, general not quantum) — below the landmark
  bar, queued for visibility. Abstract + authors verified via direct arXiv API fetch this session.
- 2026-12-21 — hexagonmath.org, "Generalized Riemann Hypothesis Proven for Abelian Varieties with
  Real Multiplication over Totally Real and CM Fields" — https://hexagonmath.org/2612.05217v1 —
  despite its headline title, the abstract proves joint Sato–Tate equidistribution with an
  $O(\sqrt{x}\log x)$ prime-sum error bound for a restricted family of abelian varieties with
  self-adjoint real multiplication, plus the strong Tate conjecture in all codimensions for
  abelian varieties geometrically isogenous to products in that family — a genuine but RESTRICTED
  partial result, not literally GRH. BATCH PRODUCER triage pick (1 of 5) from today's ~50-item
  hexagonmath batch — see `logs/results_catalog.md` for the remainder. Axis 1. Below the landmark
  bar (restricted case, title overstates scope). Abstract verified via direct `curl` fetch of the
  per-category RSS feed this session.
- 2026-12-21 — hexagonmath.org, "Integral Mumford–Tate Conjecture Proven for Mixed Motives" —
  https://hexagonmath.org/2612.05194v1 — claims the integral Mumford–Tate conjecture (uniformly
  bounded local indices after one finite extension) for every rational mixed Nori motive over a
  finitely generated characteristic-zero field. BATCH PRODUCER triage pick (2 of 5), same batch as
  above. Axis 1. Below the landmark bar (technical, no independent engagement, hexagonmath's
  standing unrefereed-preprint caution tier). Abstract verified via direct `curl` fetch this
  session.
- 2026-12-21 — hexagonmath.org, "Kronheimer–Mrowka's Rank Conjecture Settled for All Rational
  Homology 3-Spheres and Their Knots" — https://hexagonmath.org/2612.05111v1 — proves framed
  instanton homology and $\widehat{HF}$ are isomorphic as $\mathbb{C}$-vector spaces for every
  closed rational homology 3-sphere (settling the Kronheimer–Mrowka rank conjecture over
  $\mathbb{C}$ in this setting), and more generally that sutured instanton and sutured Heegaard
  Floer homology have equal dimension for balanced sutured manifolds with $H_2=0$ — explicitly
  building on a COMPANION item in today's same batch, "Sutured instanton homology is isomorphic
  to sutured Heegaard Floer homology" (https://hexagonmath.org/2612.05231v1), which itself states
  it relies on "a recent AI-generated result" collapsing a spectral sequence relating knot Floer
  and instanton knot homology. BATCH PRODUCER triage pick (3 of 5, treating the linked pair as
  one item). Axis 1 (low-dimensional topology/gauge theory) — a significant structural unification
  of two major 3-manifold invariant theories, but age/fame of "the Kronheimer-Mrowka rank
  conjecture" specifically not established this session, no independent engagement, standard
  hexagonmath unrefereed-preprint caution plus an explicit internal AI-to-AI citation chain (one
  claimed result building on another, unaudited). Below the landmark bar for now — watch for
  low-dimensional-topology community reaction. Abstracts verified via direct `curl` fetch this
  session.
- 2026-12-21 — hexagonmath.org, "The Poonen–Voloch (2010) Conjecture Proven over Global Function
  Fields" — https://hexagonmath.org/2612.05104v1 — for $K$ a global function field, proves the
  Brauer-Manin set of a closed subscheme of a torsor under an abelian variety equals the adelic
  closure of its $K$-points, cut out by the Brauer group of the torsor alone (Poonen–Voloch,
  2010 — 16 years old) over function fields, plus a density dichotomy for points orthogonal to
  the Brauer group. BATCH PRODUCER triage pick (4 of 5). Axis 1. Below the landmark bar (barely
  over 15y, restricted to function fields not the full conjecture, no independent engagement).
  Abstract verified via direct `curl` fetch this session.
- 2026-09-29 (found 2026-12-19 via this weekly's Amendment G INSPIRE-HEP citation-chase pass,
  `sort=mostcited&q=de 2026-09-15->2026-10-15`) — JUNO Collaboration, "Measurement of Neutrino
  Oscillation Parameters at JUNO and Indication of the Neutrino Mass Ordering" —
  https://arxiv.org/abs/2609.37895 — world-leading ~1% precision on the atmospheric mass-splitting
  $\Delta m^2_{31}$ and improved solar-parameter measurements (207.2 live days, 8,294 inverse
  beta-decay candidates); combined with long-baseline accelerator constraints, favors NORMAL mass
  ordering at only 2.1σ (one-sided, worst-case over CP phase; Bayes factor 10.18). Axis 3. Below
  bar: a precision re-measurement of already-known parameters, not a first-of-kind detection, and
  the mass-ordering indication itself is far short of a discovery-level significance — exactly the
  hard rule's "an N-sigma bump is not a discovery until the community confirms" case. Abstract +
  collaboration verified via direct arXiv API fetch this session.
- 2026-12-16 — Correia, Faisal, "Disproving the PPT$^k$ Conjecture for Every $k$: No Fixed Power
  Breaks Entanglement for All PPT Channels" — https://arxiv.org/abs/2612.27195 — extends
  Christandl's PPT-squared-conjecture disproof (k=2, previously disproven) to every $k$: for each
  $k$, a PPT channel preserving entanglement for $k$ iterations but breaking it on the next.
  Axis 4. Below bar (the PPT$^2$ conjecture itself is ~15 years old but not independently confirmed
  celebrated beyond quantum-information theory this session). Abstract + authors verified via direct
  arXiv API fetch this session (quant-ph category-rotation title-triage).
- 2026-12-15 — Jansma, "The monotonicity conjecture for multi-party entanglement is false" —
  https://arxiv.org/abs/2612.25622 — disproves the conjectured monotonicity of multi-entropy (a
  Rényi-entropy generalization) under merging parties, via an explicit four-qubit counterexample
  family. Axis 4. Below bar (recent-vintage conjecture, single author, no corroboration yet).
  Abstract + author verified via direct arXiv API fetch this session.
- 2026-12-16 — Xu, "A conjecture of Erdős on products of terms in arithmetic progression" —
  https://arxiv.org/abs/2612.26206 — proves an Erdős conjecture that the product of sufficiently
  many consecutive terms of a primitive arithmetic progression is never a perfect power, plus an
  effective inverse-sieve generalization. Axis 1. Below bar (a genuine Erdős conjecture but age/
  fame-beyond-subfield not independently confirmed this session; related to, but distinct from, the
  already-known Erdős–Selfridge theorem for consecutive integers). Abstract + author verified via
  direct arXiv API fetch this session (math.NT title-triage).
- 2026-12-16 — Di, Peng, "A proof of Snevily's rearrangement conjecture" —
  https://arxiv.org/abs/2612.26628 — fully resolves Snevily's 1999 conjecture (Amer. Math. Monthly)
  on rearrangements of sequences in $\mathbb Z_n$ avoiding repeated sums, extending the
  Kézdy–Snevily partial case. Axis 1. Below bar (27 years old, not yet independently engaged/shown
  celebrated beyond additive combinatorics). Abstract + authors verified via direct arXiv API fetch
  this session (math.CO title-triage).
- 2026-12-16 (axis-1/5 AI-watch) — Winkler, "A Proof of the Flexible Atom Conjecture" —
  https://arxiv.org/abs/2612.27020 — proves Maddux's 1994 conjecture on finite representability of
  integral relation algebras with a flexible atom, adapting a GPT-6.2-Sol/ChatGPT-6.3-Astra
  construction (Lean-formalized). Below bar (32 years old, specialist relation-algebra subfield,
  not shown celebrated beyond it). Abstract + author verified via direct arXiv API fetch this
  session (math.RA title-triage).
- 2026-12-14 — Ionin, Kuzminskiy, Mikhailov, Semidetnov, "A counterexample to Moore's conjecture" —
  https://arxiv.org/abs/2612.21622 — a SECOND, independent disproof of Moore's conjecture on
  homotopy-group exponents (same conjecture as the already-queued 2026-12-13 Huang–Wu–Yang
  counterexample, arXiv:2612.21217) via a different six-cell complex construction. Notably, three
  of these four authors (Ionin, Kuzminskiy, Mikhailov) are the SAME author cluster already tracked
  on this ledger's Whitehead-asphericity-conjecture seed trend. Two independent groups now
  disproving the same conjecture within two days is a convergence data point to watch (not yet the
  ≥3-group DIRECTION bar). Axis 1. Abstract + authors verified via direct arXiv API fetch this
  session (math.AT title-triage).
- 2026-12-13 (hexagonmath, BATCH PRODUCERS individual pick, EXTREME caution — "None of this
  contribution has been checked and understood by any human") — Howe, Huffman, Kohlmeyer, Kruer
  (same author cluster already tracked via the Erdős-maximum-term-problem seed trend),
  "The balanced colouring conjecture of Erdős and Gyárfás" — https://hexagonmath.org/2612.03219v1 —
  claims a full resolution: every $r$-colouring of $K_{r^2+1}$ ($r\ge3$) admits $r+1$ vertices on
  which a colour is absent. Below bar pending independent engagement (per-submitter concentration
  flag: this cluster's output already has two seed trends on this ledger). Axis 1. Page opened
  directly via `curl` this session (hexagonmath `/rss/all` daily batch sweep).
- 2026-12-16 (hexagonmath, AI-assisted, "some parts checked by a human") — Xiang, "An
  infinite-dimensional real Banach space on which every operator attains its norm" —
  https://hexagonmath.org/2612.03189v1 — answers a question of Khatskevich, Ostrovskii and Shulman
  by constructing a renormed Banach space on which every bounded operator attains its norm. Axis 1.
  Below bar (specific named question's age/fame not independently confirmed this session). Page
  opened directly via `curl` this session.
- 2026-12-16 (hexagonmath, AI-generated, "none checked by any human") — Peng, "Mapping degrees to
  the Heisenberg manifold and undecidability of three-manifold domination" —
  https://hexagonmath.org/2612.03117v1 — answers Wang's question on $d$-domination for hyperbolic
  3-manifolds, showing the degree sets realized are exactly the computably-enumerable subsets of
  $\mathbb Z$ closed under squares, with degree-$d$-occurrence undecidable (c.e.-complete) for every
  $d>0$. Axis 1. Below bar (age/fame of "Wang's question" not independently confirmed this
  session). Page opened directly via `curl` this session.
- 2026-12-16 (hexagonmath, AI-generated, EXTREME caution — same submitter already tracked via the
  Smale's-mean-value-conjecture seed trend, "none checked by any human") — Dave Goel, "Tangent
  Flows Are Unique at All Singular Times in Surface Mean Curvature Flow" —
  https://hexagonmath.org/2612.03106v1 — claims to settle "the backward part of the tangent-flow
  uniqueness conjecture" for mean curvature flow of embedded surfaces in $\mathbb R^3$, without
  assuming the round cylinder is the only cylindrical-end shrinker. A genuinely significant
  geometric-analysis open problem (tied to the Colding–Minicozzi uniqueness-of-blowup program) if
  correct, held below the seed bar given the author's prior track record on this ledger and the
  total absence of human checking disclosed on the page itself — flag for promotion if independent
  engagement appears. Axis 1. Page opened directly via `curl` this session.
- 2026-12-14 (AI-assisted, human-disclosed) — Shibata, "A strictly convex $C^2$ energy hypersurface
  in $\mathbb{R}^4$ without elliptic Reeb orbits" — https://arxiv.org/abs/2612.21436 — disproves a
  longstanding conjecture that every compact strictly convex $C^2$ hypersurface in $\mathbb R^4$
  carries at least one elliptic closed Reeb orbit, via a hyperbolic-orbits-only construction.
  Author's own disclosure: "almost all of the mathematical ideas and proofs... were provided by
  ChatGPT6 Astra (OpenAI)." Axis 1/2 (symplectic geometry/Hamiltonian dynamics). Below bar (single
  author, brand-new, age of the specific conjecture not independently confirmed this session) —
  flag for promotion if independent engagement appears given the genuine significance of the
  underlying open problem. Abstract + author verified via direct arXiv API fetch this session
  (math.SG/DS/GT category-rotation title-triage).
- 2026-12-13 (unverified, found via a Peter Woit blog-comment pointer, NOT independently opened
  this session) — a commenter on Woit's "First Concrete Evidence for String Theory" post reports
  "somebody has supposedly found a gap in Kirti Joshi's proof of the abc conjecture at corollary
  9.11.1.1," pointing to https://github.com/Ember-Institute/KirtiJoshi-abc — a THIRD claimed proof
  of the abc conjecture (distinct from both OpenAI's and Alpöge-Anthropic's, already tracked above)
  by Kirti Joshi, not previously on this ledger at all. Neither the original Joshi claim nor the
  reported gap has been independently verified this session (a blog comment, not a primary) — chase
  next session: locate Joshi's own abc-conjecture preprint directly and assess independently before
  any ledger action.
- 2026-12-15 — LIGO-Virgo-KAGRA Collaboration, "GWTC-6.0: Observations Up to the End of the Fourth
  LIGO-Virgo-KAGRA Observing Run" — https://arxiv.org/abs/2612.23563 — the catalog's sixth release:
  100 new compact-binary-coalescence candidates (O4c, through 2025-11-18), 67 with detailed source
  properties, bringing the cumulative GWTC total to 490 transients with $p_\mathrm{astro}\ge0.5$.
  Includes GW250207_115645 (SNR 68.9), the SECOND LOUDEST gravitational-wave signal observed to
  date. Companion papers same batch: "GWTC-6: Constraints on the Cosmic Expansion Rate and Modified
  Gravitational-Wave Propagation" and an Open Data release. Abstract + authors verified via arXiv
  API this session (gr-qc fresh-batch triage). Below the landmark bar for now (a periodic catalog
  update, not itself first-of-kind — the already-tracked GW231123/GWTC-5.0 entries cover the
  "most massive"/record-setting individual events) — watch for whether GW250207_115645 or any
  other O4c candidate draws its own dedicated follow-up analysis the way GW231123 did.
- 2026-12-11 — Jason Fang, Jason Bell, "A counterexample to Jacobson's conjecture" —
  https://arxiv.org/abs/2612.17947 — constructs a left-and-right noetherian complex algebra whose
  Jacobson radical has nonzero intersection of its powers, disproving Jacobson's 1956 conjecture (a
  70-year-old, recognized ring-theory open problem). "The construction and proof were discovered by
  Claude Fable 5.2 using research notes generated with the assistance of ChatGPT-6 Astra" — a
  cross-vendor AI-assisted construction with named human co-authors (Bell is an established ring
  theorist). Opened directly via the arXiv API this session (math.RA category-rotation
  title-triage). Below the landmark bar for now (long-standing but not yet shown to be celebrated
  beyond ring theory, and no independent expert engagement yet — posted 4 days ago) — watch for
  commentary/promotion.
- 2026-12-10 — Brück, Miller, Piterman, "Counterexamples to Rognes' connectivity conjecture" —
  https://arxiv.org/abs/2612.16744 — disproves a 1990s John Rognes algebraic-K-theory conjecture
  (common-basis-complex connectivity) for 15 Euclidean rings of integers of quadratic number
  fields, with new nonzero high-dimensional rational-cohomology classes for special linear groups
  as a corollary. Opened directly via the arXiv API this session (math.KT/math.AT category-rotation
  title-triage). Below the landmark bar (technical K-theory result, not shown to be celebrated
  beyond its subfield, named authors are the discoverers not independent engagers).
- 2026-12-13 — Huang, Wu, Yang, "Counterexamples to Moore's conjecture at every prime" —
  https://arxiv.org/abs/2612.21217 — constructs, for every prime $p$, a finite complex
  disproving Moore's conjecture on exponents of homotopy groups. Opened directly via the arXiv API
  this session (math.AT category-rotation title-triage). Below the landmark bar (age/fame not yet
  established, no independent engagement).
- 2026-12-12 — Ionin, Kuzminskiy, Mikhailov, Semidetnov, "A counterexample to Barratt's conjecture"
  — https://arxiv.org/abs/2612.20276 — disproves Michael Barratt's exponent conjecture in stable
  homotopy theory via an explicit smash-product construction. Opened directly via the arXiv API
  this session (math.AT category-rotation title-triage). Below the landmark bar (age/fame not yet
  established, no independent engagement).
- 2026-12-11 — Ilkyoo Choi, Kamil Sieniawski, "A proof of the Chen–Lih–Wu conjecture on equitable
  coloring" — https://arxiv.org/abs/2612.18726 — proves Chen–Lih–Wu's 1994 conjecture (equitable
  $k$-coloring of connected max-degree-$k$ graphs, with only $K_{k+1}$/$K_{k,k}$ exceptions) and,
  as a corollary, Meyer's 1973 "Equitable Coloring Conjecture" (an analogue of Brooks' theorem for
  equitable colorings, well known within graph-coloring theory) — a genuinely old (53-year),
  recognized named conjecture, FLAGGED as a strong candidate for landmark promotion once
  independent expert commentary appears (3 days old at fetch time, no engagement found yet — not
  "celebrated" beyond its own subfield on the record so far, so held below bar per the strict W50
  landmark-bar correction rather than seeded pre-emptively). Human-authored, no AI-disclosure
  caveat. Abstract/authors verified via arXiv API this session (today's math.CO/graph-theory
  conjecture-keyword sweep). Axis 1.
- 2026-12-09 — Nikolay Moshchevitin, "Disproof of the inhomogeneous version of Littlewood
  conjecture" — https://arxiv.org/abs/2612.15829 — constructs explicit $\alpha_1,\alpha_2,\eta_1,
  \eta_2$ disproving the inhomogeneous Littlewood conjecture (a variant of the still-open, famous
  1930s Littlewood conjecture in Diophantine approximation). Single-author unrefereed preprint by a
  respected Diophantine-approximation researcher; below bar (the disproved variant is not itself
  famous/old enough on its own, though adjacent to a celebrated parent problem). Abstract/authors
  verified via arXiv API this session. Axis 1.
- 2026-12-11 — Jianfeng Hou, Caiyun Hu, Hezhi Wang, "A Proof of the Kézdy–Snevily Conjecture" —
  https://arxiv.org/abs/2612.18393 — resolves a 1990s combinatorial conjecture on complete
  mappings/transversals of $\mathbb Z_n$ (Kézdy–Snevily). Below bar: recognized within additive
  combinatorics but no independent-engagement/celebrity signal found yet. Abstract/authors verified
  via arXiv API this session. Axis 1.
- 2026-12-11 — Hiroshi Ando, Isaac Goldbring, "A counterexample to the ultrapower bicommutant
  conjecture" — https://arxiv.org/abs/2612.18868 — answers, in the negative, a question of Connes
  and Takesaki (popularized by Sorin Popa) on whether $B_{\mathcal U}(M)=M$ forces a II$_1$ factor
  $M$ to be amenable; constructs a nonamenable counterexample group. Notable provenance (Connes is
  a Fields Medalist) but a technical operator-algebras question, not independently engaged yet —
  held below bar. Abstract/authors verified via arXiv API this session. Axis 1.
- 2026-12-14 (hexagonmath, same-day) — JustARandomGuy, "A Proposed Proof of the Morton–Silverman
  Uniform Boundedness Conjecture in All Dimensions" — https://hexagonmath.org/2612.01840 — a
  TENTATIVE ("proposed") deduction of the 1994 Morton–Silverman conjecture (arithmetic dynamics)
  from OpenAI's abc-conjecture machinery (see new seed trend above) plus an unverified "virtual
  nilpotence theorem of Jiang and Li." Doubly provisional (depends on two separate unrefereed
  claims); below bar. Found via today's hexagonmath `/rss/all` sweep. Axis 1.
- 2026-12-10 — "Prior Entanglement Cannot Enhance Logarithmic-Negativity Generation" —
  https://arxiv.org/abs/2612.17726 — proves prior shared entanglement cannot enhance the
  log-negativity entangling capacity of any finite-dimensional bipartite unitary, resolving a 2010
  conjecture of Campbell. Human-authored, no AI caveat; below bar (16-year-old conjecture, not yet
  independently engaged/celebrated). Abstract verified via arXiv API this session (today's math-ph
  full-abstract Amendment J pass). Axis 4 — closes today's axis-4 floor.
- 2026-12-14 (hexagonmath batch, below-bar, not individually evidenced — BATCH PRODUCERS catalog
  pointer) — today's `/rss/all` 50-item same-day batch triaged by title/abstract; the abc-conjecture
  independent reading (Tokuhiro Eto) and the Morton–Silverman item above were individually
  triaged; remainder (incl. "Translation symmetry breaking in a gas of hard spheres in dimensions
  8/24," "A Proposed Proof of..." variants, "Arithmeticity and transcendence of Calabi–Yau
  threefold attractors") bundled to `logs/results_catalog.md` under the hexagonmath producer line.
- 2026-10-06 (found 2026-12-11, capture-gap backfill) — doubleAI (Double Agent, an Israeli
  AI-for-science company; source-discovery candidate, staged below), "d-Regular Graphs of Girth
  $(8/5)\log_{d-1}n$" — https://www.doubleai.com/papers/girth85.pdf — for every prime power $q$,
  constructs an explicit infinite family of $(q^3+1)$-regular bipartite graphs with girth
  $\ge(8/5)\log_{q^3}n-O(1)$, raising the explicit-construction coefficient from $4/3$
  (Margulis; Lubotzky–Phillips–Sarnak, 1988 — unbeaten for 38 years) to $8/5$ — a genuine,
  concrete improvement on a well-known extremal-graph-theory construction, with an accompanying
  Lean formalization. ONE group only (below the ≥3-group DIRECTION bar) and not a named-conjecture
  resolution (an explicit-construction coefficient, not a yes/no conjecture) — below this ledger's
  seed bar on both prongs. Independent engagement found: Gil Kalai's 2026-12-09 round-up post
  discusses it directly and credits it as real. Primary PDF now opened and read IN FULL this
  session (`curl`+`pdftotext`, 2026-12-12 weekly) — confirms the abstract/construction exactly as
  recorded, no further detail changes the below-bar classification. **CORRECTION (2026-12-12
  weekly): the "Register covered it 2026-10-19" attribution was WRONG — directly checked this
  session (`tvly search`, site-filtered to theregister.com); the Register's only 2026-10-19
  doubleAI piece is about an unrelated product ("Maxwell," a code-execution/optimization model),
  not this graph-theory result. No Register (or other independent press) coverage of the girth
  result itself was found. Independent engagement rests on Gil Kalai's blog alone — downgrade the
  "first operational citation" to just the Kalai pointer; still below-bar.** Axis 1. Found via
  today's community-pulse pass on Gil Kalai's blog.
- 2026-12-10 — Wang, Yan, "Counterexamples to a conjecture of Bouchet on the diameter of even
  delta-matroids" — https://arxiv.org/abs/2612.16986 — constructs a connected loopless
  counterexample of every even order $n\ge12$ to a diameter conjecture of Bouchet recorded by
  Geelen in 1995 (~30 years old), also showing it is equivalent to a related min-max identity
  question raised by Andersen–Bouchet–Jackson (1996). Below bar: old enough but no independent
  engagement/celebrity found yet (just posted). Abstract/authors verified via arXiv API this
  session (today's math.CO title-triage pass). Axis 1.
- 2026-12-09 — Yinan Li, "Entanglement-assisted Shannon capacity can be smaller than the Lovász
  theta function" — https://arxiv.org/abs/2612.15316 — a single-author unrefereed preprint claims
  to resolve, in the negative, whether the entanglement-assisted zero-error Shannon capacity
  $\Theta_*(G)$ of every graph $G$ equals its Lovász theta function $\vartheta(G)$ — per the
  abstract, "a long-standing open problem in quantum zero-error information theory" — via explicit
  graphs (the McLaughlin graph, generalized-quadrangle point graphs) where a new upper bound $O(G)$
  strictly beats $\vartheta(G)$. NOTE: a 2018 asymptotic-spectrum paper (Zuiddam, arXiv:1810.00744)
  already argues quantum Shannon capacity and the Lovász theta function do not coincide in a
  related framework; this session did NOT independently reconcile the two results' precise scope
  (track, don't adjudicate — flag for an expert/future session). Flagged "unrefereed preprint —
  claim" per the hard rules. Abstract/categories (quant-ph/math.CO) verified via arXiv API this
  session. Axis 4.
- 2026-12-09 — Amogh Srivastav, Rishi Khatri, Subhabrata Majumdar, "First evidence for a light
  axion-like particle in the CMB" — https://arxiv.org/abs/2612.14868 — a single-group (3 authors)
  unrefereed preprint interpreting an already-reported 3-4σ CMB temperature-decrement anomaly as
  resonant conversion of CMB photons to a light ALP ($m_a\sim2.8$-$3.5\times10^{-14}$ eV); explains
  the signal's impact-parameter and filament-density profile. Flagged "unrefereed preprint — claim"
  per the hard rules: 3-4σ is below discovery threshold, single group, no independent confirmation
  yet. Abstract/authors/categories (astro-ph.CO/hep-ph/hep-th) verified via arXiv API this session.
  Axis 3.
- 2026-12-04/03 — Yuanpei Wang, Xiamiao Zhao (hexagonmath, 2 same-day-adjacent items) —
  https://hexagonmath.org/2612.00389v1 ("A Turán number with no asymptotic leading coefficient")
  and https://hexagonmath.org/2612.00292v1 ("A counterexample to the Erdős–Simonovits conjecture on
  short odd cycles") — distinct from the already-tracked Erdős–Simonovits RATIONAL EXPONENTS
  landmark (a different conjecture by the same name-pair). Found via this session's DORMANCY PROBE
  independent search for the rational-exponents trend; titles verified directly, abstracts not
  independently rendered this session (hexagonmath's JS-rendered abstract field did not resolve via
  `tvly extract` — titles/pages opened, PDF text not pulled). Below bar (single-submitter-pair,
  unrefereed hexagonmath items). 2nd+ same-week item from this submitter pair — per-submitter
  concentration flag. Axis 1.
- 2026-12-07 — Santiago Pineda Montoya (hexagonmath), "Convex bodies saturate the hot spots ratio in
  high dimensions" — https://hexagonmath.org/2612.00650v2 (PDF text read directly via `pdftotext`
  this session) — proves a conjecture of De Dios Pont, Hsu and Taylor that the supremum of the
  "hot spots ratio" ($\max_\Omega\psi/\max_{\partial\Omega}\psi$ for a first Neumann eigenfunction
  $\psi$) over convex domains of $\mathbb{R}^D$ tends to $\sqrt{e}$ as $D\to\infty$ (previously only
  known $C_D>1$ for large $D$); gives an explicit instance with ratio above 8/5. Topically adjacent
  to, but a DISTINCT conjecture from, the already-tracked Atar–Burdzy starlike hot-spots
  counterexample (that trend concerns interior-vs-boundary location of the extremum, not this
  ratio); NOT appended there. Below bar (the De Dios Pont–Hsu–Taylor conjecture is not long-standing
  ≥15 years). Found via this session's DORMANCY PROBE independent search for the hot-spots trend.
  Axis 1.
- 2026-11-25 — Venkatesa Chandrasekaran (Stanford), "An algebraic quantization of gravity from the
  null cone" — https://arxiv.org/abs/2611.34924 — a single-author, AI-assisted (GPT-6 Astra,
  ~400M tokens of compute per press coverage) claimed background-independent quantization of
  vacuum general relativity on 4D Lorentzian spacetimes, recovering the Bekenstein–Hawking entropy
  and its logarithmic correction for large Schwarzschild black holes. Flagged "unrefereed preprint
  — claim" per the hard rules: a single author, no experimental test, no peer review, and (so far)
  only a skeptical one-line comment from Sabine Hossenfelder's Backreaction blog (2026-11-29,
  intake only) — no independent expert engagement with the actual argument found this session.
  NOT seeded (quantum-gravity "solutions" are a recurring extraordinary-claim category; this is a
  single claim with zero independent corroboration so far). Abstract + categories (hep-th/gr-qc/
  math-ph) verified via arXiv API this session. Axis 2.
- 2026-12-05 — Zihuan Xu, "A uniform refinement of the Stewart–Yu bound for abc triples" —
  https://mathhelm.org/t/403 (manuscript `radical-bound-blms.pdf`) — improves the unconditional
  Stewart–Yu bound on $\log c$ for abc triples via a refined exponential-saving term ($\tau =
  1/(21e^2)$); an incremental effective-bound result, NOT a resolution of the abc conjecture
  itself and unrelated to the separate, still-statements-only Alpöge abc/Vojta announcement below.
  Below bar (technical quantitative refinement). Post + abstract opened directly this session. Axis 1.
- 2026-12-02 — Google DeepMind/Google Research "Cogentic" (arXiv:2609.40324), two same-day items —
  https://raw.githubusercontent.com/google-research/google-research/master/cogentic_research_papers/cohen_lenstra/ —
  "The average 5-torsion in class groups of imaginary quadratic fields" and "The second moment of
  the 3-torsion in class groups of quadratic fields is bounded": incremental Cohen–Lenstra-heuristics
  progress (same subfield as the already-tracked Alex Smith JAMS landmark), below bar on their own.
  SOURCE-DISCOVERY: this is a SECOND sighting of `github.com/google-research/google-research`
  (cogentic_research_papers) as a primary channel (1st: 2026-11-25 batch, staged in SOURCES.md
  2026-11-26) — crosses the ≥2-sighting promotion bar; flagged for the weekly to verify and
  promote. READMEs opened directly this session. Axis 1.
- 2026-12-07 — Levent Alpöge (Anthropic; already tracked via the RH/GRH and Euler/Navier-Stokes
  blowup trends), via X post https://x.com/__alpoge__/status/2130080183470411888 — announces,
  with an unnamed colleague and "heavily heavily using Claude," EIGHT further number-theory
  results: the abc conjecture (over number fields, uniform, optimal to first order), effective
  Roth, effective Mordell/Shafarevich, Vojta/Bombieri–Lang, effective Zilber–Pink for all mixed
  Shimura varieties, a candidate notion of "absolute shtuki," new proofs of ERH/Artin/Dedekind, and
  further corollaries (e.g. Skolem decidability). EXTREME CAUTION, far below even this ledger's
  usual AI-claim bar: the only public material is
  https://alpo.ge/statements_only.tar.gz (41 Lean files, downloaded and extracted directly this
  session — EVERY file's proof body is `sorry`; theorem STATEMENTS only, zero proofs, no paper, no
  manuscript). Not a checkable claim of any kind yet — pure announcement. Not seeded (no artifact to
  point to beyond bare statements); flagged as the TOP priority chase for the next session once (if)
  an actual proof/manuscript appears. Given the abc conjecture's magnitude (Oesterlé–Masser 1985,
  arguably number theory's most famous open problem after RH, and the subject of the Mochizuki/IUT
  controversy) this would be this ledger's highest-magnitude item ever if it eventually holds up —
  track the vetting arc from the very start. Axis 1.
- 2026-12-02 — AxiomMath, "Explicit positive-density Collatz convergence" —
  https://axiommath.ai/research/collatz-the-long-way-home (manuscript + Lean code at
  github.com/AxiomMath/CollatzPositiveDensity) — a seven-level-power-tower sharpening of Lech
  Mazur's 2026 explicit positive-density bound for the Collatz conjecture (itself building on
  Terence Tao's 2019/2022 "almost all orbits" theorem) — explicitly NOT a resolution ("the full
  conjecture remains open"), a technical quantitative refinement. Below bar on its own (same class
  as the already-queued hexagonmath Collatz-density refinement). Axis 1/5 (AxiomMath AI-assisted).
  Blog post opened directly this session.
- 2026-12-05 — Becerra, Katzarkov, Lupercio, "A counterexample to Hertling's variance conjecture"
  — https://arxiv.org/abs/2612.09166 — disproves Hertling's ~20-year-old conjecture bounding the
  variance of the spectrum for isolated hypersurface singularities (a tiny excess, 1/1,009,008,
  for the first family member). Below bar (no independent engagement yet; a specialized singularity-
  theory conjecture, not yet shown celebrated beyond its subfield). Abstract + authors verified via
  arXiv API this session. Axis 1.
- 2026-12-04 — Daniel Vitas, "Asymptotic L'vov-Kaplansky conjecture" — https://arxiv.org/abs/2612.07291
  — partial progress on the ~50-year-old L'vov-Kaplansky conjecture (images of multilinear
  polynomials on matrix algebras are vector spaces): proves existence of a threshold $N_d$ for each
  degree $d$, not the full conjecture for all $n$. Below bar (partial result). Abstract + author
  verified via arXiv API this session. Axis 1.
- 2026-09-02 (CAPTURE-LEAK, found 2026-12-05 via the weekly's Amendment G INSPIRE-HEP
  citation-chase pass, `sort=mostcited&q=de 2026-08-28->2026-09-28`) — LZ Collaboration, "Search
  for dark matter particle interactions in an extended nuclear recoil energy window with the
  LUX-ZEPLIN (LZ) experiment" — https://arxiv.org/abs/2609.02823 (182 citations per INSPIRE-HEP,
  unusually high for a ~3-month-old paper) — the collaboration's OWN extended-window (up to
  ~270 keV) search paper for the already-tracked "248 keV event" (see `study_shelf`), covering
  EFT and inelastic dark-matter models; directly on-topic for that study pick but never itself
  queued. Abstract + authors verified via direct arXiv API fetch this session. Axis 3.
- 2026-09-01 (CAPTURE-LEAK, found 2026-12-05 via the same Amendment G pass) — JiJi Fan, Matthew
  Reece, "Higgsino Above the Sea of Fog" — https://arxiv.org/abs/2609.01504 (113 citations) — a
  SECOND independent theoretical interpretation of the LZ 248 keV event as inelastic Higgsino
  dark matter, alongside the already-tracked arXiv:2609.01583 — a genuine second-group
  convergence data point on this sub-theme, below the seed bar on its own (theoretical
  interpretation, not a new observation). Abstract + authors verified via direct arXiv API fetch
  this session. Axis 3.
- 2026-12-04 — https://arxiv.org/abs/2610.01946 — "A shorter proof of the linear LIST Hadwiger
  conjecture": CAPTURE-LEAK fix (mechanical sweep this session) — named only in the Linear Hadwiger
  Conjecture trend's own notes ("noted, not separately queued") rather than as its own queue item.
  A different named sub-conjecture (the LIST variant) from that trend's own result, self-
  formalized by its own authors (not independent verification) — below bar on its own. Queued now
  per this session's capture-leak reconciliation sweep.
- 2026-12-04 — https://arxiv.org/abs/2612.04894 — Guantao Chen, Qiong Fan, Chunxiang Wang, "A new
  upper bound for diagonal Ramsey numbers R(n,n)": computer-assisted proof that
  $R(n,n)\le3.4451^n$, improving on Zhao/Booth-Clibborn/Schwahn and the Campos-Griffiths-Morris-
  Sahasrabudhe/Gupta-Ndiaye-Norin-Wei line of diagonal-upper-bound work. Found via today's
  DORMANCY PROBE on the (now-dormant) Ramsey-lower-bound trend — related sub-theme (the "diagonal
  r(k,k) barrier" that trend's notes flagged watching for) but upper-bound, not lower-bound;
  below this ledger's landmark bar on its own (an incremental numeric improvement). Opened
  directly via the arXiv API this session.
- 2026-12-04 — https://hexagonmath.org/2612.00362v1 (series: 2612.00359v1, 2612.00360v1,
  2612.00362v1, + part I not yet located) — Vincent Liu (contributor), "Alien Hodge Motives
  I-IV": claims to prove Grothendieck's standard conjectures (incl. the Hodge-type conjecture) —
  one of algebraic geometry's most famous open problem families, posed 1968 — for SEVERAL specific
  classes of varieties (smooth cubic fourfolds, certain Fano complete-intersection fourfolds,
  "almost all" reductions of rationally connected fourfolds over number fields, Gushel-Mukai
  fourfolds, Fermat hypersurfaces at supersingular primes) in positive characteristic, NOT the
  general conjecture. Does not clear this ledger's landmark bar (partial/case-restricted progress,
  not a resolution) but flagged prominently given the conjecture's extreme fame — would be a
  first-rank landmark if later work extends the method to the general case or draws expert
  commentary. AI-assisted ("mix of human-written and AI-generated text"), named contributor,
  "human understanding: all parts" claimed. Opened directly via `WebFetch` this session
  (hexagonmath `/rss/all` daily batch sweep, most significant item of today's ~50-item batch).
- 2026-12-04 — https://hexagonmath.org/2612.00395v1 — anonymous (student-submitted, "no author
  listed," GPT-6-Pro-assisted), "Proofs of the Mason–Elliott, Smith, Stahl–Nuttall, and
  Gonchar–Chudnovskies conjectures": four specialist conjectures (approximation theory /
  continued fractions, 1984-2006) at once. Below bar (narrow specialist conjectures, no fame
  beyond their own subfields). NOTABLE META-DETAIL: the poster states they were contacted by "a
  platform" called "Proofs and People" and plans to submit further manuscripts there — a
  possible new AI-math-disclosure-lane source, not yet independently verified/staged (flag for
  next session to locate and check it; same pattern as proofsandprompts.com/physicsandprompts.com
  but NOT yet confirmed to be a real, distinct site — could be a rendering of one of those two).
  Opened directly via `WebFetch` this session.
- 2026-12-04 — https://hexagonmath.org/2612.00366v1 — "A proof of the Shareshian–Wachs exponent
  conjecture for the chessboard complex" (Shareshian-Wachs, 2001): below bar (specialist
  topological-combinatorics conjecture). Opened directly via `WebFetch` this session.
- 2026-12-04 — https://mathhelm.org/files/817/radical-bound-blms.pdf (via
  https://mathhelm.org/t/403/a-uniform-refinement-of-the-stewart-yu-bound-for-abc-triples) — Zihuan
  Xu (Capital Normal University), "A uniform refinement of the Stewart-Yu bound for abc triples":
  an unconditional improvement of the Stewart-Yu bound toward the abc conjecture
  ($\log c\le R^{1/3}\exp(-\tau\log R/\log\log R)$). Human-authored, not AI-assisted. Below bar — a
  technical strengthening of a known partial result, not a resolution of the abc conjecture
  itself. CAPTURE-LEAK fix (posted 2026-12-01, named only via today's routine mathhelm.org feed
  check, not previously queued). Opened directly via `tvly extract` this session.
- 2026-12-04 — https://mathhelm.org/files/797/GS_X0N_All_Levels_20261122.pdf (via
  https://mathhelm.org/t/396/gross-schoen-heights-on-modular-curves-of-arbitrary-level-ai-generated)
  — an anonymous-poster-shared, GPT-6.0-Astra-generated claim of a lower bound on Gross-Schoen
  heights of modular curves $X_0(N)$ for all sufficiently large level $N$ (implying strict
  positivity), posted explicitly for "open mathematical discussion and independent verification" —
  no verification yet, no named author takes responsibility for the mathematics. EXTREME caution
  tier (unattributed AI claim, posted by a third party, zero vetting). Below bar; relevant to the
  Gross-Schoen-cycle/Bogomolov-conjecture area. CAPTURE-LEAK fix (posted 2026-11-22/seen 2026-11-24
  on mathhelm, not previously queued). Opened directly via `tvly extract` this session.
- 2026-12-04 — https://arxiv.org/abs/2611.41207 — Eren Ercan, "Counterexamples to Haiman's
  conjectures in every dimension greater than two": disproves
  Haiman's polygraph-freeness conjecture and a normality assertion for principal isospectral
  Hilbert schemes (generalizations of Haiman's own proved Polygraph Theorem, math/0010246,
  2000-2001) in every ambient dimension >2. Below this ledger's landmark bar: the specific
  generalization conjectured is old enough (`tvly search` confirms Haiman's original polygraph
  work dates to ~2000-2001, so a dependent later conjecture is plausibly ≥15y) but is a specialist
  commutative-algebra/algebraic-combinatorics statement, not celebrated beyond its subfield, and
  has no independent engagement yet. Opened directly via the arXiv API this session (math.AC
  title-triage sweep).
- 2026-12-04 — https://arxiv.org/abs/2611.41902 — Hao Chen, Yulin Hu, "A proof of Minh's
  conjecture" (edge-ideal symbolic/ordinary-power regularity equality), AND a second, CONFIRMED
  independent proof 3 days later by a disjoint author group — https://arxiv.org/abs/2612.02034 —
  Trung Chau, Amit Roy, Kamalesh Saha, "The regularity of symbolic-ordinary discrepancy of edge
  ideals and Minh's conjecture": two near-simultaneous, independently-authored resolutions of the
  same named commutative-algebra conjecture (no author overlap, verified via the arXiv API this
  session). Still below this ledger's landmark bar — a specialist technical conjecture, age/fame
  not established, no independent expert commentary yet — but the two-group near-simultaneous
  convergence is itself a notable signal to watch (could clear the ≥3-independent-source
  DIRECTION-trend bar if a third group follows). Opened directly via the arXiv API this session
  (math.AC title-triage sweep).
- 2026-12-04 — https://arxiv.org/abs/2612.04952 — Dinh, Le, Ho, "The Corrected BMV Conjecture and
  Centrality in Finite von Neumann Algebras": proves a von-Neumann-algebra-setting generalization
  ("corrected" variant) of the Bessis-Moussa-Villani conjecture (the original BMV conjecture was
  already resolved, Lieb-Vaaler/Stahl, ~2011-2013). Below bar — a technical extension, not a fresh
  resolution of a still-open named conjecture. Opened directly via the arXiv API this session
  (math.FA title-triage sweep).
- 2026-12-04 — https://arxiv.org/abs/2612.06189 — Yannick Meurice, "Roadmap for proving the
  Yang-Mills gap with the Tensor Renormalization Group": a methodology/roadmap paper (not a claimed
  proof) outlining a TRG-based rigorous approach to the Yang-Mills mass-gap problem — axis-2,
  adjacent to this ledger's tracked Yang-Mills-gap claim/Shepherding-Committee trend but a
  different author and a different (rigorous-approach, not claimed-proof) angle; no stage change
  to that trend. Below bar on its own (a proposed program, not a result). Opened directly via the
  arXiv API this session (hep-th title-triage sweep).
- 2026-11-30 — https://arxiv.org/abs/2611.40441 — Bei Niu, Xin Zhang, "A proof of the equitable
  vertex arboricity conjecture": settles the equitable vertex arboricity conjecture of Wu, Zhang,
  Li (2013) in full — every simple graph $G$ equitably partitions into $r$ induced forests whenever
  $r\ge\lceil(\Delta(G)+1)/2\rceil$. Human-authored, clean; below this ledger's landmark bar (13
  years old, <15-year threshold; not celebrated/independently engaged yet). Opened directly via
  arXiv API this session (math.CO title-triage sweep).
- 2026-11-29 — https://arxiv.org/abs/2611.39180 — Georgios Papas, "The Zilber-Pink conjecture for
  curves in $Y(1)^3$": a preliminary (20pp) proof of the Zilber-Pink conjecture for the curve case
  in $Y(1)^3$, via a polynomial height bound combining G-functions with an interpolated
  André-Bombieri Hasse principle. PARTIALLY CONDITIONAL on an unverified primary: the paper's own
  notes rely on "the author's notes on [an] OpenAI paper" ("Quaternionic division points on curves
  in the Siegel threefold," not independently opened this session). Cross-referenced to the
  already-tracked "Tangli Ge's claimed resolution of the Zilber-Pink conjecture for algebraic tori"
  trend (a different sub-case, same named conjecture) — not merged, not itself a full resolution.
  Opened directly via WebFetch this session (math.AG title-triage sweep).
- 2026-12-02 (hexagonmath, AI-generated, BATCH PRODUCERS individual pick) —
  https://hexagonmath.org/2612.00182 — Sihan Chen, "The Mumford-Tate and Ogus conjectures":
  CONDITIONAL result only — proves the Mumford-Tate conjecture implies Ogus's absolute Tate
  conjecture for abelian varieties, with unconditional cases limited to abelian surfaces and
  geometrically-simple prime-dimension abelian varieties; neither named conjecture is resolved in
  general. "Primarily AI-generated" (ChatGPT/GPT 6.2 Astra); page states human reviewers checked
  the main argument and found no errors, but simplification/attribution work is unfinished. Below
  landmark bar (partial/conditional, not independently engaged). Opened via `WebFetch` this session.
- 2026-12-02 (hexagonmath, AI-generated, BATCH PRODUCERS individual pick, EXTREME caution) —
  https://hexagonmath.org/2612.00160 — Floris Alderliefste, "Grothendieck's conjectures on the
  cohomological dimension of affine schemes": claims counterexamples to three of four conjectures
  from Grothendieck's unpublished Montpellier notes (cote 31, sheet 84) bounding l-cohomological
  dimension of excellent affine schemes, plus corrected/partial versions. Page states plainly: text
  and counterexamples are wholly AI-generated (GPT-6 Astra finding counterexamples, Claude Opus 5.5
  writing proofs, a separate Claude instance "refereeing") and "No human has checked it; nothing is
  formalized here." Notable only for the Grothendieck attribution — does NOT clear the landmark bar
  (not celebrated as a public conjecture, zero independent human engagement). Per-submitter
  concentration: Alderliefste's 2nd of 3+ same-day items on this ledger today (see also the
  reactivated Hopf-S⁶ trend above). Opened via `WebFetch` this session.
- 2026-12-02 (hexagonmath batch, below-bar, not individually evidenced — BATCH PRODUCERS catalog
  pointer) — a further ~45-item same-day/next-day hexagonmath `/rss/all` batch triaged by title;
  five items (above) individually opened, the rest bundled to `logs/results_catalog.md` under the
  hexagonmath producer line, including a per-submitter concentration cluster (Robert Kadlec: six
  same-day "Explicit effective irrationality measures" papers on ζ(3)/ζ(5)/Catalan's constant/
  Euler-Mascheroni-adjacent constants; Christopher D. Long: five same-day permutation-statistics
  papers), plus a "Igor Pak"-contributed #P-completeness result explicitly disclosed as "fully
  written by ChatGPT-6 Pro in response to a single prompt" with "no mathematical contribution" from
  the named contributor, a disputed cubic-grid-conjecture refutation, and two Alderliefste "Connes's
  cutoff trace formula" papers that cite the already-tracked Alpöge RH/GRH claim as an established
  theorem (unverified, flag for that trend's own watch).
- 2026-12-01 (found via today's Terence Tao blog sweep, axis-5 WATCH, discovered-source candidate
  staged in SOURCES.md) — "Physics and Prompts" (physicsandprompts, per the guest post by Klinger,
  Cummings, Keeler, https://terrytao.wordpress.com/2026/11/30/on-a-physicists-version-of-proofs-and-prompts/)
  — a new physicist-run forum for AI-in-physics discussion, modeled directly on the already-tracked
  proofsandprompts.com (mathematicians' equivalent). No math/physics primary result; a governance/
  community-infrastructure launch. Opened directly this session.
- 2026-11-30 (found 2026-12-01, SIGNIFICANT BUT OFF-AXIS — logged for the record, not tracked) —
  Anthropic released four theoretical papers on lattice cryptography (using unreleased Claude
  models), including a quantum algorithm for integral/module lattices and an assessment of its
  real-world impact on ML-KEM/ML-DSA/HAWK; reviewed pre-release by outside cryptographers and the
  US government (per Anthropic's own announcement). Hacker News front page, 461 + 217 points.
  Verified real (not a misattribution, unlike the prior session's KeyBreak rumor) via `tvly
  search` this session; NOT opened at the primary-source level. OUT OF SCOPE for this ledger: this
  is quantum-ALGORITHM/cryptanalysis TECHNOLOGY (attacking post-quantum cryptography), the sibling
  quantum-computing radar's beat per this ledger's own axis-4 scope note ("track the physics/math,
  not the machine") — queued here only so a genuinely significant off-axis item isn't silently
  dropped, per the exploration-slot convention. Do not promote to a trend on this ledger.
- 2026-11-26 — "The KeyBreak Cryptanalysis Agent" (Qi Wang, Zhian Qian, Changhao Yuan, Juanru Li,
  Xiaogang Zhou, Shi Bai, Yu Yu — Shanghai Jiao Tong University, East China Normal University,
  China Telecom Quantum Information Technology Group; base model GPT-6 Astra), "Provable Integer
  Factorization via Multilevel Descent: Approaching Heuristic Bounds" — https://crypto.sjtu.edu.cn/factoring.pdf
  — a variant of the number field sieve: conditional (GRH) running time $L_N[1/3,2.97]$, PLUS an
  unconditional bound $L_N[1/3,10^{13}]$ (impractical constant, but hypothesis-free, same exponent
  class as the already-tracked Google Cogentic factoring trend above — a SECOND independent
  group/approach in this exact sub-theme, watch for a 3rd to trigger a DIRECTION-trend promotion).
  The authors' own abstract explicitly states "the result is asymptotic and is not a cryptographic
  break." PDF opened and read directly this session (`pdftotext`); NOT on arXiv (self-hosted on
  the university group's own page) — found via a hexagonmath follow-on preprint's bibliography
  (https://hexagonmath.org/2611.01427v1), itself traced from investigating a 2026-11-29 Hacker News
  front-page story ("Anthropic has made a major breakthrough in theoretical cryptanalysis," a
  Twitter/X link only, 358+ points). RESOLVED THE RUMOR'S MISATTRIBUTION this session: the actual
  primary is this SJTU/ECNU/China-Telecom-led work, not an Anthropic disclosure; the HN thread's
  "Anthropic" association traces to a follow-on hexagonmath review process (`2611.01427v1`'s own
  bibliography) using three AI models including "Claude Fable 5.2" as one of three independent
  "committee" audit seats reviewing the KeyBreak manuscript's errata — an AI-self-audit process
  internal to the hexagonmath ecosystem, NOT independent human expert peer review, and not an
  Anthropic-authored result. SOURCES.md: staged `crypto.sjtu.edu.cn` as a new discovered-source
  candidate (1 sighting).
- 2026-11-30 — hexagonmath.org, "Bounded gaps between Goldbach primes for almost all even
  numbers" — https://hexagonmath.org/2611.01403v1 — for each fixed $m\ge2$ there is a finite
  $H_m$ such that, for almost every even $N$, some interval of diameter $\le H_m$ in $[N/9,N/2)$
  contains $m$ primes $p$ with $N-p$ also prime; establishes the existence of a new named
  constant ("Akeno's gap constant" $\Xi^*$) and separately shows the normalized gap $\Xi=0$, via a
  weighted Maynard sieve + finite Ramsey theory. Does NOT resolve the Goldbach conjecture itself
  (which concerns existence, not gap statistics) — below the landmark bar (not a named
  long-standing conjecture's resolution), but a genuine new technical result worth watching for
  analytic-number-theory community reaction. Abstract opened directly this session; unrefereed
  hexagonmath preprint, author not yet checked.
- 2026-07-14 (CAPTURE-LEAK, found 2026-11-28 via the weekly's Amendment G INSPIRE-HEP citation-
  chase pass — the `de <start>-><end>` inline-query syntax fix, see `logs/strategy_notes.md`) —
  GRAVITY Collaboration et al., "Discovery of a star sensitive to the spin of Sagittarius A*" —
  https://arxiv.org/abs/2607.12664 (Nature 657, 359–363, 2026) — the discovery of S301, a faint
  main-sequence star on an 8.7-year, highly eccentric orbit around Sgr A* with pericentre velocity
  ~25,000 km/s, bringing it within reach of near-infrared interferometry/future ELT spectroscopy
  sensitive to the Kerr-metric spin of the Milky Way's central black hole — a first STEP toward a
  direct spin measurement, not the measurement itself (axis-3 gravitation; peer-reviewed in
  Nature). Primary opened/verified via the INSPIRE-HEP API this session; ~4.5 months old, never
  previously surfaced by any daily title-keyword sweep (no "conjecture/theorem/proof" keyword hit).
- 2026-11-26 — hexagonmath.org, Dave Goel, "Turán's Hermite strip problem (1967) is resolved: the
  sharp half-width is 0.90366…" — https://hexagonmath.org/2611.01106v1 — resolves a 59-year-old
  open problem from Hayman's 1967 research-problems collection (Turán asked whether a single strip
  |Im z|≤c contains a zero of every polynomial 1+2z+aH_n(z)+bH_m(z) for Hermite polynomials H_n,
  H_m): finds the sharp half-width for the FULL two-parameter family, extending Makai-Turán's
  existence result and Schmeisser's 1971 trinomial-case value (0.52892…). Long-standing but a
  solo, unrefereed hexagonmath submission with zero independent engagement found this
  session — below the landmark bar (not yet celebrated/independently engaged) despite the age.
  Opened directly this session.
- 2026-11-26 — hexagonmath.org, Ivan Besevic, "Nested-Ovals Fewnomial Systems: A Universal
  Two-Parameter Disproof of Kouchnirenko's Conjecture for All $(t_1,t_2)\ge(3,3)$" —
  https://hexagonmath.org/2611.01126v1 — a 51-year-old conjecture (Kouchnirenko, 1975, on the
  maximum number of positive real solutions of sparse polynomial systems) disproven via an
  explicit nested-ovals curve-family construction, for the whole $(t_1,t_2)\ge(3,3)$ range at
  once. Solo, unrefereed hexagonmath submission, zero independent engagement — below the landmark
  bar. CONCENTRATION NOTE: same submitter's 2nd same-day item (see next entry). Opened directly
  this session.
- 2026-11-26 — hexagonmath.org, Ivan Besevic, "Breaking the Linear-Ansatz Barrier for the
  Sum-of-Square-Roots Problem" — https://hexagonmath.org/2611.01119v1 — a bound improvement
  ($r(n,k)=O(n^{-2k+1/2})$ for all $k\ge2$, with sharp $k=2$ separation bounds and a Lean 4
  formalization) on the sum-of-square-roots problem, a well-known open problem in computational
  geometry/complexity — a partial result, not a resolution. CONCENTRATION: this submitter's 2nd
  tracked item today (see prior entry, the Kouchnirenko disproof). Opened directly this session.
- 2026-11-26 — hexagonmath.org, Bernhard Boehmler, "A Proof of Linckelmann's Conjecture on Outer
  Derivations of Blocks" — https://hexagonmath.org/2611.01094v1 — a claimed proof of a named
  conjecture in modular representation theory of finite groups. Solo, unrefereed hexagonmath
  submission, zero independent engagement, age/provenance not independently confirmed this
  session — below the landmark bar. Opened directly this session.
- 2026-11-26 — hexagonmath.org, Greta Panova, "Counting contingency tables, Kostka numbers, and
  Littlewood-Richardson coefficients with unary inputs is #P-complete" —
  https://hexagonmath.org/2611.01117v1 — a complexity-hardness classification in algebraic
  combinatorics, from an established researcher in the field (Panova), but a hexagonmath
  self-posting with no independent engagement found this session and not itself the resolution of
  a long-standing NAMED conjecture — below the landmark bar, flagged for a closer read next
  session given the author's standing. Title/author/abstract opened directly this session.
- 2026-11-25 — Cogentic (Google Research/DeepMind), "Breaking the Square-Root Barrier for the
  Log-Rank Conjecture" — https://github.com/google-research/google-research/blob/master/cogentic_research_papers/logrank_conjecture/paper.pdf
  — PARTIAL progress toward the Log-Rank Conjecture of Lovász–Saks (1988, 38 years old, a leading
  open problem in communication complexity): improves the deterministic-communication-complexity
  exponent from Lovett's (2016) $O(\sqrt r\log r)$ and Sudakov–Tomon's (2023) $O(\sqrt r)$ to
  $O(r^{1/2-\varepsilon})$, $\varepsilon=5\times10^{-6}$ — a genuine but small polynomial
  improvement, not a resolution (the conjecture itself predicts $\mathrm{polylog}(r)$). Same
  Nov-25 Cogentic batch as the new factoring/discrete-log seed trend above. PDF opened directly
  this session.
- 2026-11-25 — Cogentic, four further same-batch items, each below the landmark bar, triaged by
  title/abstract only (BATCH PRODUCERS cap): "An Exact Polynomial-Time Algorithm for 1/5-Approximate
  Nash Equilibria in Bimatrix Games"; "Unconditional Edge Reconstruction of Simple Graphs of Linear
  Density"; "Nearly Tight $O(\log\log\log m)$ Prophet Inequalities for Subadditive Combinatorial
  Auctions" (2026-11-23); "Polynomial Dimension Dependence for Fictitious Play Convergence"
  (2026-11-23) — https://github.com/google-research/google-research/tree/master/cogentic_research_papers
  — game-theory/algorithms results, axis-1-adjacent but narrow-specialist, none a named
  long-standing conjecture resolution.
- 2026-11-26 — Gravitational collapse to extremal Schwarzschild-de Sitter black holes with
  $\Lambda>0$: counterexamples to the third law of black-hole thermodynamics without charge —
  https://arxiv.org/abs/2611.34542 — constructs regular Einstein-scalar-field Cauchy data forming
  an EXACTLY extremal black hole (or white hole/Nariai solution) in finite time, for any scalar
  mass including zero — a notable mathematical-GR result on black-hole third-law violations.
  Axis 2 (gr-qc/hep-th/math-ph cross-listed). Abstract verified via today's arXiv RSS title-triage
  sweep; chase next session for any independent commentary (this is a specialist but genuinely
  new result, not yet assessed against the landmark bar).
- 2026-11-26 — Non-Perturbative Resolution of Luttinger's Theorem Violations in Strongly Correlated
  Systems — https://arxiv.org/abs/2611.07933 — resolves a known paradox (apparent violations of
  Luttinger's theorem, which relates electron number to the Luttinger count, in strongly correlated
  systems) by showing the mismatch is a pure zero-frequency boundary term the conventional proof
  implicitly drops. Axis 3 (cond-mat.str-el), physics-axis item (flagging per the W46
  physics-crowding-out concern). Abstract verified via today's arXiv RSS title-triage sweep.
- 2026-11-26 — The Transverse Finiteness Conjecture for pseudo-Anosov flows via universal circles
  — https://arxiv.org/abs/2611.33320 — proves Mosher's 1996 conjecture (30 years old): every taut,
  finite-depth foliation of an atoroidal 3-manifold is almost transverse to only finitely many
  pseudo-Anosov flows up to orbit equivalence, plus a companion rigidity result. Narrow specialist
  (3-manifold topology/foliation theory) — no outside-fame signal found this session, held below
  the landmark bar pending any wider engagement. Axis 1. Abstract verified via today's arXiv RSS
  title-triage sweep.
- 2026-11-26 — A proof of Nakamura's conjecture — https://arxiv.org/abs/2611.19558 — proves
  Nakamura's conjecture on the relation between the 2D Toda model and solutions of the Ernst
  equation (general-relativistic integrable systems), building on the authors' own prior Pfaffian-
  solutions work. Narrow specialist (axis 1/2 interface). Abstract verified via today's arXiv RSS
  title-triage sweep.
- 2026-11-26 — The Kalton–Peck space disproves Rubio de Francia's conjecture — https://arxiv.org/abs/2611.33556
  — disproves Rubio de Francia's conjecture on intermediate UMD Banach spaces by showing the
  classical complex Kalton–Peck space is not isomorphic to any complex interpolation space between
  a UMD space and a Hilbert space. Narrow specialist (functional analysis/interpolation theory).
  Axis 1. Abstract verified via today's arXiv RSS title-triage sweep.
- 2026-11-26 — A proof of the Nevo-Peeva conjecture: Exact regularity and linear powers of gap-free
  edge ideals — https://arxiv.org/abs/2611.33501 — settles both open problems of Nevo and Peeva on
  the regularity of powers of edge ideals for gap-free graphs. Narrow specialist (commutative
  algebra). Axis 1. Abstract verified via today's arXiv RSS title-triage sweep.
- 2026-11-26 — Bolognesi's Conjecture for Nonnegative-Charge Iterated Magnetic Bags —
  https://arxiv.org/abs/2611.34557 — proves Bolognesi's magnetic-bag conjecture (Bogomolny
  monopoles) for iterated magnetic bags with nonnegative charge density. Narrow specialist
  (math-ph/gauge theory). Axis 2. Abstract verified via today's arXiv RSS title-triage sweep.
- 2026-11-23 — Wei-Chun Chen, Wei-Ting Kao, Chun-Kai Lien, "Generic Strong Regularity and the
  Branson-Gover Conjecture" — https://arxiv.org/abs/2611.30498 — proves a generic-open-dense-set
  (not fully general) case of the Branson-Gover-Canzani conjecture on conformal-GJMS-operator
  kernels — PARTIAL, narrow specialist (conformal differential geometry). Axis 1. Abstract +
  authors verified via direct arXiv API fetch this session (math.DG title-triage).
- 2026-11-23 — Udhav Fowdar, "On the quaternionic Goldberg conjecture" — https://arxiv.org/abs/2611.30608
  — proves a quaternionic-Kähler analogue of the Goldberg conjecture for compact 8-manifolds with
  an Sp(2)Sp(1)-structure. Narrow specialist (quaternionic Kähler geometry). Axis 1. Abstract +
  author verified via direct arXiv API fetch this session (math.DG title-triage).
- 2026-11-24 — Nina Lebedeva, "The Boundary Conjecture for Smoothable Alexandrov Spaces" —
  https://arxiv.org/abs/2611.30860 — full proof of a boundary-curvature result for noncollapsed
  limits of Riemannian manifolds; narrow specialist subfield (Alexandrov geometry), no fame/
  engagement signal found this session. Axis 1. Abstract + author verified via direct arXiv API
  fetch this session (math.DG/math.MG title-triage).
- 2026-11-23 — Nero Budur, Quan Shi, Huaiqing Zuo, "The monodromy conjecture for remarkable poles"
  — https://arxiv.org/abs/2611.30999 — proves the strong monodromy conjecture (Igusa's, 1988, a
  long-standing singularity-theory/arithmetic-geometry conjecture) for the special subclass of
  "remarkable" poles — PARTIAL (a subcase, not the general conjecture). Axis 1. Abstract + authors
  verified via direct arXiv API fetch this session (math.AG title-triage).
- 2026-11-23 — Alexander Pigazzini, "The Kao-Lai-Osting Conjecture for the Second Laplace
  Eigenvalue on Riemannian Two-Tori" — https://arxiv.org/abs/2611.31024 — proves the $k=2$ case of
  a recent (not long-standing) spectral-geometry conjecture. Axis 1, narrow specialist. Abstract +
  author verified via direct arXiv API fetch this session (math.DG title-triage).
- 2026-11-23 — Andrea Agazzi, David F. Anderson, Daniele Cappelletti, Lucie Laurence, Jonathan C.
  Mattingly, "A proof of the chemical recurrence conjecture in two dimensions" —
  https://arxiv.org/abs/2611.31221 — proves the long-standing (within its own subfield) chemical
  recurrence conjecture for weakly-reversible reaction networks, restricted to 2 dimensions —
  PARTIAL. Axis 1 (math.PR), narrow specialist (chemical reaction network theory). Abstract +
  authors verified via direct arXiv API fetch this session.
- 2026-11-23 — Lucas Fagan, Jon McCammond, "Fake surfaces for some potential Andrews-Curtis
  counterexamples" — https://arxiv.org/abs/2611.31420 — explores (does not resolve) the famous,
  long-standing (1965) Andrews-Curtis conjecture: constructs fake-surface combinatorics for the
  Akbulut-Kirby family of potential counterexamples. Below bar (exploratory, not a resolution) but
  flagged given the conjecture's fame — watch for whether this enables an actual counterexample or
  disproof. Axis 1. Abstract + authors verified via direct arXiv API fetch this session
  (math.GT/math.GR title-triage).
- 2026-11-23 — Durvudkhan Suragan, "A Proof of the Ovals Conjecture" — https://arxiv.org/abs/2611.31665
  — proves the Benguria-Loss ovals spectral-geometry conjecture (lowest eigenvalue of a periodic
  Schrödinger operator on a closed curve). Narrow specialist subfield, age/fame not established
  this session. Axis 1. Abstract + author verified via direct arXiv API fetch this session.
- 2026-11-24 — Guang Li, Wenqian Zhang, "A proof of the toughness conjecture for Kneser graphs" —
  https://arxiv.org/abs/2611.32376 — resolves Park et al.'s own recent conjecture on Kneser-graph
  toughness. Axis 1, narrow specialist. Abstract + authors verified via direct arXiv API fetch
  this session (math.CO title-triage).
- 2026-11-24 — Yang Cao, Zhiyu Tian, "Integral Hodge/Tate conjecture of quotients via weak
  approximation" — https://arxiv.org/abs/2611.32494 — PARTIAL progress on the integral Hodge/Tate
  conjectures for quotient varieties, related to (but a distinct technical case from) the
  already-queued "Tate conjecture for abelian fourfolds" item (2611.30237, queued 2026-11-23).
  Axis 1. Abstract + authors verified via direct arXiv API fetch this session (math.AG
  title-triage).
- 2026-11-24 — Aryeh Lev Zabokritskiy, "A Proof of the Balister-Győri-Schelp Conjecture on Perfect
  Matchings with Prescribed Differences" — https://arxiv.org/abs/2611.32557 — full proof of a
  recent (not long-standing) combinatorics conjecture named after living authors. Axis 1, narrow
  specialist. Abstract + author verified via direct arXiv API fetch this session.
- 2026-11-24 — Qi Guo, Marco Magliaro, Luciano Mari, Andreas Savas-Halilaj, "Equivariant harmonic
  maps from $\mathbb S^3$ to $\mathbb S^2$: on a counterexample to a conjecture of J. Eells" —
  https://arxiv.org/abs/2611.32603 — a RIGOROUS human construction "building on a remarkable
  AI-generated counterexample" to Eells' conjecture (Hopf invariant 0 or ±6), narrowing an existing
  disproof. Related to the already-catalogued (below-bar, `logs/results_catalog.md`) Hirst-Platt-
  Sá Earp-Stein disproof of Eells'/Ding's conjectures (2611.17697) — UNCLEAR this session whether
  this cites the SAME AI-generated example or a different one (not resolved; chase next session by
  opening this paper's reference list). If it is independent expert engagement with the already-
  catalogued item, that item should be reconsidered for promotion back to a seed at the next
  weekly per AGENTS.md's "a catalogued result is promoted when it later clears the bar" rule —
  flagged here rather than promoted outright given the citation ambiguity. Axis 1. Abstract +
  authors verified via direct arXiv API fetch this session (math.DG/math.AP Amendment J
  full-abstract pass).
- 2026-11-24 — Guantao Chen, Songling Shan, "An Asymptotically Sharp Form of the Overfull
  Conjecture" — https://arxiv.org/abs/2611.32763 — an asymptotic (not full) resolution of the
  Chetwynd-Hilton 1986 Overfull Conjecture, a well-known problem in chromatic-index/graph-coloring
  theory (40 years old, would imply several other longstanding conjectures if fully resolved) —
  PARTIAL. Axis 1. Abstract + authors verified via direct arXiv API fetch this session (math.CO
  title-triage).
- 2026-11-24 — Ziyu Neroli, "On the Fujii conjectures" — https://arxiv.org/abs/2611.32862 —
  disproves Fujii's first conjecture and proves his second (1988, analytic number theory,
  prime-counting weights), CONDITIONAL on RH for a nonprincipal character mod 4. Axis 1. Abstract +
  author verified via direct arXiv API fetch this session (math.NT title-triage).
- 2026-11-23 — Simon Foucart, "Solutions to Three Spline-Related Conjectures" —
  https://arxiv.org/abs/2611.31314 — AI-assisted paper settling (partially) three named spline-
  theory conjectures (Scherer-Shadrin, disproved; the author's own Lebesgue-function conjectures,
  proved; Schumaker, partially solved). Narrow specialist subfield, axis 1/5 watch. Abstract +
  author verified via direct arXiv API fetch this session (math.CA title-triage).
- 2026-11-24 — Guo-Hong Du, Tian-Nuo Li, Jing-Fei Zhang, Xin Zhang, "Resolving the Hubble Tension
  at $0.1\sigma$ with Early Dark Energy: Key Role of the Highest-redshift Galaxies from JWST
  Observations" — https://arxiv.org/abs/2611.32552 — a theoretical cosmology paper proposing an
  axion-EDE model reconciling $H_0$ measurements with JWST high-redshift galaxy data; one of many
  competing proposed resolutions of the Hubble tension (a major open problem in cosmology), not a
  first-of-kind detection. Axis 3. Abstract + authors verified via direct arXiv API fetch this
  session (astro-ph.CO Amendment J full-abstract pass context).
- 2026-11-23 — Andrew Strominger, Hongji Wei, "Every 3D Conformal Field Theory Has an
  $\mathcal L_\Lambda w_{1+\infty}$ Symmetry" — Phys. Rev. Lett. 137, 221601 —
  http://link.aps.org/doi/10.1103/64ht-cx15 — a universal structural result in Strominger's
  celestial-holography program, extending a recently-discovered deformed $w_{1+\infty}$ soft
  symmetry algebra from $\mathrm{AdS}_4$ gravity to every 3D CFT (incl. those dual to quantum
  gravity on $\mathrm{AdS}_4$). Programmatic progress, not a conjecture resolution or detection —
  below the trend bar. Axis 2. RSS item + abstract opened directly via `curl` this session
  (PRL DAILY-tier sweep).
- 2026-09-28 (CAPTURE-LEAK catch, found this session's mechanical id-sweep) — Freddie Illingworth,
  Raphael Steiner, "Disproof of the dominating Hadwiger conjecture" —
  https://arxiv.org/abs/2609.35361 — disproves the "dominating" strengthening of Hadwiger's 1943
  conjecture (every vertex in $T_j$, not just some, must neighbor $T_i$). This id was named in the
  "Linear Hadwiger Conjecture" trend's own `what` field, asserting it was "already queued" — it was
  not; queuing it now closes that leak. Below the seed bar on its own (a disproof of a strengthened
  variant, not the main conjecture); Steiner's co-authorship links it to the already-tracked trend
  as context, not evidence for it. Abstract + authors verified via direct arXiv API fetch this
  session.
- 2026-11-23 — Matt Broe, Ruofan Jiang, "The Tate conjecture for abelian fourfolds" —
  https://arxiv.org/abs/2611.30237 — proves the Tate conjecture for non-CM, non-ordinary abelian
  fourfolds over positive-characteristic function fields (combined with the authors' own prior
  work, this establishes it for abelian fourfolds over finitely generated fields); also proves
  Zarhin's minuscule-weights conjecture up to dimension 4 along the way. PARTIAL (a restricted
  case of the still-open general Tate conjecture, same class as the already-tracked "integral
  geometric Tate conjecture" queue item below) — below the seed bar, not a full resolution.
  Abstract + authors verified via direct arXiv API fetch this session (math.AG/math.NT
  title-triage, "conjecture" keyword hit).
- 2026-11-23 — Guowei Dai, Yingxin Sun, Yong Zhang, "Rayleigh's conjecture for clamped plates in
  dimensions four and five" — https://arxiv.org/abs/2611.29957 — proves Lord Rayleigh's 1877
  conjecture (the disk minimizes the fundamental frequency of a clamped plate of prescribed area)
  in dimensions 4 and 5 specifically. Long-standing (149 years) but a PARTIAL resolution (two
  dimensions, not the general case) — below the seed bar; persists here until the general case
  closes or independent engagement appears. Abstract + authors verified via direct arXiv API
  fetch this session (math.AP title-triage, "conjecture" keyword hit).
- 2026-11-19 (v1; arXiv mirror found 2026-11-23) — RJ Acuña, "The Strong AJ Conjecture for
  Hyperbolic Prime Knots is False" — https://arxiv.org/abs/2611.26905 — an arXiv posting of the
  SAME single-knot ($8_{11}$) counterexample to the Strong AJ conjecture already queued 2026-11-20
  as a hexagonmath item (2611.00686); AI-assisted, Lean-partial ("parts of it have been formalized
  in Lean"); the new paper notes Li-Li-Sun have since reported further counterexamples among
  non-hyperbolic prime knots. Abstract verified via direct arXiv page fetch this session — update to
  the existing queue item, not a new independent result.
- 2026-11-20 (v1) — Chalmers, "The Bapat-Sunder eigenvalue conjecture fails over the reals" —
  https://arxiv.org/abs/2611.23269 — full negative resolution (both complex and real fields now) of
  a 1986 conjecture of Bapat and Sunder on permanents of PSD matrices, with a quantum-optics
  application (a 36-mode interferometer violation). Axis 1/4-adjacent. 40 years old but a
  specialist-subfield (matrix permanent theory) conjecture; fame beyond that subfield not
  established this session — below the landmark bar pending wider engagement. Abstract + author
  verified via direct arXiv page fetch this session.
- 2026-11-20 (v1) — Zhang, Zhou, "On the Delandtsheer Conjecture" — https://arxiv.org/abs/2611.27275
  — full proof of a 1988 finite-geometry conjecture (a line-primitive automorphism group of a finite
  linear space is point-primitive). Axis 1. Long-standing but a specialist subfield; no outside
  engagement found this session. Abstract + authors verified via direct arXiv page fetch.
- 2026-11-20 (v1) — Deng, "A Proof of a Pólya–Szegő Conjecture: A PDE Approach to Capacity
  Inequalities" — https://arxiv.org/abs/2611.26633 — proves a planar capacity-ratio inequality
  (and its adjacent-dimension extension) attributed to Pólya and Szegő (their 1951 monograph on
  isoperimetric inequalities). Axis 1. Famous names, unclear whether this specific inequality is
  itself widely known beyond potential theory; single-author, unrefereed — queued pending wider
  engagement rather than seeded outright. Abstract + author verified via direct arXiv page fetch.
- 2026-11-19 (v1) — Chen, "Yau's first eigenvalue conjecture for embedded minimal hypersurfaces with
  constant scalar curvature" — https://arxiv.org/abs/2611.26893 — proves the constant-scalar-
  curvature special case of Yau's 1982 conjecture (first Laplace eigenvalue of an embedded minimal
  hypersurface of $S^n$ equals $n$). Axis 1. Yau's conjecture is famous; this is a PARTIAL (CSC-only)
  case, not the general conjecture — below the full-resolution landmark bar. Abstract + author
  verified via direct arXiv page fetch this session.
- 2026-11-20 (v1) — Barthel, Mann, Ray, Schlank, Senger, Weinstein, Zhou, "On the chromatic
  splitting conjecture in coheight 1" — https://arxiv.org/abs/2611.27879 — confirms predictions of
  Hopkins' chromatic splitting conjecture (stable homotopy theory, 1990s) in the $h=2$, $p$ odd case
  (an isomorphism) and a general retract theorem; a new "two-tower isomorphism" en route. A strong
  partial result by a notable multi-author team, not a full resolution. Abstract + authors verified
  via direct arXiv page fetch this session.
- 2026-11-20 (v1) — Inagaki, Pramatarova, "Counterexamples to a conjecture of Gao and Gu on weighted
  Catalan numbers" — https://arxiv.org/abs/2611.26953 — infinitely many counterexamples to a modern
  (not long-standing) conjecture; below the domain-cadence bar on age alone. Abstract + authors
  verified via direct arXiv page fetch this session.
- 2026-11-20 (v1) — Colmez, Nizioł, Shao, "Period maps and the $C_{\rm st}$ conjecture" —
  https://arxiv.org/abs/2611.27054 — constructs a family of elliptic curves violating the $C_{\rm
  st}$ conjecture in degree 1 over a Stein base, showing the conjecture does not extend beyond
  proper/Stein total spaces; technical arithmetic/p-adic geometry, strong authors (Colmez is a
  leading p-adic Hodge theorist). Abstract + authors verified via direct arXiv page fetch this
  session.
- 2026-11-20 (v1) — Varagnolo, Vasserot, "The non symmetric Hikita conjecture" —
  https://arxiv.org/abs/2611.27331 — partial construction of comparison maps for the Hikita
  conjecture in quiver gauge theories (non-symmetric case); isomorphism only under a dimension bound.
  Abstract + authors verified via direct arXiv page fetch this session.
- 2026-11-20 (v1) — Ai, Shi, "The categorical graph minor conjecture and matching complexes" —
  https://arxiv.org/abs/2611.27657 — disproves the categorical graph minor conjecture of Miyata-
  Proudfoot-Ramos (a modern, representation-stability-era conjecture) via a counterexample module,
  while proving it for modules depending on minor morphisms through induced edge-set injections
  (incl. matching complexes). Below the long-standing-age bar. Abstract + authors verified via
  direct arXiv page fetch this session.
- 2026-11-18 (v1) — Sherman, "Semi-exact functors and the conjecture of Coulembier and Flake" —
  https://arxiv.org/abs/2611.24471 — proves a weak form of a modern tensor-category conjecture
  (support theory vs. the Balmer spectrum). Below the long-standing-age bar. Abstract + author
  verified via direct arXiv page fetch this session.
- 2026-11-20 (v1) — He, "Calabi-Yau at 50: mathematical discovery in the age of AI" —
  https://arxiv.org/abs/2611.26974 — Yang-Hui He's historical/reflective survey on Calabi-Yau
  manifolds, the math-physics interface, and the growth of AI-assisted mathematics through 2026,
  written around the 50th anniversary of Yau's proof of the Calabi conjecture. Axis 5 WATCH (notes
  the AI-assisted-math wave; does not itself claim a new result). Abstract + author verified via
  direct arXiv page fetch this session.
- 2026-11-20 (v1) — Guu, "Moonshine Conjecture Formalized" — https://arxiv.org/abs/2611.27001 — NOT
  a straightforward formalization announcement: an epistemic/methodological essay arguing that a
  Lean-checked, agent-produced formalization of the Monstrous Moonshine conjecture does not by
  itself settle (1) whether the formal statements express the intended mathematics or (2) whether
  that meaning survives as dependencies evolve — directly relevant to this ledger's own axis-5
  AI-formalization-trust watch (and to the new GRH/Euler-NS trends above). Axis 5 WATCH. Abstract +
  author verified via direct arXiv page fetch this session.
- 2026-11-19 (v1) — Tomov, "A reciprocal-matrix proof of Sendov's theorem and applications to
  control theory" — https://arxiv.org/abs/2611.26766 — an independent, human, non-AI alternate-
  technique paper proving a known partial inequality (Tang-Zhang's quadratic inequality) in the
  Sendov-conjecture circle of ideas; connects to this ledger's already-tracked `study_shelf` item on
  the AI-assisted proofatlas.ai Sendov-conjecture claim (2026-08-05) as an independent, differently-
  motivated (control-theoretic) technique in the same territory, not a resolution of the full
  conjecture itself. Abstract + author verified via direct arXiv page fetch this session.
- 2026-11-26 — Teng Zhang, "When $D$-companion matrix meets Sendov's conjecture" —
  https://hexagonmath.org/2611.01092v1 — a THIRD independent proof in the same already-tracked
  Sendov-conjecture circle (after Mazur's AI-assisted original and Tomov's reciprocal-matrix
  paper above): removes the computer-assisted-verification step from Tao's own simplified proof
  by treating two parameter ranges separately, replacing finite verification with uniform
  analytic estimates. Opened directly via hexagonmath's `/rss/all` feed this session. Strengthens
  (does not change the stage of) the existing `study_shelf` Sendov item's vetting signal —
  independent human engagement now spans three distinct techniques.
- 2026-11-18 — Vals AI blog, "GPT-6.2 Astra Formalizes Smoktunowicz's Gap Theorem" —
  https://vals.ai/blogs — AI-watch-lane item (axis 5), a Lean formalization of a named theorem by a
  third-party AI-benchmarking firm, same pattern as this source's already-tracked Thomson-problem
  item. Not independently opened beyond the blog listing this session (title/date only) — unverified.
- 2026-11-21 (W47 capture-leak sweep: named only in the Ramsey-lower-bound trend's notes as a
  same-author-portfolio escalation, "logged for engagement, not independently re-queued" — never
  given its own queue line) — Gvozdić, Hunter, Milojević, Sudakov, "Sharp bounds for off-diagonal
  and tripartite canonical Ramsey numbers" — https://arxiv.org/abs/2610.03358 (2026-10-02) —
  Hunter-Milojević-Sudakov's own follow-up on Ramsey-adjacent canonical/tripartite bounds, not an
  independent group on the trend's own off-diagonal/hypergraph sub-theme. Axis 1. Title/authors
  verified via arXiv API this session; not independently re-opened in full.
- 2026-11-21 (W47 capture-leak sweep, same source as above) — Kaizhe Chen, "A note on the
  logarithmic exponent of Ramsey number $r(4,t)$" — https://arxiv.org/abs/2610.15293 (2026-10-11)
  — a short note on Lin-Zhang's result below (2610.17891), excluded from the Ramsey trend as
  below-bar. Axis 1. Title/author verified via arXiv API this session; not independently
  re-opened in full.
- 2026-11-21 (W47 capture-leak sweep, same source as above) — Martin Balko, Klára Grinerová, "A
  General Upper Bound on Multicolor Ordered Ramsey Numbers" — https://arxiv.org/abs/2609.28075
  (2026-09-23) — the Ramsey trend's own notes name this as "already tracked on the Harary-Hill
  conjecture trend"; no such evidence line was found there this session (a second, compounding
  leak) — an off-theme (ordered/upper-bound, not the trend's off-diagonal lower-bound sub-theme)
  Ramsey paper. Axis 1. Title/authors verified via arXiv API this session; not independently
  re-opened in full.
- 2026-11-21 (W47 capture-leak sweep, same source as above) — Qizhong Lin, Qiuyang Zhang, "The
  logarithmic exponent of the Ramsey number $r(4,t)$" — https://arxiv.org/abs/2610.17891
  (2026-10-13) — Lin's own follow-up (Lin is already a tracked author on this trend via the
  Lin-Niu evidence line), not an independent group. Axis 1. Title/authors verified via arXiv API
  this session; not independently re-opened in full.
- 2026-11-21 (W47 capture-leak sweep: named only in the Non-invertible-symmetries trend's notes
  as a same-author escalation, never given its own queue line) — Jie Han, Ferdinand Ihringer,
  Hendrik Van Maldeghem, "Optimally pseudorandom $K_4$-free graphs" — https://arxiv.org/abs/2609.32461
  (2026-09-26) — Ihringer's own follow-up (already a tracked author on the Ramsey trend via the
  Ihringer-Mattheus evidence line); pseudorandom-graph construction, not independently assessed
  against either trend's own bar. Axis 1. Title/authors verified via arXiv API this session; not
  independently re-opened in full.
- 2026-11-19 (v2, revised 2026-11-19 from a 2025-01-31 v1; CAPTURE-LEAK CATCH surfaced via the
  revision) — Benedek Kovács, Zoltán Lóránt Nagy, Dávid R. Szabó, "Settling the no-$(k+1)$-in-line
  problem when $k$ is not small" — https://arxiv.org/abs/2502.00176 — PARTIAL: settles the
  century-old no-$(k+1)$-in-line problem (max points in an $n\times n$ lattice with no $k+1$
  collinear) with the exact answer $kn$, but only for $n\ge k\ge C\log n$; the original $k=2$
  (no-three-in-line) case and other small-$k$ regimes remain open. Axis 1. Abstract + authors
  verified via direct arXiv page fetch this session.
- 2026-08-25 (v1), revised 2026-11-19 (v5) — Qihang Wang, "Fröberg's Conjecture for Products of
  Linear Forms: Split Powers and Inherited Syzygies" — https://arxiv.org/abs/2608.24797 — PARTIAL:
  an explicit "split powers" construction matching Fröberg's predicted Hilbert series for products
  of linear forms in four variables for $1\le d\le30$, with an asymptotic agreement result for
  large $d$; not a resolution of the general conjecture. Axis 1. Abstract + author verified via
  direct arXiv page fetch this session.
- 2026-11-19 — Felix Schwarzfischer, "A proof of the Lyons-Pemantle-Peres monotonicity conjecture
  for high offspring laws" — https://arxiv.org/abs/2611.25882 — PARTIAL: proves the LPP
  monotonicity conjecture (speed $\ell'(\lambda)<0$ throughout the transient biased-random-walk
  regime on a Galton-Watson tree) only for offspring laws with $Z\ge4$ a.s.; general case open.
  Axis 1. Abstract + author verified via direct arXiv page fetch this session.
- 2026-11-19 — Shutao Bi, "On the Type E case of the Brown Wemyss realization conjecture" —
  https://arxiv.org/abs/2611.25467 — PARTIAL/CONDITIONAL: constructs geometric realizations for
  the last (Type E) case of the Brown-Wemyss numerical-realization conjecture, completing the
  classification program begun by Brown-Wemyss's own Type A/D cases, but only under the
  hypothesis "radical growth dimension at most one." Axis 1. Abstract + author verified via direct
  arXiv page fetch this session.
- 2026-04-27 (v1), revised 2026-11-19 (v3) — Heath Pearson, "The maximum Cox complexity of a
  Fano-type variety and the Mukai conjecture" — https://arxiv.org/abs/2604.25023 — PARTIAL: defines
  a new "maximum Cox complexity" invariant and uses it to prove the Mukai conjecture only for
  "ambiently smooth" Fano varieties (a subclass containing 45% of smooth Fano threefold
  deformation families); general conjecture remains open. Axis 1. Abstract + author verified via
  direct arXiv page fetch this session.
- 2026-10-12 (v1), revised 2026-11-19 (v2) — E. Minguzzi, "A Cauchy Busemann function approach to
  the geometry of cosmological spacetimes with applications to Bartnik's conjecture" —
  https://arxiv.org/abs/2610.17092 — CONDITIONAL structural result toward Bartnik's splitting
  conjecture for timelike-complete spacetimes satisfying the timelike convergence condition: shows
  any counterexample must contain a specific causally-convex "cosmological wall" structure; not a
  resolution. Axis 2/3 (gr-qc). Abstract + author verified via direct arXiv page fetch this
  session. SUPERSEDED 2026-12-16: the same E. Minguzzi (with Ohanyan, Takahashi) posted a full
  resolution 2026-12-13, now promoted to its own seed trend ("Proof of Bartnik's cosmological
  splitting conjecture") — this precursor item kept here as historical record, not duplicated.
- 2026-11-19 — Xiyu Hu, "A One-Sided Liouville Theorem and a Critical Sparse-Support Inverse
  Theorem for Discrete Harmonic Functions" — https://arxiv.org/abs/2611.25952 — answers an open
  question of Buhovsky, Logunov, Malinnikova, and Sodin (Duke Math. J. 171 (2022), Remark 1.4): a
  nonnegative-on-most-of-every-large-square discrete harmonic function on $\mathbb Z^2$ is
  constant. A genuine resolution of a specific posed open problem by well-known analysts, not a
  named conjecture — below the landmark bar on that technicality. Axis 1. Abstract + author
  verified via direct arXiv page fetch this session.
- 2026-11-19 (unrefereed, AI-discovered — EXTREME caution) — Mario Krenn, Moritz Firsching, George
  Tsoukalas, Rishikesh Gajjala, Xuemei Gu, Swarat Chaudhuri, "A Tensor-Algebraic No-Go Theorem for
  High-Dimensional Photonic Greenberger-Horne-Zeilinger States Discovered with AlphaProof Nexus" —
  https://arxiv.org/abs/2611.26300 — a new no-go theorem in quantum optics (no complex-weighted
  monochromatic quantum graph exists for even $N\ge4$ photons when the target dimension $D\ge N$,
  ruling out a class of GHZ-state constructions), with the proof explicitly "discovered through
  AI-assisted formal proof search in Lean using AlphaProof Nexus" — a tool name not previously
  seen on this ledger (distinct from DeepMind's "AlphaProof"; provenance not independently
  confirmed this session). Axis 4 (quantum information physics) + axis-5 AI-watch (note the
  assistance, track the result). Abstract + authors verified via direct arXiv page fetch this
  session.
- 2026-11-20 (hexagonmath, AI-assisted, EXTREME caution) — RJ Acuna, "The strong AJ conjecture for
  hyperbolic prime knots is false" — https://hexagonmath.org/2611.00686 — despite the title, the
  actual claim is narrower: for the specific knot $8_{11}$, verifies Lê's $\widehat P=\widehat A$
  conjecture and Lê's "weak AJ conjecture" (confirming Zhang's prior composite-knot
  counterexample family carries an extra trefoil factor); explicitly cross-references Li, Li, and
  Sun's counterexamples among non-hyperbolic prime knots (already evidenced on this ledger's "AJ
  conjecture's failure for Whitehead doubles of torus knots" trend). A below-bar companion
  single-knot result, AI-assisted and partly Lean-formalized per the paper's own statement. Axis 1.
  Page opened directly via `curl` this session.
- 2026-11-17 (Anthropic's own disclosure page, AI-watch, EXTREME caution — unrefereed preprints,
  hexagonmath) — "Claude solves two open problems in the physics of black holes" —
  https://www.anthropic.com/research/claude-black-hole-physics — TWO distinct axis-2 results, both
  attributed to Claude agents and both WITHOUT a named conjecture (so below the landmark bar even
  before caution is applied): (a) finds the Hawking-Page-type deconfinement transition in weakly-
  coupled $\mathcal N=4$ super Yang-Mills is abrupt (not smooth), extending Hawking-Page (1983),
  Sundborg (1999), and Aharony-Marsano-Minwalla-Papadodimas-Van Raamsdonk's 2003 setup — preprint
  at hexagonmath.org/2611.00175v1, independently cross-checked twice by different agents/methods
  and once by an outside physicist using Claude, no formal Lean check reported; (b) proves an
  exact optimal ceiling $M_1\le c/\Lambda$ with $\Lambda\approx9.1266$ on the lightest black-hole
  mass in the (spin-free) modular bootstrap for 3D gravity (method due to Hellerman 2009, prior
  numerics from Hellerman-Hartman-Mazáč-Rastelli) — preprint at hexagonmath.org/2611.00174v1,
  Lean-formalized in September per the post, and "a physicist checked every main result"; this
  part reportedly reuses the strategy of an already-tracked OpenAI sphere-packing proof. Axis 2
  (math-ph/hep-th, holography and quantum gravity) + axis-5 AI-watch. Post opened directly via
  `WebFetch` this session; corroborated on the same day by a 2026-11-17 Hacker News front-page
  story (intake only).
- 2026-11-18 (v1) — Alexander Sherman, "Semi-exact functors and the conjecture of Coulembier and
  Flake" — https://arxiv.org/abs/2611.24471 — PARTIAL: proves only a "weak form" of the
  conjecture (per the paper's own wording) for symmetric tensor categories; the full conjecture
  (agreement of the new support theory with the Balmer spectrum) stays open. Axis 1. Abstract +
  author verified via direct arXiv page fetch this session.
- 2026-10-09 (v1), revised 2026-11-18 (v2; CAPTURE-LEAK CATCH surfaced via the revision) — Lukas
  Brantner, "The Tate Conjecture for Ordinary Calabi-Yau Threefolds" —
  https://arxiv.org/abs/2610.13939 — PARTIAL: proves the integral geometric Tate conjecture only
  for ORDINARY Calabi-Yau threefolds over finite fields (plus divisor classes on certain ordinary
  CY varieties), a restricted case of the general (still-open) Tate conjecture for CY threefolds.
  Axis 1. Abstract + author verified via direct arXiv page fetch this session.
- 2026-02-16 (v1), revised 2026-11-18 (v2; CAPTURE-LEAK CATCH, ~9 months old, surfaced via the
  revision) — Nikola Adžaga, Tomislav Gužvić, "Completing the classification of torsion over
  sextic fields for elliptic curves defined over $\mathbb Q$" — https://arxiv.org/abs/2602.14718
  — completes a specific classification program (the last open case, $C_3\oplus C_{18}$, shown
  not to occur) rather than resolving a named conjecture — below the landmark bar but a genuine,
  definitive result. Axis 1. Abstract + authors verified via direct arXiv page fetch this
  session.
- 2026-11-18 (v1) — C. L. Liu, "No-Go Theorems for Ordered Universal Entanglement Purification" —
  https://arxiv.org/abs/2611.24603 — a new no-go result for fidelity-ordered universal $n$-to-1
  entanglement-purification protocols in quantum networks — a new theorem, not a named-conjecture
  resolution. Axis 4. Abstract + author verified via direct arXiv page fetch this session.
- 2024-06-28 (v1), revised 2026-11-18 (v4; CAPTURE-LEAK CATCH, ~2.3 YEARS old, surfaced via the
  revision) — Valentijn Karemaker, Chia-Fu Yu, "Supersingular Ekedahl-Oort strata and Oort's
  conjecture" — https://arxiv.org/abs/2406.19748 — PARTIAL: confirms Oort's conjecture only for
  even $g$ with $p\ge5$, and separately for $g=4$, $p>2$ — general case remains open. Axis 1.
  Abstract + authors verified via direct arXiv page fetch this session. Flag for the weekly: a
  2.3-year-old paper surfacing only now via a v4 revision is a severe capture-leak case — worth
  checking whether the v1-v3 history (2024-2025) contains anything else this ledger never had a
  chance to see (this ledger itself only started 2026-07-02, so v1-v3 predate the radar entirely —
  likely a non-issue, but the pattern (several multi-month/multi-year-old revision-triggered
  catches today: this item, the sextic-torsion item above, Rump's Retraction Conjecture and the
  Goemans-analysis paper among today's new seeds/evidence) suggests the "replace"/revision stream
  is a real, under-exploited capture channel — consider whether `radar-source-sweep` should
  explicitly check arXiv's `announce_type:replace` entries, not just `:new`, each rotation).
- 2026-11-18 (v1) — Jean-Marie Morvan, "On a conjecture of Elie Cartan concerning the Gauss
  equation of a flat submanifold" — https://arxiv.org/abs/2611.24415 — MIXED: for flat symmetric
  bilinear forms on $\mathbb R^n$ with values in $\mathbb R^p$, Cartan's 1919/1920 results
  "either can be extended to this setting or fail," depending on $n,p$ — not a clean resolution
  either way. Axis 1. Abstract + author verified via direct arXiv page fetch this session.
- 2026-11-17 (v1) — Unknown authors, "Periodicity of Entire Solutions of $ff''=H^2$" —
  https://arxiv.org/abs/2611.23511 — PARTIAL: proves Yang's conjecture (periodic $ff^{(k)}$
  implies $f$ periodic) only for the $k=2$ case with $H$ itself periodic, not the general
  conjecture. Axis 1 (math.CV Amendment J full-abstract pass, continuing the rotation). Abstract
  verified via direct arXiv page fetch this session.
- 2026-10-27 (published) — "Proof of hiding conjecture in Gaussian boson sampling," Quantum 10,
  2248 (2026) — https://quantum-journal.org/papers/q-2026-10-27-2248/ — PARTIAL: proves the GBS
  "hiding conjecture" only for input states with all modes squeezed (an experimentally-realized
  special case), not the full conjecture. Axis 4, peer-reviewed. Abstract opened directly via
  `curl` this session.
- 2026-11-18 (vals.ai blog post) — "GPT-6.2 Astra Formalizes Smoktunowicz's Gap Theorem" —
  https://vals.ai/blogs/smoktunowicz-gap-theorem — a Lean formalization (94 minutes, OpenAI's
  GPT-6.2 Astra, Vals AI's Autoform-Hard benchmark) of an ALREADY-PUBLISHED 2006 theorem of Agata
  Smoktunowicz on Gelfand-Kirillov dimension gaps in noncommutative algebra — a benchmark
  demonstration, not new mathematics; no independent outside review. Axis 5 AI-watch. Opened
  directly via `WebFetch` this session.
- 2026-11-18 (unverified — Not Even Wrong, Peter Woit) — "Getting Access" —
  https://www.math.columbia.edu/~woit/wordpress/?feed=rss2 (post dated 2026-11-18) — reports a
  secret "shepherd" theorist group (formed at an invitation-only OpenAI-organized KITP workshop)
  getting preferred compute/model access from OpenAI/Anthropic/Google DeepMind to work on
  Yang-Mills/QCD/"Standard Model completion" proofs given to them, and that some KITP panels were
  "academics only" over fear of idea theft by lab-connected attendees. A governance/sociology
  development on the AI-watch lane (axis 5), not a mathematical result — no primary artifact to
  evidence. Opened directly via `curl` this session. Chase for any named individual or institution
  going on record.
- 2026-11-15 (unverified, primary not locatable this session) — Sabine Hossenfelder,
  "A Big Problem Has Appeared in Physics" (video post) —
  https://backreaction.blogspot.com/2026/11/a-big-problem-has-appeared-in-physics.html — flags a
  new "experiment against experiment" particle-physics anomaly/discrepancy (two measurements of
  the same quantity disagreeing); the post's text/summary names neither experiment nor quantity
  (details are in the linked video only, not transcribed). Axis 3. Chase next session via the
  video transcript or a dedicated search once the specific experiments are identifiable.
- 2026-11-15, UPDATED 2026-11-20 (still unverified, STILL no paper located — MathHelm forum
  thread, opened in full this session) — Mark Lewko, "The sharp Kakeya maximal inequality in all
  dimensions" — https://mathhelm.org/t/385/the-sharp-kakeya-maximal-inequality-in-all-dimensions —
  a credentialed harmonic analyst reports using ChatGPT, building on OpenAI's October-25 local-
  smoothing manuscript (= result-family #079 on the OpenAI mass-disclosure trend above), to derive
  the sharp Kakeya maximal inequality $\|K_\delta f\|_{L^n(S^{n-1})}\lesssim_n(\log\tfrac2\delta)
  ^{(n-1)/n}\|f\|_{L^n}$ in EVERY dimension $n\ge2$, with a weighted-tube corollary giving the
  matching Kakeya-set volume lower bound; states the two upper estimates are Lean-formalized in
  the (unpublished) repository, that the construction has been "submitted to Palomar for review"
  (the Lean-verified-mathematics registry tracked via icarm.io above), but that he has NOT
  formalized the matching sharpness construction (credited to Fernández-Delgado and de la Salle).
  Thread also shows a live exchange with Ruixiang Zhang (UC Berkeley, a genuine Kakeya/restriction
  specialist) probing the proof's structure — a real expert engaging with the claim, though not
  yet endorsing it. STILL no arXiv/preprint primary exists for this specific claim (unlike the
  companion Temur paper on the OpenAI mass-disclosure trend, which is a distinct, narrower
  consequence of the same Oct-25 manuscript and IS on arXiv). If true, a sharp ALL-DIMENSIONS
  Kakeya maximal inequality would be an extraordinary extension of Wang-Zahl's 3D Kakeya
  resolution (already on this ledger's `study_shelf`/2026-Fields-Medal entries) and of the OpenAI
  #079 cascade itself. HIGH chase priority next session: look for an actual arXiv write-up or a
  Palomar verification record, and treat with the same unrefereed/AI-assisted-claim caution as
  this ledger's other AI-watch items pending one.
- 2026-11-18 (hexagonmath, below landmark bar, all opened/read directly via `WebFetch`/`curl` this
  session; different author groups, no submitter concentration): "An Averaged Iwasawa Approach to
  Mordell over Q" (https://hexagonmath.org/2611.00576v1) — a NEW PROOF TECHNIQUE for the Mordell
  conjecture via the Chabauty-Kim method; the conjecture itself was already resolved by Faltings
  in 1983, so this is not new territory, just an alternate proof route. "A Universal
  Square-Root-of-Six Bound for Kissing Numbers" (https://hexagonmath.org/2611.00586v1) — proves
  $\sqrt6$ is the sharp constant for the classical spherical-cap-style asymptotic kissing-number
  bound (not a resolution of the kissing-number problem itself, which stays open in most
  dimensions); states a Lean 4/Mathlib certificate is registered in "Palomar." "Cluster monomials
  and finite type" (https://hexagonmath.org/2611.00589v1) — an iff characterization of finite-type
  cluster algebras via their cluster monomials forming a basis; a self-contained structural
  theorem, no named conjecture cited. "Convex-body volume counterexamples to hyperplane
  equipartition" (https://hexagonmath.org/2611.00588v1) — constructs convex-body counterexamples
  to volume-equipartition by affine hyperplanes for $d\ge4$; names no specific prior conjecture by
  author. "An upper bound 0.4893562 for the upper density of the integers p+2^k"
  (https://hexagonmath.org/2611.00570v1) — a record-chasing incremental improvement on a known
  sequence of density bounds (Habsieger-Roblot, Chen-Dai-Li, Patankar, et al.), not a named
  conjecture.
- 2026-11-18 — Daoqiang Liu, "Spectral Geroch conjecture and noncompact area enlargeable
  summands" — https://arxiv.org/abs/2608.24853 (v2, resurfaced today) — proves spectral-constant
  inequalities and an iff characterization for area-enlargeable connect sums (both summands
  possibly noncompact); does not explicitly state a full resolution of "the spectral Geroch
  conjecture" by name — below bar pending a clearer resolution statement. Axis 1. Abstract
  verified via direct arXiv abstract-page fetch this session.
- 2026-11-18 — "A no-go theorem for closed timelike curves in globally null-foliated
  spacetimes" — https://arxiv.org/abs/2610.33706 — a new no-go theorem (gr-qc/math-ph), not a
  named-conjecture resolution — below bar. Abstract verified via direct arXiv abstract-page
  fetch this session.
- 2026-11-18 — Chi Hoi Yip, "A resolution of the Erdős similarity problem in the large" —
  https://arxiv.org/abs/2611.14056 (v2) — PARTIAL: resolves the Erdős similarity problem only
  "in the large" (a strong density/asymptotic form), not the full open problem. Axis 1. Abstract
  verified via direct arXiv abstract-page fetch this session.
- 2026-11-18 — hexagonmath.org batch, below-landmark-bar items (all opened/read this session,
  none independently assessed for correctness): "A self-contained proof of the exponent
  threshold 0.4875754036 for worst-case Subset Sum" (https://hexagonmath.org/2611.00558v1,
  removes a prior conditionality from an algorithmic running-time bound — a technical
  achievement, not a named-conjecture resolution); "Sun's supercongruence for two Apéry-like
  binomial sums" (https://hexagonmath.org/2611.00550v1, companion to today's Sun's-Conjecture-3.7
  seed trend, no explicit numbered-conjecture attribution found this session); "Svinin's
  Conjectures 5.2, 5.3 and 3.1 ... for sequences with all entries nonzero"
  (https://hexagonmath.org/2611.00567v1, PARTIAL — restricted to the nonzero-coordinate domain;
  fails in general); "A Full-Sequence Quantitative Gap Between the Chromatic and Cochromatic
  Numbers of a Random Graph" (https://hexagonmath.org/2611.00562v1, extends Heckel's partial
  answer to the Erdős–Gimbel conjecture; full-resolution status unclear from the abstract alone,
  chase next session); "Obligatory triple systems: atoms, spectra and decompositions"
  (https://hexagonmath.org/2611.00563v1, structural description for Erdős Problem 593, not a
  yes/no resolution).
- 2026-11-18 (unverified, primary not independently opened this session — science.org 403'd,
  no PMC mirror located) — Science Advances RSS, "Discovery of a likely supermassive neutron
  star in a remarkably wide binary" (DOI 10.1126/sciadv.aeg3307, Vol 12 Iss 46, Nov 2026) — a
  possible axis-3 first-of-kind detection (an unusually massive neutron star); chase next
  session via a PMC mirror or the underlying arXiv preprint.
- 2026-11-13 — Kashyap, Kaveh, Manon, Tsvelikhovskiy, "A Helly theorem for the Bruhat-Tits
  building" — https://arxiv.org/abs/2611.17844 — proves a Radon/Helly-type theorem for
  $\mathcal O$-lattices (equivalently, simplices in the Bruhat-Tits building of $\mathrm{GL}(m)$):
  a finite family lies in a common apartment iff every subfamily of size $\le m+1$ does. A new
  theorem, not a resolved open conjecture — below the landmark bar. Axis 1 (arithmetic geometry).
  Abstract verified via direct arXiv `/abs/` fetch this session.
- 2026-11-16 — Chen, Chong, Wang, "Non-tempered GGP conjecture for classical groups: the Bessel
  case" — https://arxiv.org/abs/2611.20494 — PARTIAL: proves relevance of two A-parameters is
  sufficient (and, for co-tempered A-parameters, necessary) for existence/uniqueness of a Bessel
  period in Gan–Gross–Prasad's non-tempered conjecture, but gives counterexamples to necessity in
  the fully general case. Below bar (partial — closes the co-tempered case, leaves the general
  case genuinely open with counterexamples). Axis 1. Abstract verified via direct arXiv `/abs/`
  fetch this session.
- 2026-11-16 — Chen, Liu, Ratz, Stewart, "Lean-Verified No-Go Theorems for $R$-Symmetries and
  Modular Symmetries in 4D GUTs" — https://arxiv.org/abs/2611.20386 — axis-2/5 crossover: Lean 4
  formalization of the existing no-go theorem restricting $R$-symmetries in SUSY SU(5) GUTs;
  identifies and closes a gap in the published argument's general case, and discusses implications
  for modular-symmetry GUT models. A formalization + gap-fix of an established theorem, not a new
  open-conjecture resolution — below the landmark bar but a genuine axis-5 formalization artifact.
  Abstract verified via direct arXiv `/abs/` fetch this session.
- 2026-11-13 — Johansson, Jensen, Nielsen, Adams, Borge (FRIB), "Resolving the isospin-mixing
  anomaly in $^{26}$Si from $^{26}$P $\beta$-decay" — https://arxiv.org/abs/2611.18015 — a new
  high-resolution FRIB measurement of $^{26}$P $\beta$-delayed charged-particle decay revisiting a
  prior "record-high isospin mixing matrix element" claim in $^{26}$Si. Axis 3 (nuclear
  experiment); below bar (a specific-anomaly refinement, not a field-level landmark). Abstract
  verified via direct arXiv `/abs/` fetch this session.
- 2026-11-13 — Yin, Liang, Sun, Yang, Pan, "EP260411a": https://arxiv.org/abs/2611.18210 — an
  ~8s extragalactic fast X-ray transient (Einstein Probe WXT) temporally coincident with short
  GRB 260411A, with pulse-width/peak-time anticorrelations versus burst duration; a specific new
  catalogued event, not yet a field-level landmark. Axis 3. Abstract verified via direct arXiv
  `/abs/` fetch this session.
- 2026-11-12 — Cineli, Ginzburg, Gurel, continuation of the Hofer–Zehnder conjecture for Reeb
  pseudo-rotations — https://arxiv.org/abs/2611.17542 — PARTIAL: bounds on alternating/prime
  closed orbits for $n\ge3$ dynamically-convex non-degenerate Reeb pseudo-rotations of
  $S^{2n-1}$; continues, does not close, the standing Hofer–Zehnder conjecture investigation.
  Axis 1 (symplectic geometry). Abstract verified via direct arXiv `/abs/` fetch this session.
- 2026-11-16 — "Pair Correlation Conjecture for the Zeros of Artin $L$-functions I" —
  https://arxiv.org/abs/2611.20347 — extends the Montgomery pair-correlation-conjecture-implies-
  simple-zeros argument (via Goldston et al.'s horizontal-multiplicity method) to Artin
  $L$-functions; a conditional/partial result (Part I of a series), not a resolution of PCC
  itself. Axis 1. Abstract verified via direct arXiv `/abs/` fetch this session.
- 2026-11-16 — "Pair correlation of $L$-zeros and Hooley's conjecture" —
  https://hexagonmath.org/2611.00509v1 — proves the CUE random-matrix prediction for Dirichlet
  $L$-function zero pair correlation unconditionally for $|\alpha|<1$ and (under GRH + the
  Hardy–Littlewood twin-primes conjecture) for $|\alpha|<2$; for $|\alpha|\ge1$ shows the CUE
  prediction is EQUIVALENT to Hooley's conjecture, not a proof of it. Conditional/equivalence
  result, below bar. Axis 1. Opened directly via hexagonmath RSS/`WebFetch` this session.
- 2026-11-17 — "Double-Pulsar Drag Bounds Dissipative Sources of Diósi–Penrose Decoherence" —
  https://hexagonmath.org/2611.00499v1 — a calculation finding that a ground-state bath (free
  linearized gravitational field) cannot produce the Diósi–Penrose decoherence rate for a static
  mass superposition; uses double-pulsar drag data as an observational bound. Axis 4 (quantum
  foundations); a null/bounding result, below the landmark bar. Opened directly via hexagonmath
  RSS/`WebFetch` this session.
- 2026-11-13 (W46 weekly-swept IAS sweep; UNVERIFIED, underlying piece not opened this session) —
  IAS news, "'Ahead of His Time': AI Helps Unlock Discoveries Hidden in Notebooks of Man Who
  Transformed Maths" — https://www.ias.edu/news — IAS's own one-line gloss (via `tvly search`,
  direct fetch 403'd/Cloudflare) says this points to a Guardian feature on AI-assisted analysis of
  (apparently) Ramanujan's notebooks; axis-5 AI-watch territory (track the mathematical RESULT if
  any, not the AI method) — the underlying Guardian article and any concrete new
  formula/result were NOT located this session. Chase next session: locate the Guardian piece and
  determine whether it names a genuinely new mathematical result or is purely a historical/outreach
  feature.
- 2025-?? (undated in the citing context; accessed 2026-11-14, W46 capture-leak sweep) — Chen, Gui,
  Li, Sun, a lattice-QCD prediction of a pseudoscalar glueball at 2395±14 MeV —
  https://arxiv.org/abs/2605.01757 — named only as "below-bar context" in the X(2370)-glueball
  trend's own evidence prose (never given its own queue line, a genuine capture leak per this
  week's mandatory sweep) — supporting lattice-QCD context for the BESIII X(2370) glueball-identity
  trend (now dormant); not independently opened this session, below-bar on its own, kept for the
  cross-reference.
- 2026-11-06 — Fermilab news, "The SBND collaboration releases first neutrino results" —
  https://news.fnal.gov/feed/ (RSS item; underlying collaboration result/paper not yet located
  this session) — Short-Baseline Near Detector first physics results, axis 3 (neutrino
  phenomenology). Below bar pending the underlying collaboration paper/arXiv preprint — chase next
  session. Opened directly via `curl` this session.
- 2026-11-06 — Qiyue Tang, hexagonmath.org — two further same-session, same-author items from the
  gap-recovery batch, below the landmark bar (routine technical, no named-conjecture resolution):
  "Supremum estimates for $\bar\partial$ on bounded convex domains in $\mathbb{C}^2$"
  (https://hexagonmath.org/2611.00121v1) and "Finite Field Grothendieck Inequality, Finite Field
  Johnson-Lindenstrauss Flattening and Finite Field Bourgain-Tzafriri Restricted Invertibility
  Problems" (https://hexagonmath.org/2611.00124v1). Noted alongside the two seeded items from the
  same author/burst (finite-field factorization, CAD disproof) per the "watch this author" note.
- 2026-11-06 — Gogokhia, Barnaföldi, "The Mass Gap Approach to QCD. III. Solution of the gluon
  confinement problem" — https://arxiv.org/abs/2611.07897 — part III of a continuing, non-AI,
  classical analytic-QCD research program claiming to resolve gluon confinement via an exact
  gluon-propagator expression and infrared-singularity resummation (axis 2, theoretical
  physics); explicitly states gluons remain massless and confinement is addressed separately
  from the mass-gap question. ADJACENT to but NOT evidence for the already-tracked
  "OpenAI's claimed proof of Yang–Mills existence..." trend (different authors, non-AI, a
  distinct classical approach, and the claim itself is confinement, not the Clay Millennium
  mass-gap problem) — cross-referenced, not merged. UNREFEREED PREPRINT — CLAIM (hype-
  skepticism rule): a "solution" to a decades-old confinement problem is PROVISIONAL until
  independent vetting. Below the landmark bar pending corroboration. Abstract/authors verified
  via `WebFetch` this session (v1 2026-11-05).
- 2026-11-06 (capture-leak, found via today's math.AG full-abstract rotation pass) — Shuhong
  Gao, "Counterexamples to the Jacobian conjecture in dimensions greater than two" —
  https://arxiv.org/abs/2608.00222 — generalizes the already-tracked "tangent-sweep" mechanism
  (originally a dim-3 counterexample, 2026-07) from plane curves to direction fields on
  hypersurfaces, yielding counterexamples in EVERY dimension above two, of arbitrarily large
  degree, claimed inequivalent to the existing dim-4+ counterexamples; identities checked in
  exact rational arithmetic. Companion item to the standing Jacobian-conjecture queue cluster
  above/below. CAPTURE-LEAK: first posted 2026-07-31, revised 2026-11-04, sat uncaptured for
  over 3 months — no swept lane's title-triage flagged it until today's full-abstract pass.
  Abstract/authors verified via `WebFetch` this session.
- 2026-11-06 (hexagonmath, unrefereed) — Borcea–Brändén generalized Lax conjecture, "The
  generalized Lax conjecture holds for mixed determinants" — https://hexagonmath.org/2611.00117v1
  — proves spectrahedral representability of the hyperbolicity cone of Borcea–Brändén mixed
  determinants (real algebraic geometry/convex optimization, axis 1), answering four of
  Borcea–Brändén's open problems negatively. UNREFEREED PREPRINT — CLAIM, same caution tier as
  arXiv. Below the landmark bar (a sub-case of the broader generalized Lax conjecture, not its
  full resolution). Title/abstract triaged via the `/rss/all` feed this session.
- 2026-11-06 (hexagonmath, unrefereed) — "The L'vov–Kaplansky conjecture for polynomials of
  degree four" — https://hexagonmath.org/2611.00119v1 — proves the L'vov–Kaplansky conjecture
  (images of multilinear polynomials on matrix algebras are vector spaces) for the degree-4
  case over algebraically closed characteristic-zero fields, extending the known degree ≤3
  cases. UNREFEREED PREPRINT — CLAIM. Below the landmark bar (one more case in a sequence, not
  the general conjecture). Title/abstract triaged via the `/rss/all` feed this session.
- 2026-11-04 — Gyivan Lopez-Campos, "On Diameter Graphs Problems: A proof of Brass's Conjecture" —
  https://arxiv.org/abs/2611.05631 — proves Brass's conjecture that at most 1 point need be
  removed from a finite $S\subset\mathbb{R}^3$ to make its diameter graph 3-colorable (discrete
  geometry, axis 1). Below the landmark bar (single author, narrower-profile named conjecture).
  Abstract + author verified via arXiv API this session.
- 2026-10-05 (capture-leak fix, found 2026-11-05 via Gil Kalai's blog) — Gábor Damásdi,
  "Geometric Realizations with Strong Self-Duality Part II: Diameter Graphs, Reuleaux Polyhedra,
  and Thrackles" — https://arxiv.org/abs/2610.06340 — full characterization of the combinatorial
  structure of diameter graphs and Reuleaux polyhedra in $\mathbb{R}^3$; confirms a converse
  conjectured by Kupitz–Martini–Perles. Companion result to the Brass's-Conjecture item above
  (same sub-area, discrete geometry/diameter graphs). Below bar. Abstract + author verified via
  arXiv API this session.
- 2026-11-04 — Rui Tan, Fanghan Xiang, "On the proof of multi-variable $n/d$-conjecture for
  hyperplane arrangements" — https://arxiv.org/abs/2611.06398 — proves Budur's multi-variable
  $n/d$-conjecture via Wu's method (algebraic geometry/singularity theory, axis 1). Below bar
  (single-paper proof of a research-level, non-ancient conjecture). Abstract + authors verified
  via arXiv API this session.
- 2026-11-04 — Marius Wesle, "A Counterexample to the Weak Gibbs and Regularity Conjectures" —
  https://arxiv.org/abs/2611.06617 — a spin-one translation-invariant nearest-neighbor system on
  the square lattice whose unique KMS state lacks the weak Gibbs/regularity properties (math-ph /
  statistical mechanics, axis 2). Below bar (single author). Abstract + author verified via arXiv
  API this session.
- 2026-11-04 — Jianxi Mao, Wenle Shi, Bao-Xuan Zhu, "Proof of two conjectures on the log-concavity
  of partition ranks and cranks" — https://arxiv.org/abs/2611.06757 — proves Ji–Zang's two
  log-concavity conjectures for partition crank/rank sequences (axis 1, combinatorics/number
  theory). Below bar (recent-vintage conjectures). Abstract + authors verified via arXiv API this
  session.
- 2026-11-03 — Olivia Aubone, José Iovino, "Infinitary real-valued logic and a refinement of the
  Kochen-Specker theorem" — https://arxiv.org/abs/2611.05656 — axiomatizes the Bell–Kochen–Specker
  theorem in real-valued $L_{\omega_1\omega}$ logic via a model-existence game, recovering
  Gleason's theorem in standard models (axis 4, quantum foundations). A refinement/new technique,
  not a resolution of an open problem. Below bar. Abstract + authors verified via arXiv API this
  session.
- 2026-11-03 — Yang Jiang, Qing-Guo Huang, "Observational Test of the Maximum-Entropy Conjecture
  for Black-Hole Mergers with GW250114" — https://arxiv.org/abs/2611.05718 — tests the proposed
  maximum-Bekenstein–Hawking-entropy selection principle for BBH merger remnants against the real
  GW250114 event (axis 3, gravitational-wave observational test). Below bar (a test, outcome not
  yet a landmark confirmation/refutation per the abstract snippet read). Abstract + authors
  verified via arXiv API this session.
- 2026-11-04 — Péter P. Pálfy, "Galois's lost proof on $PSL(2,p)$" —
  https://arxiv.org/abs/2611.06054 — reconstructs, using only methods available to Galois in his
  "testamentary letter," a proof that $PSL(2,p)$ has a subgroup of index $p$ only for $p\le11$ (a
  result otherwise known as a corollary of Gierster's 1881 enumeration). Historical/expository
  reconstruction rather than a new mathematical result; a nice item for a mathematically-literate
  reader but not landmark-tier. Below bar. Abstract + author verified via arXiv API this session.
- 2026-11-04 — Martin Bierbaumer, Matija Bucić, "Polylogarithmic bound for the Gyárfás-Sumner
  conjecture" — https://arxiv.org/abs/2611.06699 — improves the known chromatic-number bound for
  the (still-open) Gyárfás–Sumner conjecture from $|G|^{o(1)}$ to $(\log|G|)^{O(1)}$ (axis 1,
  extremal combinatorics). Progress, not resolution. Below bar. Abstract + authors verified via
  arXiv API this session.
- 2026-11-04 — Máté Róbert Kepes, Anita Kercsó-Molnár, Viczián András, "A family of symmetric
  counterexamples to the bent sum decomposition conjecture" — https://arxiv.org/abs/2611.06744 —
  infinite family of counterexamples to Tokareva's conjecture (every Boolean function of degree
  $\le n/2$ in $n$ even variables is a sum of two bent functions) for every $n=2^k\ge8$ (axis 1,
  coding theory/Boolean functions). Below bar. Abstract + authors verified via arXiv API this
  session.
- 2026-11-03 — Zhen Liu, Chuanshu Wu, "Four-colour counterexamples for monochromatic path
  partitions" — https://arxiv.org/abs/2611.06362 — pins the exact smallest number of colours (4)
  for which Gyárfás's 1989 monochromatic-path-partition conjecture fails, following Li–Wang's
  disproof for "sufficiently large" $r$ (axis 1, Ramsey-type combinatorics). Below bar. Abstract +
  authors verified via arXiv API this session.
- 2026-11-04 — Shulang Peng, Jun Tao, Mian Zhu, Yi-Fu Cai, "A Geometric No-Go Theorem for Regular
  Black Holes in Scalar-Tensor Theories" — https://arxiv.org/abs/2611.06460 — shows scalar-tensor
  theories that stabilize non-singular bounces/wormholes cannot also stabilize static, spherically
  symmetric regular black holes with a two-horizon structure (axis 2/3, gravity). Below bar.
  Abstract + authors verified via arXiv API this session.
- 2026-11-04 (hexagonmath, unrefereed) — "Fully ordinary subfamilies and the Fontaine-Mazur
  conjecture in the residually reducible mixed case" (https://hexagonmath.org/2611.00096v1) and
  "On the Fontaine-Mazur conjecture for $2$-adic representations" (https://hexagonmath.org/2611.00067v1)
  — two partial-case results on the Fontaine–Mazur conjecture (Galois representations/number
  theory, axis 1); hexagonmath is an unrefereed arXiv-style venue, treat with the same caution as
  an arXiv preprint. Below bar (partial cases). Titles/abstracts triaged via the `/rss/all` feed
  this session; not independently cross-checked against arXiv.
- 2026-11-03 (hexagonmath, unrefereed) — "Serre modularity over real quadratic fields" —
  https://hexagonmath.org/2611.00071v1 — extension of Serre's modularity conjecture (already
  resolved over $\mathbb{Q}$ by Khare–Wintenberger) to real quadratic fields. Below bar. Title/
  abstract triaged via the feed this session.
- 2026-11-03 (hexagonmath, unrefereed) — "Computer-assisted bounds 0.556921 <= p_c <= 0.6463 for
  site percolation on the square lattice" — https://hexagonmath.org/2611.00065v1 — rigorous
  computer-assisted bounds on the still-unknown exact site-percolation threshold (statistical
  mechanics, axis 2). Below bar. Title/abstract triaged via the feed this session.
- 2026-11-05 (exploration slot, off-axis rotation: cs.CC) — Karthik Sheshadri, "The determinantal
  complexity of the 4*4 permanent is 15" — https://arxiv.org/abs/2611.06658 — first known EXACT
  value of the determinantal complexity of the $n=4$ permanent (previously only $n=3$ was known
  exactly; the general quadratic bound gives only 8, best prior lower bound was 10), via Grenet's
  construction (upper bound, optimal at $n=3,4$) and a normal-form case analysis (lower bound), all
  certificates public. SIGNIFICANT, OFF-AXIS: computational/algebraic complexity theory (Valiant's
  model) is adjacent to but outside this radar's core math/physics scope (closer to the sibling
  AI/CS radars' beat) — queued rather than seeded per the off-axis significance rule. Abstract +
  author verified via arXiv API this session.
- 2026-11-05 (community pulse, DESI blog, opened directly this session) — "DESI Weighs in on the
  Milky Way's Mass," Joan Najita (NOIRLab) — https://www.desi.lbl.gov/ (same-day post, 2026-11-05)
  — a DESI Milky Way Survey measurement of the Galaxy's mass. Below bar (single press blog post,
  no DOI/arXiv id located this session — chase next session). Opened directly via `WebFetch`.
- 2026-11-04 (community pulse, Simons Foundation feed, opened directly this session) — Shyam
  Menon, Aaron Smith, "A Cosmic 'Leaf Blower'" (Astrophysical Journal, DOI 10.3847/1538-4357/aeaed6)
  — simulation-based result: Lyman-alpha radiation pressure can expel low-density gas/dust from
  early galaxies, making them appear brighter (axis 3, cosmology/ISM). Peer-reviewed journal
  (primary), below bar (single simulation study). Opened directly via `WebFetch`.
- 2026-10-28 (community pulse, Sabine Hossenfelder's blog, opened directly this session; RESOLVES
  the "LHC extra dimension claim remains unlocated" open item carried in the 2026-11-04 report) —
  "Large Hadron Collider Sees Extra Dimension, Physicists Claim" —
  https://backreaction.blogspot.com/2026/10/large-hadron-collider-sees-extra.html — Hossenfelder
  reports (video-based post, full detail not in the text) that two unnamed physicists in France
  claim LHC data shows heavy particles implying an extra spatial dimension, and that "there are
  some problems with their story." UNVERIFIED — no underlying preprint/paper located this session
  despite a targeted `WebSearch` (no author names, collaboration, or arXiv id found); marked
  unverified pending the primary artifact. Chase next session: the French physicists' own paper.
- 2026-11-04/2026-11-05 (axiommath.ai, AI-watch-lane, opened directly this session) — "The Stacks
  Project, formalized in Lean" — https://stacks.axiommath.ai/ — a new Lean/Mathlib formalization
  project translating the tagged results of the Stacks Project (the standard algebraic-geometry
  reference) into machine-checked Lean code, with a two-tier human-reviewed/AI-written
  contribution workflow. Axis 5 (formalized mathematics). No coverage/progress figures were
  loaded at the time this session opened the page (counters still placeholders) — re-check
  coverage next session. Below bar (a new formalization effort, not yet a specific theorem
  milestone). Opened directly via `WebFetch`.
- 2026-11-03 — Felix Gotti, Omar Graia, Neil Panse, "The Bi-LF Positive Conjecture Holds" —
  https://arxiv.org/abs/2610.40688 — resolves a semidomain-theory conjecture (bi-length-
  factoriality ⟺ bi-factoriality); recent-vintage conjecture, below the landmark bar. Abstract +
  authors verified via arXiv abstract page this session.
- PROMOTED 2026-11-17 (reconciliation under the W46-ratified fame/recency-blind seed bar — see
  `routines/daily.md` §3): the two Dave Goel items formerly queued here on 2026-11-03 ("The
  Hibi–Li (2016) conjecture is fully resolved," arXiv:2610.40703; "The Cranston–Li–Su–Wang–Xu
  (2026) conjecture is true," arXiv:2610.40863) were held below-bar under the OLD
  fame/recency-sensitive standard ("recent-vintage conjecture," "same-year conjecture-and-
  resolution") that the W46 ratification explicitly superseded. Both are full resolutions of
  genuinely named conjectures and now seed — see the new "Full resolution of the Hibi–Li (2016)
  conjecture" and "Proof of the Cranston–Li–Su–Wang–Xu (2026) nowhere-zero-flow reconfiguration
  conjecture" trends above. Cleared from this queue.
- 2026-11-03 — Samuel J. Ferguson, Joshua Iosevich, "Tiling without a subspace complement: a sharp
  counterexample in dimension nine over the field with two elements" —
  https://arxiv.org/abs/2610.42005 — completes the classification of when an $\mathbb F_2^d$ tile
  has a linear-subspace tiling complement (true iff $d\le8$); NOT a counterexample to Fuglede's
  conjecture (explicitly noted in the abstract). Abstract + authors verified this session.
- 2026-11-03 — "Haiman's conjecture for n ≤ 10: Kazhdan–Lusztig positivity of monomial immanants" —
  https://arxiv.org/abs/2610.41555 — extends Haiman's own computer verification from $n\le7$ to
  $n\le10$ via an exact large-scale computation; a stronger computer check, not a general proof.
  Abstract verified this session.
- 2026-11-03 — "A conjecture on Galois groups and large fields" — https://arxiv.org/abs/2610.41843
  — Will Johnson PROPOSES a new conjecture (with partial supporting evidence), not a resolution;
  watch item only, logged for completeness. Abstract + author verified this session.
- 2026-11-03 — Jonah Kudler-Flam, "Proof of the entropic $c$-theorem" —
  https://arxiv.org/abs/2610.40874 — a new proof of Zamolodchikov's c-theorem in 2D QFT via mutual
  information between spacelike-separated wedges (relative entropy), following Casini–Huerta;
  notable technique, not a new conjecture resolution — also added to `study_shelf` below. Abstract
  + author verified this session.
- 2026-11-03 (hexagonmath.org) — "A Bound Helium Dianion Does Not Exist" —
  https://hexagonmath.org/2611.00041 — proves no bound 4-electron helium ion exists (extends
  Lieb's 1984 bound via a weighted identity); atomic-physics/math-physics-interface result,
  below the landmark bar. Unrefereed preprint — claim. Description meta verified this session.
- 2026-11-03 (hexagonmath.org) — "Linear independence of even Dirichlet beta values" —
  https://hexagonmath.org/2611.00044 — asymptotic lower bound $\dim_{\mathbb Q}\mathrm{span}_{\mathbb
  Q}\{\beta(2),\ldots,\beta(s)\}\ge0.21\sqrt{s/\log s}$, in the Rivoal-style odd/even-zeta-values
  irrationality tradition. Unrefereed preprint — claim. Description meta verified this session.
- 2026-11-03 (hexagonmath.org) — "Projected stated $(SL_n)$-skein algebras and the Huang–Wang
  conjectures" — https://hexagonmath.org/2611.00013 — proves two named conjectures of Huang and
  Wang on skein algebras equaling their quantum cluster algebras; technical/recent-vintage,
  below the landmark bar. Unrefereed preprint — claim. Description meta verified this session.
- 2026-11-03 (AxiomMath, via `axiommath.ai/research/publications` index, resolving the 6
  teaser-post backlog flagged 2026-11-02) — seven AI-assisted (AxiomProver-verified), Ken-Ono-
  co-authored results, each below the landmark bar (technical number-theory/combinatorics,
  AI-watch-lane, unrefereed preprint — claim): Colin Defant & Ken Ono, "Proof of the Lyons–White
  conjecture" — https://arxiv.org/abs/2608.27708 ("Faster Is Not Nearer"); Evan Chen, Michal
  Mogielnicki & Ken Ono, "Record compositions of alternating permutations and noncommutative
  symmetric functions" — https://arxiv.org/abs/2607.12873 ("The Purpose of the Object"); Simon
  Mahns, Ken Ono & Jujian Zhang, "A problem of Andrews and Dhar on partitions" —
  https://arxiv.org/abs/2606.05117 ("The Address Before the Room"); "Ramanujan's tau function is
  almost never prime" — https://arxiv.org/abs/2603.29970 ("Infinitely Rare"); Rekha Biswal, Ken
  Ono & Jujian Zhang, "Chebyshev quotients, Demazure multiplicities, and Dyck-path models" —
  https://arxiv.org/abs/2604.25246 ("The Figure and the Remainder"); a lattice-triangle
  classification result — https://arxiv.org/abs/2603.23928 ("The Reveal"); Claudia Alfes, Ken Ono
  & Ashvin Swaminathan, "Beyond Mock Modularity: Elliptic Corrections for Higher Dyson Ranks" —
  https://arxiv.org/abs/2607.13159 ("Cut to the Same Measure"). Each post's "Paper and code"
  section opened directly via `tvly extract` this session; GitHub repos under github.com/AxiomMath
  not independently opened (companion-org GitHub access still 403s this session, standing since
  10-28).
- 2026-10-30 (v1; found today via today's math category-rotation title-triage, cross-ref) —
  José Edson Sampaio, "The metric Zariski multiplicity conjecture in dimension 4" —
  https://arxiv.org/abs/2610.41954 — proves the METRIC Zariski multiplicity conjecture TRUE in
  dimension 4, explicitly distinct from (and responding to) OpenAI's own announced counterexample
  to the (non-metric) Zariski multiplicity conjecture in dimension 4. Abstract + author verified
  via arXiv API this session. Cross-reference: OpenAI mass-disclosure trend (cap full, routed here
  per capture discipline rather than that trend's notes).
- 2026-10-30 (v1; found today) — Juliette Bruce, "A Tropical Viewpoint on the Nagata–Biran–Szemberg
  Conjecture" — https://arxiv.org/abs/2610.41931 — gives an independent tropical-geometry
  perspective on OpenAI's announced arguments for Nagata's conjecture and the Nagata–Biran–Szemberg
  conjecture (Nagata's conjecture: open since 1959). Abstract + author verified via arXiv API this
  session. Cross-reference: OpenAI mass-disclosure trend (cap full, same Nagata-conjecture
  sub-theme as the already-evidenced Tevelev exposition).
- 2026-10-30 (v1) — Junran Yu, Gexin Yu, "A Counterexample to the Alon-Krivelevich Conjecture and a
  New Lower Bound for Choosability of Bipartite Graphs" — https://arxiv.org/abs/2610.42094 —
  extremal graph theory (axis 1, math.CO). Abstract + authors verified via arXiv API this session.
  Specialized sub-field — queued.
- 2026-10-30 (v1) — Julius A. Zeiss, "Hedetniemi's conjecture for Shannon OR-capacity:
  counterexamples and asymptotic separation" — https://arxiv.org/abs/2610.41977 — disproves the
  Shannon-OR-capacity analogue of Hedetniemi's conjecture (the ORIGINAL graph-coloring Hedetniemi
  conjecture was already disproved by Shitov 2019; this is a distinct analogue). Abstract + author
  verified via arXiv API this session. Queued.
- 2026-10-30 (v1) — Chi-Heng Lo, "On the generic case of Jiang's conjecture" —
  https://arxiv.org/abs/2610.41765 — $p$-adic representation theory (axis 1, math.RT): proves
  Jiang's conjecture (Aubert–Zelevinsky involution triviality) for the generic case of a general
  quasi-split group, under assumptions on the conjectural local Langlands correspondence. Abstract
  + author verified via arXiv API this session. Partial/conditional — queued.
- 2026-10-30 (v1) — Xuli Qi, Xin Tian, Gregory Gutin, "Hilton-Zhao vertex-splitting conjecture for
  triangle-free graphs" — https://arxiv.org/abs/2610.41984 — confirms a revised Hilton-Zhao
  conjecture for triangle-free base graphs (excluding a known Wagner-graph exception). Abstract +
  authors verified via arXiv API this session. Specialized case — queued.
- 2026-10-30 (v1) — Lars Andersson, Mattias Dahl, Gustav Nilsson, "On the Geroch conjecture for
  toric gravitational instantons" — https://arxiv.org/abs/2610.41875 — mathematical general
  relativity (axis 2, gr-qc/math.DG): a solitonic-form result for Geroch's conjecture restricted to
  toric gravitational instantons, building on Hauser–Ernst and Belinski–Zakharov. Abstract +
  authors verified via arXiv API this session. Case-specific — queued.
- 2026-10-30 (v1) — Florian Naef, Thomas Willwacher, "An odd version of the Grothendieck–Teichmüller
  Lie algebra and the odd Deligne–Drinfeld conjecture" — https://arxiv.org/abs/2610.41766 — defines
  an odd analogue of a classical conjecture and proves it within the same paper (self-posed-and-
  solved, not a longstanding independently-posed conjecture). Abstract + authors verified via arXiv
  API this session. Queued.
- 2026-10-30 (v1) — Lorenzo Pettinari, "A Finite-Range, Translation-Invariant Counterexample to Weak
  Gibbsianity" — https://arxiv.org/abs/2610.41871 — statistical mechanics (axis 2, math-ph):
  constructs a counterexample to Weak Gibbsianity for quantum spin systems on $\mathbb{Z}^2$.
  Abstract + author verified via arXiv API this session. Specialized — queued.
- 2026-10-30 (v1) — Ian P. McCulloch, Jesse J. Osborne, "Resolving the spinon hierarchy of the
  Heisenberg antiferromagnet" — https://arxiv.org/abs/2610.42127 — condensed matter theory (axis 3):
  resolves the zero-temperature dynamical structure factor through six spinons in the thermodynamic
  limit, reaching ~99% of the integrated intensity. Abstract + authors verified via arXiv API this
  session. Solid technical result, not landmark-tier — queued.
- 2026-10-30 (found via today's Fermilab news feed, primary opened directly) — SBND Collaboration,
  "Measurements of transverse kinematic imbalance in muon neutrino charged-current interactions on
  argon..." — https://arxiv.org/abs/2610.39042 — the FIRST neutrino-argon cross-section measurement
  from the Short-Baseline Near Detector at Fermilab (feeds into DUNE); a methodology/calibration
  milestone, not a discovery/anomaly. Fermilab news page + arXiv abstract both opened this session.
  Queued (first-of-kind for the detector, but an interaction-modeling result, not landmark-tier).
- 2026-10-28 (Quantum journal, opened directly) — "A Counterexample to the Optimality Conjecture in
  Convex Quantum Channel Optimization" — https://doi.org/10.22331/q-2026-10-28-2253 — disproves the
  trace-distance optimal-state-transformation optimality conjecture of Coutts et al. (Quantum 5,
  448, 2021). Abstract opened via the journal's own RSS feed this session. Axis 4 — queued.
- 2026-10-27 (Quantum journal, opened directly) — "Proof of hiding conjecture in Gaussian boson
  sampling" — https://doi.org/10.22331/q-2026-10-27-2248 — proves the "hiding conjecture" underlying
  the classical-hardness argument for Gaussian boson sampling, a quantum-computational-advantage
  protocol. Abstract opened via the journal's own RSS feed this session. Axis 4 — queued.
- 2026-10-29 (v1; hexagonmath.org `/rss/all`, found via today's large batch sweep) — "Every real
  primitive Dirichlet L-function has de Bruijn–Newman constant at most 9/32: a kernel-checked proof
  in Lean 4" — https://hexagonmath.org/2610.00714 — a Lean-kernel-checked generalization of the
  de Bruijn–Newman-constant bound (which relates to RH) to all real primitive Dirichlet characters;
  the page's own text states "the mathematics is not new, and we say exactly whose it is" —
  suggesting this is a FORMALIZATION of existing human mathematics rather than a new result.
  Abstract opened via `curl` this session; no author byline resolved. Cross-reference: axis-5
  formalization watch + the quasi-Riemann-Hypothesis trend family (related constant, distinct
  claim) — queued, not merged into either.
- 2026-11-02 (v1; hexagonmath.org, same batch) — "Positive polytopes and the full Fock–Goncharov
  conjecture" — https://hexagonmath.org/2611.00015 — proves the origin-interior form of the
  Gross–Hacking–Keel–Kontsevich polytope criterion for full Fock–Goncharov positivity of a
  principal-coefficient cluster variety (a criterion result, not a full resolution of the parent
  conjecture in general). Abstract opened via `curl` this session; no author byline resolved. Axis
  1 — queued.
- 2026-11-02 (v1; hexagonmath.org, same batch) — "Claw-free perfect graphs are chromatic-choosable"
  — https://hexagonmath.org/2610.00713 — proves $\mathrm{ch}(G)=\chi(G)=\omega(G)$ for every
  claw-free perfect graph, with a precoloring-extension strengthening. Abstract opened via `curl`
  this session; no author byline resolved. Axis 1 — queued.
- 2026-10-30 (found via today's Perimeter Institute news sweep — `tvly extract`, HEALED this
  session after standing degraded) — "How a 'tropical' shortcut could help particle collider
  experiments" (Michael Borinsky) — https://perimeterinstitute.ca/news/how-tropical-shortcut-could-help-particle-collider-experiments
  — tropical-geometry methods applied to scattering-amplitude/Feynman-integral computation, the
  math↔physics interface (axis 2). Perimeter's own news page opened directly this session; the
  underlying paper not independently located. Queued.
- 2026-11-02 (v1; axiommath.ai/research/ blog index, several teaser-style posts whose underlying
  papers were NOT resolved to an arXiv id this session — the page is JS-rendered and links are not
  present in the static HTML; `tvly extract`'s markdown conversion also dropped the links) —
  flagged for next session to resolve via the org's "Selected publications" index
  (axiommath.ai/research/publications) instead: "Cut to the Same Measure" (higher Dyson systems /
  Jacobi-theta elliptic law), "The Purpose of the Object" (a combinatorial-identity paper), "The
  Address Before the Room" (a bijective-matching result), "The Figure and the Remainder" (a
  Demazure/Dyck-path multiplicity count), "The Reveal" (a density-1 lattice-triangle result),
  "Infinitely Rare" (on Ramanujan's $\tau$ function taking prime values). NOT independently opened
  — titles/one-line descriptions only, from the blog index page. Unverified.
- 2026-11-02 (v1; hexagonmath.org, same batch) — "On a Family of Counterexamples to Richard Guy's
  Mex Sequence Problem" — https://hexagonmath.org/2610.00735 — a combinatorial-game-theory
  counterexample family. Title opened via `curl` this session; abstract not independently read.
  Axis 1 — queued, low priority.
- 2026-10-22 (v1; capture-leak fix, W44 mandatory sweep) — unsigned/unidentified-author note,
  "Rigidity, flexibility, and a sign error" — https://arxiv.org/abs/2610.30976 — the first
  technical post-mortem of WHY OpenAI's withdrawn Hodge-conjecture manuscripts [OAI26a, OAI26b,
  OAI26c] failed ("we discuss the source of the error"); named in the OpenAI mass-disclosure
  trend's 2026-10-23 note as "cited here, URL is the citable primary" but never given its own
  evidence or queue line (that trend's evidence cap was already full) — a genuine capture leak,
  fixed this session. Cross-reference: OpenAI mass-disclosure trend.
- 2026-10-21 (v1; found this session via a Henri Cohen MathOverflow thread) — Robinson, "Elements
  of the Green ring related to Alperin's weight conjecture" — https://arxiv.org/abs/2610.27988 —
  modular representation theory (axis 1, math.RT): a tribute/exploratory contribution reframing
  numerical questions from Alperin's celebrated weight conjecture via projective modules and the
  Green ring — explicitly NOT a claimed resolution. Abstract + author verified via arXiv API this
  session. Context on a major open conjecture, not a resolution — queued, watch for an actual
  resolution attempt.
- 2026-08-10 (v1; paper dated 2026-08-10, surfaced via community pulse — chased same session) —
  Claude (Anthropic, unreleased research model), "More Than Two Thirds of the Zeros of the
  Riemann Zeta Function Lie on the Critical Line" —
  https://www.anthropic.com/research/riemann-zeta · paper PDF
  https://www-cdn.anthropic.com/564f962e60643842f5fcb4a17c9dbc8f608f1c37.pdf · Lean
  formalization https://github.com/anthropics/zeta-23-lean — analytic number theory (axis 1,
  math.NT) / AI-WATCH + axis 5 (formal verification): proves unconditionally that
  liminf N₀*(T,2T)/N(T,2T) ≥ 2/3 (optimised test family → 0.6725) — i.e. at least ~67.25% of
  nontrivial zeta zeros are simple and on the critical line, up from the ~41.6% state-of-the-art
  standing since prior work of Baluyot–Goldston–Suriajaya–Turnage-Butterbaugh (arXiv:2306.04799,
  2501.14545) and Bombieri (2000); also gives ≥83.6% distinct-on-line. Official Anthropic
  research page + full paper PDF opened via `tvly extract` this session (paper dated 2026-08-10).
  HEAVY HYPE-SKEPTICISM + AI-WATCH CAUTION (scope: track the RESULT, not the AI method — sibling
  AI radars' beat): off-arXiv, unrefereed, and a ~25-percentage-point jump over a record that had
  moved by fractions of a percent per decade is an extraordinary claim → PROVISIONAL until
  independent expert vetting. Vetting signal (not yet an outcome, but stronger than most AI-math
  claims on this ledger): two Anthropic in-house mathematicians (Ralph Furman, Levent Alpöge, per
  the paper's acknowledgments) studied and take responsibility for communicating the result, and
  Brian Conrey (AIM director, a leading authority on zero-density/critical-line estimates for
  ζ) and Dan Goldston (co-author of the BGST papers the proof builds on) are named as having
  "generously examined the paper on short notice" — genuinely well-matched external reviewers,
  though this is informal review, not peer review or independent replication. A companion Lean
  formalization (`zeta-23-lean`) is claimed but not independently verified this session (repo
  not opened). Watch for: an arXiv posting, a formal referee/replication outcome, and any public
  comment from Conrey/Goldston beyond the "examined" framing. Also on `study_shelf`.
  - 2026-09-03 (daily) — INDEPENDENT VETTING SIGNAL (strongest yet on this item): Youness
    Lamzouri (York University), "A new proof that more than 2/3 of the zeros of the Riemann zeta
    function are simple and on the critical line," arXiv:2609.02882 —
    https://arxiv.org/abs/2609.02882 — a fully independent, unconditional, human-authored proof
    reaching the SAME two numeric bounds (>67.25% simple-and-on-the-line, ≥83.62% distinct) as
    the Claude/Anthropic claim, via a shorter, more transparent route (a Hilbert-space inequality
    replacing Claude's finite-dimensional matrix framework, applied directly to Montgomery's
    pair-correlation theorem in the unconditional Baluyot–Goldston–Suriajaya–Turnage-Butterbaugh
    form). Lamzouri's own abstract explicitly names the Claude proof and states it "was
    subsequently verified by Alpöge and Furman" (the two in-house Anthropic mathematicians named
    in the original paper's acknowledgments) — the clearest public confirmation yet that the
    claimed bound holds, though this is a NEW independent proof of the same numbers rather than a
    line-by-line audit of Claude's original argument, and still no formal referee outcome or
    published statement from Conrey/Goldston. Abstract + author verified via arXiv API this
    session (v1 2026-09-02). Upgrades this item from "provisional, informally examined" to
    "provisional, now independently re-derived by a specialist" — track for a peer-reviewed
    outcome. Also added to `study_shelf` (see below) — the vetting event itself is the story.
  - 2026-10-17 (v1; found this session via today's math category-rotation batch) — J. Arias de
    Reyna, "Human Exposition of Claude's 2/3 Theorem on the zeros of zeta" —
    https://arxiv.org/abs/2610.24612 — a human mathematician's own detailed write-up/exposition of
    Claude's original proof (not a new independent re-derivation like Lamzouri's, but a direct
    exposition of the ORIGINAL argument's actual steps), stating it is "simpler than the previous
    ones and takes a different approach." Abstract + author verified via arXiv API this session.
    Upgrades the vetting picture further: a working number theorist has now gone through Claude's
    own argument closely enough to re-expose and simplify it, a step beyond Lamzouri's independent
    re-derivation. Still not a formal referee outcome. Also added to `study_shelf`.
  - 2026-10-21 (daily) — VETTING-STATUS CORRECTION (a genuine "gap found in review" signal, per the
    hard rule's hype-skepticism caution): the full text of Arias de Reyna's own exposition
    (2610.24612, above — HTML full text opened this session, `arxiv.org/html/2610.24612v1`) states
    plainly that the original Anthropic/Claude proof "[a]s it's written... doesn't work," calling it
    "filled with bad notations, wrong assertions and unneeded statements," and flags one bound as
    insufficient ("Their bound is of the order of N and it is not sufficient") — while judging the
    necessary fix minor ("the necessary modification deserves [no] more than a note"). This was
    present in the paper when it was first captured 2026-10-17 but not surfaced in this ledger's
    note at the time (only "simpler... different approach" was recorded) — a capture-depth miss,
    corrected now. Surfaced via a MathOverflow thread opened today, "Reliability of Anthropic's Lean
    verifications" (Henri Cohen, 2026-10-20, https://mathoverflow.net/questions/516206/) asking how a
    Lean-verified proof can contain false statements that invalidate it — a named specialist raising
    exactly this question, unanswered as of this session (intake-only; the primary full-text check
    above is the actual evidence). Net effect: the original Claude/Anthropic argument as published
    contained a real, acknowledged defect (not merely informally examined and found sound); the
    headline 2/3-bound result itself is NOT contradicted (Lamzouri's fully independent re-derivation
    reaches the same numeric bounds via a different route, and Arias de Reyna's own exposition
    presents a working proof), but "Lean verified it" no longer reads as a clean correctness signal
    for the ORIGINAL manuscript specifically. Confidence/stage unaffected (still a queue item, not a
    seed trend); flagged for continued watch — whether Anthropic itself corrects the original
    paper/repo, and whether Henri Cohen's reliability question gets an on-record answer.
  - 2026-10-23 (daily) — EXPOSITORY SURVEY + A NEW PRIORITY-DISPUTE LEAD. Caroline Turnage-
    Butterbaugh (co-author of the underlying BGST-B papers) posted a guest exposition on Terence
    Tao's blog, "Simple and critical zeros of the Riemann zeta-function"
    (https://terrytao.wordpress.com/2026/10/22/simple-and-critical-zeros-of-the-riemann-zeta-function/,
    2026-10-22, opened directly via `WebFetch` this session), surveying the full history (Levinson,
    Heath-Brown, Conrey, Pratt et al., Montgomery's conditional pair-correlation result) alongside
    this item's standing claims — a clean, named-specialist restatement of the same vetting picture
    already on file (Anthropic's announcement + in-house verification by Alpöge/Furman; Lamzouri's
    independent re-derivation), not a new correctness signal. NEW LEAD (intake-only, NOT verified
    this session): a comment on the post from Nathan Ng states Farzad Aryan proved an unconditional
    version of Montgomery's 1973 pair-correlation theorem in a 2022 Journal of Number Theory paper —
    if correct, this could bear on priority for the ≥2/3-simple-and-critical bound predating the
    2026 results tracked here. NOT independently verified this session (a blog comment, no arXiv/
    DOI opened) — flagged for next session or the weekly to chase (locate the actual 2022 JNT paper
    and assess whether it changes the priority picture for this item).
  - 2026-W43 recalibration (Nathan Ng lead CHASED): located and opened Aryan's paper directly —
    "On an extension of the Landau-Gonek formula," J. Number Theory 233 (2022) 389-404 (arXiv
    preprint 1902.05473, 2019-02-14, verified via arXiv API). PRIORITY QUESTION RESOLVED, no
    change to this item: Aryan's own abstract states the ≥2/3-simple-zeros corollary holds only
    "under a zero density hypothesis, which is weaker than the Riemann hypothesis" — i.e.
    CONDITIONAL on an unproved (if weaker-than-RH) hypothesis, not unconditional. The 2026 results
    tracked here (Claude/Anthropic, Lamzouri, the unconditional BGST-B form) are unconditional —
    Aryan's 2022 result does not predate or undercut their priority on the unconditional bound;
    Nathan Ng's blog comment (as characterized in the 2026-10-23 report) appears to overstate
    Aryan's result as unconditional. Not itself a primary for this ledger's own tracked claim
    (a different, weaker/conditional result) — not added as a new evidence/queue line.
- 2026-11-18 (RECONCILIATION — removed, promoted to a seed trend): the Long xz-/Mathieu-
  Conjecture-for-SU(2) counterexample (arXiv:2607.19012) that previously lived here was promoted
  to "Disproof and classification of the Mathieu (Mathieu–Zhao) conjecture..." this session —
  see `## Active trends`; no longer a queue item.
- 2026-09-04 (surfaced via community pulse — a Hacker-News front-page thread pointing to a
  Reddit post — chased to the primary same session; also see `study_shelf`) — Claude (Anthropic)
  with human author Justin Leder, "θ(p_c) = 0 for Bernoulli bond percolation on ℤ^d in all
  dimensions d ≥ 2, in Lean 4 / Mathlib" —
  https://github.com/anthropics/formal-math/blob/795efb86f191735c5481675763537cfb4ff37e55/percolation/README.md
  (proof-sketch PDF at the same commit,
  .../percolation/summary.pdf) — probability theory / percolation (axis 1, math.PR) / AI-WATCH +
  axis 5 (formal verification): a complete Lean 4/Mathlib formalization proving the "dying
  percolation" conjecture — that the percolation probability θ vanishes at the critical point,
  θ(p_c) = 0, for nearest-neighbour Bernoulli bond percolation on ℤ^d for EVERY d ≥ 2. The result
  was known only for d = 2 (Harris 1960, Kesten 1980) and d ≥ 11 (lace expansion, Hara–Slade 1990/
  Fitzner–van der Hofstad 2017); the intermediate cases 3 ≤ d ≤ 10 (crucially including ℤ³) were a
  famous open problem, cited in Grimmett's *Percolation* (2nd ed., pp. 14, 202–203) and as
  Conjecture 1 of Duminil-Copin's ICM 2018 problem list. The route: proves Kozma–Nitzan's
  Conjecture 3 ("near-one gluing," arXiv:2401.12397, 2024) — which Kozma–Nitzan's own Theorem 6
  shows implies θ(p_c) = 0 — via a new "additive gluing inequality" derived from a "conditioned
  slack hierarchy" of covariance inequalities; every classical input (Harris, van den Berg–
  Häggström–Kahn, the four-functions theorem, Gladkov's decision-tree Harris–Kleitman inequality,
  the Barsky–Grimmett–Newman half-space theorem, Kesten's p_c(ℤ²)=1/2) is re-proved from Mathlib,
  so the Lean statement has no hypothesis beyond `2 ≤ d`. README + proof-sketch PDF opened via
  `tvly extract` this session (repo commit 795efb86, README states the toolchain as Lean
  `v4.32.0` / Mathlib `v4.32.0`). HEAVY HYPE-SKEPTICISM + AI-WATCH CAUTION (track the RESULT and
  the formalization artifact, not the AI method — sibling AI radars' beat): the repository's own
  README states plainly "The work has not yet been refereed by anyone independent of the author;
  correctness rests on the mechanical checks recorded in AUDIT.md" — PROVISIONAL until an
  independent Lean audit or expert statement, despite the formal (machine-checked, axiom-minimal:
  only `propext`, `Classical.choice`, `Quot.sound`) nature of the proof, which is a materially
  stronger evidence class than an unrefereed prose preprint. Surfaced via Gil Kalai's blog
  ("Amazing: There is no Percolation at the Critical Probability in all Dimensions," posted
  2026-09-03, h/t Itai Benjamini) — https://gilkalai.wordpress.com/2026/09/03/amazing-there-is-no-percolation-at-the-critical-probability-in-all-dimensions-solved-by-ai-via-a-conjecture-of-gady-kozma-and-shahaf-nitzan/
  — opened via `tvly extract` this session; Kalai calls it, if verified, "a remarkable
  breakthrough." RESOLVES a standing open lead from the 2026-09-03 and 2026-09-01 daily reports
  ("Kozma-Nizan"/"Another Leaked Result" — the correct name is Kozma–Nitzan; the earlier
  Reddit-sourced spelling was a mishearing, now confirmed via Kalai's primary post). Related
  expert-commentary context (opened this session, not evidence): Fields medalist Hugo
  Duminil-Copin (percolation theory; the ICM18 problem-list author cited above) published "Care
  for a little more AI?" on 2026-08-30 (https://proofsandprompts.com/2026/08/30/care-for-a-little-more-ai/),
  predicting AI would likely resolve a famous percolation conjecture before humans do — written
  four days before this specific claim surfaced, so not a direct comment on it, but relevant
  standing context from the field's leading authority. Watch for: an independent Lean-proof audit,
  a statement from Kozma, Nitzan, or Duminil-Copin specifically on this claim, and any arXiv/
  journal write-up. Also on `study_shelf`. Source-discovery: github.com/anthropics (the
  `anthropics/formal-math` org/repo) staged below as a new AI-disclosure-lane candidate, distinct
  from the already-tracked anthropic.com/research pages.
  - 2026-10-22 (daily): PROMOTED to its own seed trend — "AI-claimed resolution of the
    percolation-criticality conjecture (Benjamini–Schramm; Claude and OpenAI, independently)" — see
    Active trends above. OpenAI independently claimed essentially the same landmark (preprints dated
    2026-09-24, disclosed 2026-10-06), and Scientific American (2026-09-30) plus a human exposition
    note (Gouéré, 2610.30063, 2026-10-21) now provide sustained multi-source engagement. This entry
    kept in place (not deleted) for its original capture detail; superseded for trend tracking.
- 2026-09-17 (blog announcement, not a result; discovered via Terence Tao's blog this session) —
  https://terrytao.wordpress.com/2026/09/16/sair-competition-lean-kernel-challenge/ — Terence Tao
  (SAIR Foundation, with Joachim Breitner, Kim Morrison, Leonardo de Moura), "SAIR competition –
  Lean Kernel Challenge" — axis 5 (computer-assisted & formalized mathematics, ecosystem/tooling):
  launches Stage 1 of a multi-stage competition to develop faster verified-computation algorithms/
  representations for the Lean 4 kernel (eight fixed problems: Fibonacci, integer partitions, the
  Mertens function, prime counting, matrix permanent, Rule 110, SHA-256, polynomial discriminant;
  deadline 2026-11-20). Blog post opened in full via `tvly extract` this session. NOT a result — a
  second axis-5 competition launch this month (after the Andrews-Curtis Conjecture Challenge,
  09-11, already queued) — queued purely as a WATCH item for future submissions, same pattern.
  - 2026-W49 recalibration (aging review): the 2026-11-20 deadline has now PASSED (15 days ago); a
    `WebSearch` chase this session found no primary results/leaderboard page, only the Lean kernel
    team's own general "Lean Kernel Arena" benchmark and a separate SAIR "Mathematics Distillation
    Challenge" Stage 2 (a different, still-running competition) — neither independently opened/
    verified as this specific challenge's outcome. Re-dated, still genuinely worth watching (a
    concluded competition's results are a plausible near-term catch): chase
    `competition.sair.foundation` directly next session for the Lean Kernel Challenge's own results
    page.
  - 2026-12-19 (weekly, W51, aging review): chased as instructed. `competition.sair.foundation`'s
    own competitions index (opened directly this session) no longer lists the Lean Kernel Challenge
    at all (only IGP24, the Modular Arithmetic Challenge, and the Equational-Theories Distillation
    Challenge Stages 1-2) — the challenge's own GitHub repo
    (`github.com/SAIRcompetition/lean-kernel-challenge`, opened directly) still describes submission/
    scoring mechanics but surfaces no winners/leaderboard results page in what was fetched. Genuinely
    inconclusive, not a confirmed "no outcome yet" — re-dated again; still worth one more chase of the
    repo's own `results/` path or a direct SAIR blog check next session before treating this as
    settled/abandoned.
  - 2026-12-21 (daily, CHASE RESOLVED) — https://terrytao.wordpress.com/2026/12/19/lean-kernel-challenge-stage-1-report/
    — Terence Tao's blog, opened directly via `curl` this session (today's community-pulse sweep):
    confirms Stage 1 of the Lean Kernel Challenge has COMPLETED, with a results report (eight
    benchmark tasks — e.g. computing a permanent, counting primes, the Mertens function — scored
    on Lean-verified computational performance against the fixed benchmark algorithms); winning
    submissions achieved up to three orders of magnitude acceleration. Stage 2 (more complex
    math/science tasks) announced as upcoming. Axis 5 WATCH item resolved — not independently
    opened on the results page itself this session (Tao's post is the primary disclosure found);
    chase the results report's own page directly next session if a specific submission merits its
    own evidence line.
- 2026-11-19 (daily, VETTING-STATUS DEVELOPMENT) — Zhen Lei, Xiao Ren, "Finite-Time Blowup for
  Navier-Stokes with Smooth Forcing, Part I" — https://arxiv.org/abs/2609.35406 — found via a new
  source this session, MathHelm (research-mathematician forum, staged in SOURCES.md): an
  independent, named Navier-Stokes researcher's own "readable and accessible" reconstruction of
  the profile-construction part of OpenAI's claimed proof, stating plainly "We regard OpenAI's
  work as a major advance on the Navier-Stokes Millennium Prize Problem" — the first substantive
  CONSTRUCTIVE (not merely critical) expert engagement with the mathematical content of this claim
  this ledger has tracked, over two months after the original announcement. This is a positive
  vetting-engagement signal, NOT independent verification or reproduction of the complete claimed
  proof (Lei/Ren's own paper covers only the profile-construction part; a "Part II" on cancellation
  of the divergence-form residual is referenced but not located this session — chase next
  session). Also added as evidence on the OpenAI mass-disclosure trend above. Abstract + authors
  verified via direct arXiv page fetch this session.
- 2026-10-21 (v1) — Yang Chen, "The Kemper–Malle conjecture and isolated linear quotient
  singularities" — https://arxiv.org/abs/2610.29849 — algebra (axis 1, math.AC/RA): proves the
  Kemper–Malle conjecture (a modular analogue of Chevalley–Shephard–Todd), reducing classification
  of isolated linear quotient singularities in positive characteristic to the classical
  Zassenhaus–Vincent–Wolf classification. Below bar. Abstract + author verified via arXiv API this
  session.
- 2026-10-21 (v1) — Mahtab Alghasi, Bertrand Guenin, Levent Tunçel, "The Local Dyadic Conjecture" —
  https://arxiv.org/abs/2610.29197 — combinatorial optimization (axis 1, math.CO/OC): a local
  version of Paul Seymour's long-standing dyadic conjecture for ideal clutters, with an important
  special case proved (not the full conjecture). Below bar. Abstract + authors verified via arXiv
  API this session.
- 2026-10-21 (v1) — Seick Kim, Hocheol Shin, "Kelly's conjectures on Condorcet winner probabilities
  for odd electorates" — https://arxiv.org/abs/2610.29904 — probability/social choice (axis 1,
  math.PR): proves two monotonicity conjectures of Kelly on Condorcet-winner probability under
  random preferences. Below bar. Abstract + authors verified via arXiv API this session.
- 2026-10-22 (v1) — el Houcein el Abdalaoui, "OpenAI partially disproves Littlewood's 1961 $L^\alpha$-
  flat theorem" — https://arxiv.org/abs/2610.30797 — harmonic analysis (axis 1/5, math.NT): an
  OpenAI-produced counterexample to Littlewood's theorem on $L^\alpha$-flat trigonometric
  polynomials, but the author's own abstract states it is "only a limited refutation, as such
  sequences fail to satisfy an implicit assumption of Littlewood's theorem" — a self-admitted
  partial result. Cross-referenced to "OpenAI's mass mathematical-results disclosure" above (same
  Oct-6 release); not added as evidence there (cap full). Below bar. Abstract + author verified via
  arXiv API this session.
- 2026-10-22 (v1) — Samuel J. Ferguson, Joshua Iosevich, "Fuglede's conjecture holds in
  $\mathbb{F}_p^d$ for $p=2,d=8$ and $p=11,d=3$" — https://arxiv.org/abs/2610.30712 — harmonic
  analysis/combinatorics (axis 1, math.CO/CA): confirms Fuglede's spectral-set conjecture (1974)
  for two specific finite-field cases, completing a dimension-eight reduction left open by
  Kadowaki. Partial (specific cases, not the general conjecture) — below bar. Abstract + authors
  verified via arXiv API this session.
- 2026-10-22 (v1) — Dániel Gábor Simon, "Conway's thrackle conjecture: a new upper bound of
  $\frac{4}{3}n$" — https://arxiv.org/abs/2610.31589 — graph drawing (axis 1, math.CO): improves
  the best known upper bound on thrackleable-graph edge count toward Conway's 1960s conjecture
  (edges ≤ vertices); not a resolution. Below bar. Abstract + author verified via arXiv API this
  session.
- 2026-10-21 (v1) — Peter Sziklai, "The linearity Conjecture" — https://arxiv.org/abs/2610.30503 —
  finite geometry (axis 1, math.CO): proves the Linearity Conjecture (every minimal blocking set in
  PG(2,q) is a linear point set over a subfield) for all cases except exponent $p^e=3,4$ — a
  near-complete resolution with two small exceptional cases outstanding, by an established finite-
  geometry researcher. Held below the seed bar pending the exceptional cases or independent
  engagement, but flagged as the strongest single item in today's batch after the two already-
  seeded results above. Abstract + author verified via arXiv API this session.
- 2026-10-22 (v1) — Yen-Chi Roger Lin, Valjakas Djaljapayan, Wei-Hsuan Yu, "The Ternary and
  Quaternary Cases of the $\{2,4\}$-Distance Code Conjecture" — https://arxiv.org/abs/2610.30615 —
  coding theory (axis 1, math.CO/IT): settles the two remaining alphabet sizes (ternary,
  quaternary) of the Boyvalenkov–Delchev–Zinoviev–Zinoviev distance-code conjecture, completing it
  alongside the previously-settled binary case. Specialized coding-theory conjecture, full
  resolution — below the seed bar (niche sub-field) but a genuine completed-conjecture result.
  Abstract + authors verified via arXiv API this session.
- 2026-10-22 (v1) — Jianxun Hu, Hua-Zhong Ke, Changzheng Li, Jiayu Song, "Gamma conjectures for
  Milnor hypersurfaces" — https://arxiv.org/abs/2610.31150 — mirror symmetry (axis 1/2, math.AG):
  proves Gamma conjectures I and II of Galkin–Golyshev–Iritani for Milnor hypersurfaces, a further
  case in the same ongoing verification program as the already-queued Fano-fourfold case
  (2610.13331, 2026-10-09). Below bar. Abstract + authors verified via arXiv API this session.
- 2026-10-22 (v1) — Yutian Li, "Pólya's conjecture for Neumann eigenvalues of spherical shells" —
  https://arxiv.org/abs/2610.31464 — spectral geometry (axis 1/2, math.AP/SP): the Neumann
  companion to the already-queued Dirichlet case (2610.27707, 2026-10-20) — extends Pólya-type
  inequalities to a further eigenvalue boundary condition on the same family of domains. Below
  bar. Abstract + author verified via arXiv API this session.
- 2026-10-22 (v1) — Hiranmoy Ghorui, Suman Mondal, Samya Kumar Ray, "Failure of noncommutative
  Rota's theorem with $L\log L$ endpoint" — https://arxiv.org/abs/2610.31560 — operator algebras
  (axis 4, math.OA): answers a question of Anantharaman-Delaroche (2006) in the negative via an
  explicit factorizable Markov-map construction. Specialized, below bar. Abstract + authors
  verified via arXiv API this session.
- 2026-10-22 — Simons Foundation, "Now Fully Online, Simons Observatory Begins Probe of Universe's
  Birth" — https://www.simonsfoundation.org/news/now-fully-online-simons-observatory-begins-probe-of-universes-birth/
  — axis 3 (cosmology/CMB) ecosystem/instrument milestone, opened directly via `WebFetch` this
  session: the Simons Observatory (Atacama Desert, Chile — 3 Small Aperture Telescopes + the Large
  Aperture Telescope, ~98,000 detectors) is now fully operational, with early maps already deeper
  than Planck's; main science target is inflationary B-mode polarization (results "a few more
  years" out per the article). Not itself a discovery/detection — an instrument-commissioning
  milestone, same below-bar ecosystem-event treatment as the Simons Collaboration on Defects launch
  above. Watch for: the first B-mode/inflation results in coming years.
- 2026-09-20 (v1, Vals AI blog by Geby Jaff; found 2026-10-26 via today's vals.ai/blogs sweep) —
  "C-HD": a claimed formally-verified improvement over the 2025 Duan-Mao-Shu-Yin single-source-
  shortest-paths bound (arXiv:2504.17033) and its 2026 follow-up (arXiv:2602.07868), produced by ten
  coordinated Claude Opus 5.5 agents over ~15 hours — https://github.com/spicylemonade/c-hd-proof
  (no arXiv preprint; Lean proof + informal paper + verification records only, Comparator-checked).
  Axis-1/5, heavy hype-skepticism caution: self-admitted "not benchmarked on large real graphs,"
  "constants are very large," "no practical speedup is established." Opened directly via `WebFetch`
  this session. Queued, not seeded (no peer-reviewed/arXiv venue, self-admitted impracticality).
- 2026-10-08 (post date; found 2026-10-26 via today's anthropic.com/research sweep) — "The missing
  map of the sky" — https://www.anthropic.com/research/the-missing-map-of-the-sky — Brice Ménard
  (Johns Hopkins/Anthropic), with "Claude Science" coordinating many AI agents, describes building a
  claimed "first complete map of the sky in UV light" combining GALEX/Swift/FIMS-SPEAR/TD-1 data with
  a learned gap-filling model — roughly 1/3 of the map, including much of the galactic plane, is
  model-PREDICTED, not observed, plus Gaia-inferred stellar UV added on top. No arXiv preprint or
  published paper; self-published blog post only. Axis-3/5, below bar: a data/tooling showcase
  (axis-5 watch), not a peer-reviewed first-of-kind detection — "complete" refers to coverage
  including synthetic infill. Opened directly via `WebFetch` this session.
- 2026-10-23 (v1) — Braun, Machado-style follow-on extending Braun-Llibre/Llibre-Mello planar
  criteria — "Global injectivity and real Jacobian conjecture in $\mathbb{R}^n$" —
  https://arxiv.org/abs/2610.32391 — gives necessary/sufficient conditions and a new sufficient
  condition for the real Jacobian conjecture in $\mathbb{R}^n$ via weighted Poincaré compactification.
  Axis 1, below bar: a technical extension, not a resolution, of the already-tracked real-Jacobian-
  conjecture cluster — cross-referenced, not added as evidence there. Abstract verified via arXiv
  API this session.
- 2026-10-23 (v1) — "An improved upper bound on the chromatic number of the n-dimensional sphere" —
  https://arxiv.org/abs/2610.32408 — improves $\chi(S^n_R)\le(\xi_R+o(1))^n$ via recent Euclidean-
  space chromatic-number bounds. Axis 1, below bar (incremental bound, not a resolution; context-
  adjacent to the already-tracked double-cap-conjecture trend's measurable-chromatic-number
  consequence, cross-referenced not merged). Abstract verified via arXiv API this session.
- 2026-10-23 (v1) — "Finite stabilization, socle extensions, and Faith's conjecture" —
  https://arxiv.org/abs/2610.32544 — gives length-two counterexamples to several specific
  sub-questions (Bergman's Question 3.1, a semidirect-product version of Question 3.2) related to
  Faith's conjecture, but its own abstract states "The general Faith conjecture remains unresolved."
  Axis 1, below bar (partial/technical, explicitly not a resolution). Abstract verified via arXiv
  API this session.
- 2026-10-23 (v1) — "Prime Numbers of the Form $24m+1$ and Erdös-Straus Conjecture" —
  https://arxiv.org/abs/2610.32302 — gives polynomial/numerical conditions and a numerically-tested
  (not proved) partial approach toward the Erdős–Straus conjecture restricted to primes p=24m+1 (the
  only case the conjecture is open for), plus a related modular Goldbach observation. Axis 1, below
  bar: numerically-tested, not a proof. Abstract verified via arXiv API this session.
- 2026-10-24 (v1, hexagonmath.org) — Wang, Zheng, "A Counterexample to Huppert's Conjecture" —
  https://hexagonmath.org/2610.00529 — claims an explicit finite-group counterexample (an index-2
  extension G of S=PSL4(5) sharing S's full set of irreducible character degrees while G is centerless
  and not S×A for abelian A) to Huppert's conjecture. Page itself is flagged "Primarily AI-generated
  text" — heavy hype-skepticism caution, no author track record found this session, unrefereed, on
  hexagonmath.org's own no-peer-review venue. Axis 1, flag "unrefereed preprint — claim," below bar
  pending any independent engagement. Opened directly via `WebFetch` this session.
- 2026-10-23 (v1) — "The Galactic Center Gamma-Ray Excess and the Look-Elsewhere Effect" —
  https://arxiv.org/abs/2610.32845 — a methodological critique arguing part of the statistical
  significance claimed for the long-standing Galactic Center GeV excess (a standing dark-matter-
  interpretation-candidate anomaly) is attributable to the look-elsewhere effect. Axis 3, below bar
  but vetting-relevant to a standing anomaly (hype-skepticism-rule relevant) — queued for the record.
  Abstract verified via arXiv API this session.
- 2026-10-23 (v1) — "Three subpopulations of binary black holes in mass, spin magnitudes and tilts
  following GWTC-5" — https://arxiv.org/abs/2610.32935 — a population-synthesis follow-up analysis
  of the already-published GWTC-5.0 catalog, identifying three sub-populations by mass/spin. Axis 3,
  below bar (statistical follow-up on an already-catalogued dataset, not a new detection). Abstract
  verified via arXiv API this session.
- 2026-10-25 (v1) — "A proof of the Grothendieck join-meet positivity" — https://arxiv.org/abs/2610.34607
  — Guo, Kang, Liu, Xiong resolve a (signed) Grothendieck-polynomial positivity conjecture posed by
  Thomas and Yong via geometric Satake. Axis-1, below bar (specialist algebraic-combinatorics named
  conjecture, not yet judged broad/famous enough for a standalone trend). Abstract verified via
  arXiv API this session.
- 2026-10-25 (v1) — "The generalized Dixmier conjecture and the two-dimensional Jacobian conjecture"
  — https://arxiv.org/abs/2610.33919 — proves $\mathrm{JC}_2\Rightarrow\mathrm{DC}_1'$ (a reduction,
  not a resolution of either conjecture); cross-referenced to this ledger's standing Jacobian-
  conjecture/Keller-map cluster (see evidence/notes on the real-Jacobian-conjecture entries
  elsewhere in this queue). Abstract verified via arXiv API this session.
- 2026-10-26 (hexagonmath) — "A proof Gauss might have found" — https://hexagonmath.org/2610.00568v1
  — claims a proof of a Gauss class-number-one-style conjecture using only material published by
  1808. UNVERIFIED this session (title/abstract-only triage); hexagonmath-tier caution (unrefereed,
  arXiv-analog).
- 2026-10-26 (hexagonmath) — "The regular pentagonal system and the Smith–Ward problem" —
  https://hexagonmath.org/2610.00567v1 — a claimed counterexample to the operator-system
  formulation of the Smith–Ward problem. UNVERIFIED this session (title/abstract-only triage);
  hexagonmath-tier caution.
- 2026-10-26 (hexagonmath) — "Uniqueness of four-body convex central configurations for all masses"
  — https://hexagonmath.org/2610.00551v1 — claims to answer Problem 10 of Albouy–Cabral–Santos (a
  named problem from the same canonical central-configurations tradition as the already-tracked
  Smale's-sixth-problem trend); cross-referenced there as a related but distinct (4-body uniqueness
  vs. 5-body finiteness) problem. UNVERIFIED this session (title/abstract-only triage);
  hexagonmath-tier caution.
- 2026-10-26 (hexagonmath) — "Explicit Finite $p$-Group Counterexamples to the Amit–Ashurst
  Conjecture" — https://hexagonmath.org/2610.00563v1 — claims counterexamples for every prime.
  UNVERIFIED this session; hexagonmath-tier caution.
- 2026-10-26 (hexagonmath) — "The rank of $3\times3$ matrix multiplication over $\mathbb F_2$ is 23"
  — https://hexagonmath.org/2610.00548v1 — a classical open algebraic-complexity question, claims
  Lean-checked certificates. UNVERIFIED this session (title/abstract-only triage); hexagonmath-tier
  caution. **2026-W52 recalibration (~60-day aging review): VERIFIED — the same claim, same sole
  author (Tejasvi Singh Tomar), is also posted on arXiv proper (arXiv:2610.11823, 2026-10-08,
  predating the hexagonmath mirror): proves the F2 tensor rank is exactly 23 (matching Laderman's
  algorithm), closing a 2026 multi-group progression (Bläser 2003's 19 → Wang's 20/21 →
  Yang-et-al.'s 21 → this 23), via a computer-assisted substitution method with Lean 4-checked
  certificates. Still below bar as a STANDALONE trend (single author on the closing step; no
  independent confirmation yet of this specific final step), but upgraded from hexagonmath-only to
  a verified arXiv primary. Abstract + author + date verified via `export.arxiv.org` API this
  session. Re-dated, kept as a live watch item: chase independent engagement with the closing step.**
- 2026-10-26 (hexagonmath) — "Sorting networks on 13 inputs need 45 comparators" —
  https://hexagonmath.org/2610.00549v1 — claims $S(13)=45$, the 13-input case of the Bose–Nelson
  sorting-network problem. UNVERIFIED this session (title/abstract-only triage — possible overlap
  with a prior SAT-solver-based community result not checked this session); hexagonmath-tier
  caution.
- 2026-10-26 (hexagonmath) — "Area law for three-dimensional U(1) lattice gauge theory with the
  Wilson action at every coupling" — https://hexagonmath.org/2610.00552v1 — claims a long-open
  area-law result in lattice gauge theory. UNVERIFIED this session (title/abstract-only triage);
  hexagonmath-tier caution; axis 2. **2026-W52 recalibration (~60-day aging review): VERIFIED —
  the same claim, same sole author (Tejasvi Singh Tomar, same author as the matrix-rank item
  above), is also posted on arXiv proper (arXiv:2611.38488, 2026-11-28): proves static-charge
  confinement (Wilson-loop area law) for 3D U(1) lattice gauge theory with the Wilson action at
  every coupling, extending Göpfert–Mack's Villain-action result and answering the open question
  Sourav Chatterjee's 2602.00436 note explicitly flagged; parts Lean 4-formalized. Still below bar
  as a standalone trend (single author, no independent confirmation yet), but upgraded from
  hexagonmath-only to a verified arXiv primary. Abstract + author + date verified via
  `export.arxiv.org` API this session. Re-dated, kept as a live watch item.**
- 2026-10-26 (hexagonmath) — "A modular obstruction to the $P$-adic Leopoldt conjecture for the
  Carlitz module" — https://hexagonmath.org/2610.00525v1 — claims statements by Anglès and Lucas
  fail in general. UNVERIFIED this session (title/abstract-only triage); hexagonmath-tier caution.
- 2026-10-26 (hexagonmath) — "Robin's Inequality and Superabundant Counterexamples" —
  https://hexagonmath.org/2610.00519v1 — a partial/conditional result toward the Riemann Hypothesis
  via Robin's inequality, NOT an unconditional resolution (per the feed's own characterization).
  UNVERIFIED this session; hexagonmath-tier caution.
- 2026-10-27 (v1; math category-rotation batch) — Hong, Hu, Lv, "Resolving a Problem of Lv and
  Koolen on the Smallest Eigenvalue of Distance-Regular Graphs" — https://arxiv.org/abs/2610.37010
  — answers an open eigenvalue-bound question (not a decades-old named conjecture, below the
  trend bar) in distance-regular-graph theory. Abstract + authors verified via arXiv API this
  session.
- 2026-10-27 (hexagonmath) — "The maximum Laplacian ratio of a tree: a complete answer to a
  question of Brualdi and Goldwasser, kernel-checked in Lean" — https://hexagonmath.org/2610.00565v1
  — resolves a specific named open question in spectral graph theory, Lean-checked. UNVERIFIED
  this session (title/abstract-only triage); hexagonmath-tier caution.
- 2026-10-27 (hexagonmath) — "Periodic Forcing, Echo Constraints and the Non-Periodicity of the
  Rule 30 Centre Column" — https://hexagonmath.org/2610.00573v1 — PARTIAL progress toward
  Wolfram's Rule 30 Prize Problem 1 (NKS Prize); the paper's own abstract states the key "Echo
  Lemma," and with it Problem 1 itself, "remains open" — NOT a resolution, a verified partial
  framework. Abstract opened directly via `curl` this session.
- 2026-10-27 (hexagonmath) — "Sun's supercongruence for an Apéry-like sequence" —
  https://hexagonmath.org/2610.00578v1 — a modular supercongruence result. UNVERIFIED this
  session (title/abstract-only triage); hexagonmath-tier caution.
- 2026-10-27 (hexagonmath) — "Analytic q-inequalities and a proof of Bergeron's conjecture" —
  https://hexagonmath.org/2610.00579v1 — proves a positivity conjecture on differences of
  Gaussian binomial coefficients, plus a Troyka-proposed strengthening. UNVERIFIED this session
  (title/abstract-only triage); hexagonmath-tier caution.
- 2026-10-27 (hexagonmath) — "The Generalized Vanishing Conjecture: The Two-Variable Theorem and
  the First Failing Dimension" — https://hexagonmath.org/2610.00580v1 — claims the two-variable
  case plus identifying the first dimension where a generalization fails. UNVERIFIED this
  session (title/abstract-only triage); hexagonmath-tier caution.
- 2026-10-26 (hexagonmath) — "Infinitely many elliptic curves with torsion
  $\mathbb{Z}/2\mathbb{Z}\times\mathbb{Z}/4\mathbb{Z}$ and rank at least six" —
  https://hexagonmath.org/2610.00586v1 — a new record/infinite family in elliptic-curve
  rank/torsion research. UNVERIFIED this session (title/abstract-only triage); hexagonmath-tier
  caution.
- 2026-10-27 (Quantum journal RSS) — "Proof of hiding conjecture in Gaussian boson sampling" —
  https://quantum-journal.org/papers/q-2026-10-27-2248/ (title opened directly via `curl` this
  session, full text not opened) — a complexity-theoretic quantum-information conjecture, axis 4.
  UNVERIFIED (title-only triage this session).
- 2026-10-29 (MathOverflow, community-pulse) — an anonymous question claims a counterexample to
  the REASONING in Theorem 6.5.4 of Skinner–Urban's "The Iwasawa Main Conjectures for GL(2)"
  (Inventiones 2014) — a landmark, heavily-cited Iwasawa-theory paper — specifically a claimed
  dimension mismatch in the isomorphism underlying Lemma 6.3.9 —
  https://mathoverflow.net/questions/516518/ (opened directly via `curl` this session, WebFetch
  blocked on this domain as before, see `logs/strategy_notes.md`). EXTREME CAUTION: brand-new
  (posted hours before this session), no answer or expert response yet, single anonymous poster —
  UNVERIFIED; a potential integrity question on an EXISTING landmark result rather than a new
  result. Watch for: any response from Skinner, Urban, or another Iwasawa-theory specialist;
  whether the claim survives scrutiny.
- 2026-10-29 (arXiv math category-rotation, Wed 10-28 batch) — Kaiyi Chen, Zeyu Wang, "Gross–Prasad
  conjecture in geometric Langlands" — https://arxiv.org/abs/2610.36377 — proves part of the global
  Gross–Prasad conjecture for G=SO_n×SO_{n-1}, H=SO_{n-1} in the unramified de Rham geometric-
  Langlands setting of Ben-Zvi–Sakellaridis–Venkatesh. Abstract + authors verified via arXiv API
  this session. Below-bar (partial case of a named conjecture, inside the broader geometric-
  Langlands program).
- 2026-10-29 (arXiv math category-rotation, Wed 10-28 batch) — George A. Elliott, Chun Guang Li,
  Zhuang Niu, "Classification of reduced free products of nuclear C*-algebras" —
  https://arxiv.org/abs/2610.36459 — extends the Elliott classification program: finite/countable
  reduced free products of unital separable nuclear UCT C*-algebras (w.r.t. faithful traces),
  after adjoining one further algebra D, are classified by the Elliott invariant. Abstract +
  authors verified via arXiv API this session. Below-bar (a classification-program extension, not
  a named open conjecture).
- 2026-10-29 (arXiv math category-rotation, Wed 10-28 batch) — Samuel J. Ferguson, Joshua Iosevich,
  "Fuglede's conjecture holds in eight dimensions over the field with two elements" —
  https://arxiv.org/abs/2610.36417 — proves Fuglede's conjecture (tile iff spectral) in the
  specific finite setting of the 8-dimensional vector space over F_2; every spectral set/tile in
  this space has a linear-subspace tiling complement. Abstract + authors verified via arXiv API
  this session. Below-bar (a specific finite case of a famous conjecture already known false in
  general; not the general conjecture).
- 2026-10-29 (arXiv math category-rotation, Wed 10-28 batch) — Zhang, Xu, Li, Sarkar, Sun,
  Viswanathan, "Agentic Swarms Discover Enhancement of Fractional Chern Insulator Gaps Beyond
  Ideal Quantum Geometry" — https://arxiv.org/abs/2610.35934 — axis-3 condensed-matter result
  (enhancing fractional-Chern-insulator energy gaps, relevant to anyon robustness at higher
  temperature) obtained via MOSAIC, a multi-agent AI-swarm (Claude Opus 5.5) open-ended-discovery
  system — AXIS-5 WATCH overlap (note the AI-assistance, track the PHYSICS result, not the
  method). Abstract + authors verified via arXiv API this session. Below-bar single result.
- 2026-10-29 (Quantum journal RSS) — "A Counterexample to the Optimality Conjecture in Convex
  Quantum Channel Optimization" — https://arxiv.org/abs/2512.22863 (journal publication
  2026-10-28) — disproves a 2021 conjecture (Coutts et al., Quantum 5, 448) on trace-distance-
  based optimal state transformation, via an explicit 2-dimensional counterexample. Abstract
  verified via arXiv API this session. Axis-4, below-bar (a technical, narrowly-scoped conjecture,
  now peer-reviewed published).
- 2026-10-29 (Terence Tao's blog, opened directly this session) — Daniel Carter, Kevin O'Bryant,
  Terence Tao, "On the diameter and distribution of Sidon sets" — https://arxiv.org/abs/2610.36207
  — improves the best known upper bound on the maximum size of a Sidon set in {1,...,N} (Erdős
  problem #30), continuing a sequence of constant-factor refinements an "optimization constants"
  repository has tracked; stems from an AlphaEvolve-assisted exploration begun on Tao's blog last
  year (the final method does not itself use 2026-era AI tools). Abstract + authors verified via
  arXiv API this session. Below-bar (a quantitative improvement, not a resolution of the
  Erdős–Turán conjecture itself).
- 2026-10-29 (hexagonmath.org /rss/all, Wed-Thu batch) — Mark Kisin (submitter), "Serre's
  conjecture on the Artin character for a regular local ring" — https://hexagonmath.org/2610.00597v1
  — proves the conjecture for a finite group G acting on a regular local ring A with ISOLATED
  FIXED POINTS (positive-characteristic case credited to Abe; new contribution is mixed
  characteristic, via equivariant deformation + Beraldo–Pippi's twisted conductor formula) — not a
  full resolution. AI-assisted: provenance statement says GPT Astra was used extensively for the
  proof search and first draft, with significant human checking by Kisin (a prominent arithmetic
  geometer, Harvard). Abstract read directly via WebFetch this session; hexagonmath-tier
  unrefereed-preprint caution applies regardless of the named author.
- 2026-10-29 (found via AxiomMath's publications index, opened this session per Amendment M —
  the 10-28 staging run had only opened the two triggering CFSG pages, not the org's own
  publications index; closing that gap one day late) — Vasily Ilin, Ken Ono, "Ternary polynomial
  relations and periods of cusp forms" — https://arxiv.org/abs/2610.19309 — resolves the
  Bachmann–van Ittersum conjecture (ternary polynomial relations) over every field of
  characteristic zero, identifying all homogeneous solutions and linking them to binary period
  polynomials. Human authors (no AI-assistance flag in the abstract); listed by AxiomMath as one
  of its own publications without further explanation. Abstract + authors verified via arXiv API
  this session.
- 2026-10-29 (AxiomMath publications index) — Angdinata, Lau, Ono, Swaminathan, Vemulapalli,
  "Local Factors in the BSD Conjecture: A Unified Statistical View" —
  https://arxiv.org/abs/2610.10243 — a statistical/distributional study of Tamagawa numbers for
  elliptic curves over Q (limiting distributions, covariances, moment/tail bounds), not a proof or
  disproof of BSD itself. Abstract + authors verified via arXiv API this session. Below-bar.
- 2026-10-29 (AxiomMath publications index) — Kenny Lau / AxiomProver, "Explicit Positive Lower
  Density for the Collatz Conjecture" — https://hexagonmath.org/2610.00249v1 — an explicit (but
  astronomically small) positive-lower-density refinement of an earlier Collatz-trajectory-length
  result by Lech Mazur; a density result, NOT a proof of the Collatz conjecture. AI-assisted:
  provenance statement says AxiomProver (the AxiomMath formal system, same org behind the CFSG-in-
  Lean claim above) autonomously produced the mathematics and its Lean formalization. Abstract
  read directly via WebFetch this session.
- 2026-10-29 (hexagonmath.org /rss/all) — Qiyue Tang, "A note of the Gorenstein symmetry
  conjecture (II)" — https://hexagonmath.org/2610.00540v1 — proves the Gorenstein symmetry
  conjecture for finite-dimensional split square-zero extensions of algebras derived-equivalent to
  hereditary algebras — a narrow special case, not a general resolution. AI-assisted (extracted
  from multi-turn AI conversations, adversarially AI-reviewed). Abstract read directly via WebFetch
  this session.
- 2026-10-29 (arXiv math category-rotation, Wed 10-28 batch) — Elżbieta Adamus, Zbigniew Hajto,
  "The Legendre potential and the gradient case of the differential Galois criterion for the
  Jacobian Conjecture" — https://arxiv.org/abs/2610.36736 — continues this ledger's standing
  Jacobian-Conjecture/Keller-map cluster (observation_queue, since 2026-07): in the GRADIENT case,
  reduces the differential-Galois criterion's n membership conditions to a single one. Ordinary
  human mathematics, not AI-attributed. Abstract + authors verified via arXiv API this session.
  Below-bar incremental technical progress (not itself a resolution/counterexample).
- 2026-10-30 (arXiv math category-rotation, Thu 10-29 batch) — Dongjian Wu, Nantao Zhang, "The
  Kawatani–Okawa conjecture in dimensions three and four" — https://arxiv.org/abs/2610.39838 —
  proves smooth projective 3- and 4-folds with no nontrivial semiorthogonal decomposition have nef
  canonical divisor, confirming the conjecture in these dimensions only (not the general case).
  Abstract + authors verified via arXiv API this session. Below-bar partial progress.
- 2026-10-30 (arXiv math category-rotation, Thu 10-29 batch) — Kaiwen Yang, "Petty's
  equilateral-set conjecture in dimension five" — https://arxiv.org/abs/2610.39967 — proves every
  5-dimensional real normed space contains 6 equidistant points, extending Petty's/Makeev's dim-3/4
  results by one more dimension (general n-dimensional case remains open). Abstract + authors
  verified via arXiv API this session. Below-bar partial progress, incremental sequence.
- 2026-10-30 (hexagonmath.org `/rss/all`, opened directly) — Zeng Chunping, "A lattice-theoretic
  approach to the abc conjecture: Weighted arithmetic derivatives, a master inequality, and the
  structure of the residual family" — https://hexagonmath.org/2610.00630v1 (v1, 2026-10-28/29) —
  a CONDITIONAL partial result (limsup q≤2 under an explicit unproven gap hypothesis; unconditional
  only for the special case a+b=r^e); the author explicitly states "no claim of a proof of the abc
  conjecture is made" and that the full conjecture is "structurally unreachable inside this
  framework." Below-bar by its own author's framing. Abstract read directly via WebFetch this
  session.
- 2026-10-30 (hexagonmath.org `/rss/all`, opened directly) — Zeng Chunping, "An Integral-Structure
  Inflation in the Hull Operation of IUT Corollary 3.12" — https://hexagonmath.org/2610.00646v1
  (v1, 2026-10-29) — identifies a THIRD independent gap claim in the step from Mochizuki's IUT
  Theorem 3.11 to Corollary 3.12 (the step IUT needs to derive the abc conjecture), alongside the
  established Scholze–Stix critique (2018) and a compatibility gap reported by the "LANA project"
  — argues the hull-operation's integral-structure inflation grows doubly-exponentially and alone
  would block Corollary 3.12 regardless of the other two gaps. Author states "this paper is not a
  verdict on IUT." No independent IUT/abc trend exists yet on this ledger (first capture of this
  long-running controversy) — flagged for the weekly to assess whether 3 independent gap-critiques
  (Scholze-Stix, LANA, this one) now clear the convergence bar for a dedicated "IUT/abc vetting
  status" trend. Abstract read directly via WebFetch this session.
  - 2026-W44 recalibration: NOT PROMOTED to a trend this session — of the three named gap-critiques,
    only Zeng's (this item) has an actual primary URL opened and verified by this radar; the
    Scholze–Stix 2018 report and the "LANA project" compatibility-gap report are named only via
    Zeng's own characterization, with no independently-opened primary on file (the hard evidence
    rule: cite only URLs actually opened this/a prior session). Held as a queue item pending a
    session that directly locates and opens the Scholze–Stix report and the LANA project's own
    write-up — only then would this cluster have ≥3 independently-verified sources + artifacts and
    clear the trend bar. Not a landmark single result either (a 2010s-vintage ongoing controversy,
    not a new 2026 landmark), so the domain-cadence seed-bar adaptation doesn't apply on its own.
- 2026-10-30 (community pulse, Hossenfelder's "Backreaction" blog/video, 2026-10-28) — UNVERIFIED,
  no primary located: "Large Hadron Collider Sees Extra Dimension, Physicists Claim" reports that
  "two physicists in France say they have spotted something odd in data from the Large Hadron
  Collider" (a heavy-particle signal suggestive of an extra spatial dimension), but the post names
  no authors, institution, or paper, and contains no link to one; INSPIRE-HEP and arXiv
  (hep-ph/hep-ex, keyword + recent-date searches) this session found no matching candidate paper.
  Secondary-source-only per the hard rules — cannot cite as evidence until the primary is located.
  Flagged for next session: re-check INSPIRE/arXiv and other physics-news outlets for the
  underlying paper/preprint.
- 2026-11-03 — https://arxiv.org/abs/2611.02454 — Iosevich, Yavicoli, "The geometric case of the
  Erdős Similarity Conjecture. A human exposition of the OpenAI proof": a detailed human
  exposition (finite probability + basic measure theory) of one specific named result within
  OpenAI's Oct 6 mass disclosure (not yet individually captured on that trend) — a positive-
  measure subset of $[0,1]$ avoiding every translate/dilate of $\{q^n\}$. Below the split-trend
  bar (one exposition so far, cf. Harary-Hill's two); part of the already-tracked OpenAI
  mass-disclosure wave. Abstract/authors verified via arXiv API this session.
- 2026-11-03 — https://arxiv.org/abs/2611.03572 — Bernal-González, Calderón-Moreno, Prado-Bassas,
  "Counterexamples to the Jacobian Conjecture from the viewpoint of lineability": studies the
  algebraic genericity (affine-coneability, 1- but not 2-lineability) of the polynomial
  counterexample family to the already-queued Jacobian Conjecture ($N\ge3$, 2026-07). A follow-up
  analysis of the existing cluster, not a new independent artifact. Abstract/authors verified via
  arXiv API this session.
- 2026-11-03 — https://hexagonmath.org/2611.00026 — "Iterating the
  Gupta–Ndiaye–Norin–Wei method: a computer-verified bound $R(k)\le 3.7698^{k+o(k)}$": a Ramsey-
  number UPPER-bound improvement (distinct sub-axis from the tracked LOWER-bound trend above;
  computer-verified, unrefereed hexagonmath preprint). Title verified via direct page fetch this
  session.
- 2026-11-03 — https://arxiv.org/abs/2611.05300 — Aichholzer, Dorfer, Kramer, Rieck, Vogtenhuber,
  "Counterexamples to the Happy Edge Conjecture in Plane Spanning Trees": disproves a folklore
  conjecture (computationally verified for small cases) about flip-graph reconfiguration of plane
  spanning trees. Below the landmark bar (folklore, not individually named/attributed). Abstract/
  authors verified via arXiv API this session.
- 2026-11-03 — https://arxiv.org/abs/2611.02544 — Santiago Pineda Montoya, "Counterexamples to a
  Cubic Nondegeneracy Conjecture": disproves a Morier-Genoud–Ovsienko conjecture on cubic Boolean
  generating functions. Below the landmark bar (specialized, niche subfield). Abstract/author
  verified via arXiv API this session.
- 2026-11-03 — https://arxiv.org/abs/2611.03151 — Hu, Li, "Counterexamples to Relaxed
  Multiplication in List Coloring": answers a 2019 Jiang–Zhu question negatively. Below the
  landmark bar. Abstract/authors verified via arXiv API this session.
- 2026-11-03 — https://arxiv.org/abs/2611.02719 — Xu, Hu, "A counterexample to a three-step
  convergence bound for BFGS with exact line search": disproves a numerical-optimization error
  estimate. Below the landmark bar (axis-adjacent, math.OC). Abstract/authors verified via arXiv
  API this session.
- 2026-11-03 — several below-bar hexagonmath.org items from today's `/rss/all` sweep (new since
  the 2026-11-02 cutoff at 2611.00019): "Hecke eigenvalues in level 1 modulo powers of 2 and 3:
  Hatada's question (1981) and the Coleman-Stein conjecture" (2611.00035 — answers Hatada's 1981
  question and gives an independent proof of the level-1 Coleman–Stein case, but explicitly notes
  both "also follow from Rustom's recent classification," i.e. not the first proof); "A Bound
  Helium Dianion Does Not Exist" (2611.00041, atomic physics, axis 3); "The binary Collatz
  dynamics of the trinomials $x^n+x+1$: proof of two conjectures of Gallardo and Rahavandrainy"
  (2611.00031). All unrefereed hexagonmath preprints, below the landmark bar; titles/descriptions
  verified via direct page fetch this session.
- 2026-10-30 — https://news.fnal.gov/2026/10/the-sbnd-collaboration-releases-first-neutrino-results/
  — "The SBND collaboration releases first neutrino results": the Short-Baseline Near Detector's
  first result, improving neutrino-interaction modeling ahead of DUNE — an experimental milestone,
  not yet a landmark discovery. Opened directly via the Fermilab RSS feed this session.
  **UNDERLYING PAPER LOCATED 2026-11-10 (closes the 11-09 daily's standing chase):
  arXiv:2610.39042 — "Measurements of transverse kinematic imbalance in muon neutrino
  charged-current interactions on argon with a single proton and no pions in the final state
  with SBND" (SBND Collaboration, v1 2026-10-28, submitted to PRL) — 12,804 signal candidates at
  91% purity; no event-generator model describes all three kinematic-imbalance variables.
  Abstract verified directly via arXiv (plain `curl`, the API's `search_query` endpoint was
  429-rate-limited all session) this session.**
- 2026-11-07 — https://arxiv.org/abs/2611.11615 and https://arxiv.org/abs/2611.11620 — two
  independent follow-up papers ("what survives" Talenti-type rigidity theorems, one planar, one
  valid in every dimension $N\ge2$) on the already-queued 2026-08 Pompeiu/Schiffer-conjecture
  computer-assisted counterexamples (arXiv:2608.01579, 2608.05114) — axis 1, analysis/spectral
  geometry. Not new counterexamples; below-bar incremental follow-on. Abstracts verified via
  direct arXiv `/abs/` fetch this session.
- 2026-10-28 — https://quantum-journal.org/papers/q-2026-10-28-2253/ — "A Counterexample to the
  Optimality Conjecture in Convex Quantum Channel Optimization": disproves a 2021 Coutts et al.
  conjecture on trace-distance-optimal state transformation (axis 4, quantum information). Opened
  directly via the Quantum journal RSS feed this session.
- 2026-11-03 — https://arxiv.org/abs/2611.05174 — "Evidence for a Dirac Spin Liquid in the Kagome
  Heisenberg Antiferromagnet from High-Precision Neural-Network Quantum States": numerical
  (not experimental) evidence for a long-sought quantum spin-liquid phase via neural-network
  quantum-state simulation (axis 3, condensed matter theory). Abstract/title verified via arXiv
  API this session.
- 2026-11-07 — https://arxiv.org/abs/2611.11002 — Michailidis, "The Herzog–Schönheim Conjecture
  for Solvable Groups": proves the 1958 Herzog–Schönheim conjecture (coset-partition indices
  can't all be distinct) for all solvable groups, finite or infinite — the general conjecture
  (arbitrary groups) remains open. Axis 1, group theory. Abstract verified via direct arXiv
  `/abs/` fetch this session.
- 2026-11-08 — https://arxiv.org/abs/2611.11250 — "Rayleigh's conjecture in dimensions four and
  five": proves the 1894 clamped-plate Rayleigh conjecture in two new dimensions via a sharp
  comparison with the first Dirichlet eigenvalue; higher dimensions remain open. Axis 1,
  spectral geometry/analysis. Abstract verified via direct arXiv `/abs/` fetch this session.
- 2026-11-07 — https://arxiv.org/abs/2611.10978 — "Unramified case of Colliot-Thélène conjecture
  on quadratic forms": proves the conjecture for semilocal regular domains geometrically regular
  over a DVR with 2 invertible (incl. unramified mixed-characteristic local rings) — a restricted
  case, general conjecture open. Axis 1, algebraic geometry/quadratic forms. Abstract verified
  via direct arXiv `/abs/` fetch this session.
- 2026-11-08 — https://arxiv.org/abs/2611.11128 — "Triangle-overlap cores and density bounds for
  Tuza's conjecture": proves $\tau(G)\le2\nu(G)$ under bounded-triangle-multiplicity and
  max-average-degree conditions — a conditional density bound, not a general resolution. Axis 1,
  extremal graph theory. Abstract verified via direct arXiv `/abs/` fetch this session.
- 2026-11-08 — https://arxiv.org/abs/2611.11404 — "Revisiting the conjectures of Shapiro and
  Schanuel": shows Shapiro's conjecture (on common zeros of exponential polynomials) follows from
  the still-unproved Schanuel's conjecture — a conditional implication, not an unconditional
  resolution. Axis 1, number theory/transcendence. Abstract verified via direct arXiv `/abs/`
  fetch this session.
- 2026-11-08 — https://arxiv.org/abs/2611.11589 — "$C_{st}$-conjecture for compactly supported
  pro-étale cohomology": proves the étale-de Rham direction only, for smooth partially proper
  rigid analytic varieties over mixed-characteristic local fields. Axis 1, arithmetic geometry/
  p-adic Hodge theory. Abstract verified via direct arXiv `/abs/` fetch this session.
- 2026-11-09 — https://arxiv.org/abs/2611.11945 — "Rigidity and existence of profiled expansive
  solutions of the $N$-body problem with homogeneous potentials": asymptotic rigidity results and
  power-log expansions for expansive $N$-body solutions, extending Chazy's classical Newtonian
  result to general homogeneous potentials. Axis 1/2, celestial mechanics/dynamics (adjacent to
  the standing Smale's-sixth-problem seed trend, but a different sub-problem — not folded in as
  evidence). Abstract verified via direct arXiv `/abs/` fetch this session.
- PROMOTED 2026-11-17 (reconciliation under the W46-ratified fame/recency-blind seed bar): this
  2026-11-10 item (Muyan Jiang, "A proof of the constant-width numerical range conjecture,"
  arXiv:2611.13461, proving the Chien–Nakazato–Meng conjecture) was held below-bar under the OLD
  standard ("narrower/less-established named conjecture... pending wider significance signal") —
  a full resolution of a genuinely named conjecture now seeds regardless of fame per the ratified
  bar. See the new "Proof of the Chien–Nakazato–Meng constant-width numerical range conjecture"
  trend above. Cleared from this queue.
- 2026-11-10 — https://arxiv.org/abs/2611.13745 — Chen, Lan, Liu, "The anisotropic De Giorgi
  conjecture in $\mathbb R^4$": one-dimensional symmetry for entire solutions of the anisotropic
  Allen–Cahn equation under a limiting assumption. Axis 1/2, PDE/geometric analysis; a restricted
  case (anisotropic variant, dimension 4, limiting assumption), not an unconditional resolution.
  Abstract verified via direct arXiv `/abs/` fetch this session.
- 2026-11-10 — https://hexagonmath.org/2611.00285v1 — "Watkins's Conjecture for Elliptic Curves
  with Rational Two-Torsion": proves the modular degree of $E/\mathbb Q$ with $E(\mathbb Q)[2]\ne0$
  is divisible by $2^{\operatorname{rank}E(\mathbb Q)}$ — the rational-2-torsion case only, not the
  general conjecture. Axis 1, arithmetic geometry. Opened directly via page fetch this session.
- 2026-11-10 — https://hexagonmath.org/2611.00260v1 — "The Cereceda (2007) conjecture holds for
  bipartite 2-degenerate graphs": settles the $d=2$ bipartite case of the recolouring-diameter
  conjecture, not the general-$d$ conjecture. Axis 1, combinatorics. Opened directly via page
  fetch this session.
- 2026-11-10 — https://hexagonmath.org/2611.00266v1 — "A Counterexample to the Subtraction-Free
  Conjecture for Bounded Ratios of Minors": disproves the Boocher–Froehle subtraction-free
  conjecture via an explicit order-3207 minor construction. Axis 1, combinatorics/total
  positivity; full disproof of a named conjecture, held at queue (not seed) given its narrower
  profile — flag for weekly reconsideration against the generous seed bar applied elsewhere this
  session. Opened directly via page fetch this session.
- 2026-11-10 — https://hexagonmath.org/2611.00275v1 — "The Schur–Siegel–Smyth trace problem: the
  lower bound 1.8022246": a numerical improvement on the famous still-open trace problem, not a
  resolution. Axis 1, number theory. Opened directly via page fetch this session.
- 2026-11-10 — https://arxiv.org/abs/2611.13606 — Bruce Zimov, "A Threshold-Crossing Condition for
  the Least Colossally Abundant Counterexample to Robin's Inequality": a structural/conditional
  constraint on a hypothetical counterexample to Robin's inequality (equivalent to RH on colossally
  abundant numbers), not itself a resolution. Axis 1, analytic number theory. Abstract verified via
  direct arXiv `/abs/` fetch this session.
- 2026-11-10 — https://news.fnal.gov/2026/11/worlds-largest-neutrino-experiment-begins-construction-a-mile-underground-in-us/
  — DUNE (Deep Underground Neutrino Experiment): Fermilab, CERN, and SURF begin construction of the
  cryostats housing ~17,000 tons of liquid argon for the far detector, nearly a mile underground at
  SURF (South Dakota) — a major facility-construction milestone, not yet a physics result. Axis 3,
  neutrino/collider-adjacent experimental physics. DUNE was a long-standing "(agent: add...)"
  candidate in SOURCES.md's Experiments block; promoted to a tracked entry this session (see
  SOURCES.md). Opened directly via `tvly extract` this session.
- 2026-11-11 — https://arxiv.org/abs/2611.13266 — Croft, García-Moreno, Pani, "Challenging the
  hoop conjecture with spinning pancakes and baguettes": tests (not resolves) Thorne's hoop
  conjecture on axisymmetric rotating-dust initial data; finds it holds (within ~14-25% depending
  on the mass definition used) for the configurations studied. Axis 3, numerical general
  relativity. Below bar (a numerical test, not a resolution). Abstract verified via direct arXiv
  page fetch this session.
- 2026-11-11 — https://arxiv.org/abs/2611.13910 — Dai, Zhao, "Pólya's conjecture for hyperbolic
  balls and Berezin–Li–Yau type inequalities": proves shifted Dirichlet-Pólya/Berezin–Li–Yau
  inequalities for hyperbolic balls, giving a concrete domain family satisfying Laptev's 2023
  conjectures, plus a global estimate toward a 1996 Strichartz conjecture. Axis 1, spectral
  geometry. Below bar (a specific domain family, not the general conjectures; Laptev's
  conjectures are only 3 years old, not long-standing). Abstract verified via direct arXiv page
  fetch this session.
- 2026-11-11 — https://arxiv.org/abs/2611.14161 — Shilun Wang, "Sun's conjecture on a certain
  ternary quadratic form": proves an asymptotic (sufficiently-large-integer) form of one of
  Zhi-Wei Sun's representation conjectures via the Shimura lift/Waldspurger's formula. Axis 1,
  number theory. Below bar (asymptotic, not a fully effective resolution). Abstract verified via
  direct arXiv page fetch this session.
- 2026-11-11 — https://arxiv.org/abs/2611.13226 — de Winter, Tokarsky, "Unilluminable rooms:
  minimal examples, classifications and exceptions": new vertex-minimal "lattice room"
  constructions extending Tokarsky's classical mutually-invisible-points problem, with exhaustive
  computer-search-based classifications. Axis 1, discrete geometry. Below bar (a construction/
  classification extension, not a named-conjecture resolution). Abstract verified via direct
  arXiv page fetch this session.
- 2026-11-11 — https://arxiv.org/abs/2611.14144 — Shen, Su, "Linear circle quotients of products
  of odd-dimensional spheres: classification and geometric applications": classifies orbit
  manifolds of free diagonal circle actions on $S^{2n+1}\times S^{2n+1}$, with applications to
  moduli spaces of Einstein metrics and Sasakian structures. Axis 1, geometry/topology. Below bar
  (a classification result, not a named-conjecture resolution). Abstract verified via direct
  arXiv page fetch this session.
- 2026-11-11 — https://arxiv.org/abs/2611.14367 — Geunho Lim, "No 13-vertex triangulation of the
  three-torus": excludes the 13-vertex case of Lutz's conjecture that Kühnel–Lassmann's 15-vertex
  triangulation is vertex-minimal (14-vertex case remains open). Axis 1/5, combinatorial topology.
  Below bar (partial — one of two remaining cases). Abstract verified via direct arXiv page fetch
  this session.
- 2026-11-11 — https://arxiv.org/abs/2611.13208 — Valeriano Aiello, "Thompson indices of knots and
  the invertibility problem": computes four Thompson-group knot indices for all prime knots up to
  13 crossings; finds hundreds of non-invertible knots distinguishable by these indices, incl.
  the Conway knot vs. its Kinoshita–Terasaka mutant. Axis 1, knot theory. Below bar (a
  computational enumeration, not a named-conjecture resolution) — candidate study-shelf item for a
  future session. Abstract verified via direct arXiv page fetch this session.
- 2026-11-11 — https://arxiv.org/abs/2611.14234 — Alexander Klotz, "LLM-Assisted Advances in the
  Ropelength Problem": axis-5 AI-WATCH, ordinary-math result. Improves the universal ropelength
  lower bound (crossing-number exponent 3/4) from $L\ge1.105C^{3/4}$ to $L\ge2.0996C^{3/4}$ and
  gives a new ropelength-vs-stick-number bound, with the assistance of "ChatGPT-5.6 Luna" (a
  consumer-facing OpenAI model name not previously seen on this ledger — distinct from the
  internal Astra/Sol models of the mass-disclosure trend). Author states the LLM could not help
  with several other sub-problems. Below bar (incremental numerical improvement). Abstract
  verified via direct arXiv page fetch this session.
- 2026-11-12 — https://hexagonmath.org/2611.00339v1 — Manvir Jaswal, "An effective André–Oort
  theorem for Shimura varieties": gives effective (explicit) bounds for special subvarieties in
  Shimura varieties, CONDITIONAL on a zero-free-region result of Cureton–Thorner (already staged
  in SOURCES.md's hexagonmath promotion note, Lean-formalized). Axis 1, arithmetic geometry. Below
  bar (the qualitative André–Oort theorem was already resolved ~2014; this is a conditional
  effectivization, not a first resolution). Opened and read via the hexagonmath `/rss/all` feed
  this session.
- 2026-11-12 — https://hexagonmath.org/2611.00321v1 — Goldstein, Guevara, "Osterwalder–Schrader
  axioms for scalar QED$_3$ in the Higgs phase": a rigorous constructive-QFT result verifying the
  Osterwalder–Schrader axioms for the 3D lattice abelian Higgs model in the continuum limit. Axis
  2, mathematical physics (constructive field theory is a rare, high-rigor sub-area). Below bar
  (no named-conjecture resolution claimed) but a solid candidate for a future study pick. Opened
  and read via the hexagonmath `/rss/all` feed this session.
- 2026-11-12 — https://hexagonmath.org/2611.00344v1 — Sunay Venkat, "Exact projector-rank
  thresholds for state-independent contextuality": constructs, for every rank $r$, an exclusivity
  graph exhibiting state-independent contextuality only at rank $r$ and above. Axis 4, quantum
  foundations. Below bar (a construction, not a named-conjecture resolution). Opened and read via
  the hexagonmath `/rss/all` feed this session.
- 2026-11-12 — https://hexagonmath.org/2611.00329v1 — Antony Lewis, "Genuinely multipartite bound
  entanglement of three qubits": exhibits a three-qubit PPT state whose entanglement is bound
  under all three bipartitions yet is genuinely multipartite. Axis 4, quantum information/
  foundations. Below bar (a construction, not a named-conjecture resolution). Opened and read via
  the hexagonmath `/rss/all` feed this session.
- 2026-11-12 — https://hexagonmath.org/2611.00320v1 — Zhang, Xuan, "An Elementary Proof of
  Fundamental Theorem of Algebra over Rationals": axis-5 AI-WATCH ("with the aid of AI," unnamed
  model) — a constructive/elementary proof that for a nonconstant rational-coefficient polynomial
  and any rational $\varepsilon>0$, a rational complex number exists with $|Q(f(z))|<\varepsilon$.
  Below bar (an elementary/alternative proof technique, not a new result). Opened and read via the
  hexagonmath `/rss/all` feed this session.
- 2026-11-11 — https://arxiv.org/abs/2611.14512 — Bajaj, Lin, "Solving the SU(2) BFSS model": a
  NUMERICAL (not closed-form) ground-state and scattering-amplitude study of the SU(2) BFSS
  matrix model, confirming bound states "closely related to the bound states whose existence
  was recently discovered by OpenAI." Axis 2, string/M-theory (BFSS matrix model). Below bar
  (numerical study); the referenced OpenAI bound-state discovery is NOT yet independently
  located/verified this session — chase next session (check the already-tracked OpenAI
  mass-disclosure trend and openai.com/research for a BFSS/matrix-model item). Abstract verified
  via direct arXiv page fetch this session.
- 2026-11-12 (unverified, primary not located this session) — Sabine Hossenfelder's blog
  ("Backreaction"), "Something Isn't Adding Up in Particle Physics": reports a long-standing
  anomaly in particles containing bottom quarks that has grown to 4.8σ, "just short of a
  discovery" — likely a continuation of the LHCb/Belle II B-meson lepton-flavor-universality
  anomaly saga, but the post names neither the experiment/collaboration nor an arXiv id, and no
  matching primary was found via INSPIRE-HEP or `tvly search` this session. Axis 3, experimental
  HEP. Community-pulse intake only — chase the underlying collaboration paper next session
  (candidate search terms: LHCb/Belle II, "4.8 sigma", B-meson anomaly, 2026).
  SECOND CHASE ATTEMPT 2026-11-13: `tvly search`/INSPIRE-HEP again found only the same social
  pointer, nLab background, and unrelated ATLAS/B-meson coverage — still no specific matching
  collaboration paper/arXiv id. Not yet heal-owed (a chase-method, not a source-access, failure);
  try a different primary-source class next (LHCb's own publication page / INSPIRE
  author-list search) per the W45 self-amendment proposal on this exact failure pattern.
- 2026-11-13 — Euclid (ESA) Data Release 1 — https://arxiv.org/abs/2611.16510 (Euclid
  Collaboration, "Euclid Data Release 1 (DR1) - Data release overview") plus 8 companion
  instrument/calibration/processing papers same day (astrometric calibration, photometric masks,
  Science Ground Segment architecture, NIR processing, PHZ galaxy-properties pipeline, external
  imaging colouring, spacecraft performance, calibration strategy) — Euclid's first major public
  data release, a flagship ESA dark-energy/cosmology survey mission. Below the landmark bar as
  caught (an infrastructure/data-release overview, not yet a specific discovery claim built on
  the data) but a significant axis-3 event worth tracking for follow-on science results. Overview
  paper's abstract/authors verified via arXiv API this session; companion papers title-triaged
  only. SOURCE-DISCOVERY: Euclid/ESA is not yet in SOURCES.md's Experiments block (alongside
  LIGO/DESI/CERN/IceCube/LZ/DUNE) — staged in SOURCES.md → "Discovered-source candidates" this
  session.
- 2026-11-13 — hexagonmath.org `/rss/all` batch, below-landmark-bar progress on named open
  problems (grouped, all opened/read this session, none independently assessed for correctness):
  "A thrackle on n vertices has fewer than 4n/3 edges" (https://hexagonmath.org/2611.00383v1,
  progress toward the thrackle conjecture's n-edge bound, not a resolution); "The kissing numbers
  in dimensions five and seven are at most 43 and 132" (https://hexagonmath.org/2611.00376v1, new
  upper bounds on the kissing-number problem, exact values remain open in these dimensions); "A
  lower bound of 0.8366 for Lebesgue's universal covering problem"
  (https://hexagonmath.org/2611.00382v1, incremental bound improvement on a famous open
  covering-constant problem); "The Steiner ratio is at least 0.8564"
  (https://hexagonmath.org/2611.00379v1, lower-bound progress on the Gilbert–Pollak/Steiner-ratio
  conjecture, conjectured value √3/2≈0.866); "The automorphism group of an extremal [72,36,16]
  code is trivial" (https://hexagonmath.org/2611.00380v1, rules out nontrivial automorphisms for
  the long-studied, still-unresolved extremal-code-existence question in coding theory). All five
  are genuine incremental progress on named/famous open problems, not full resolutions — below the
  domain-cadence landmark bar, queued rather than seeded.
- 2026-11-13 (capture-leak backfill, found via today's axiommath.ai/research/ blog-index sweep) —
  Evan Chen, Ken Ono, et al. (20 authors), "Almost all primes are partially regular" —
  https://arxiv.org/abs/2602.05090 (v1, 2026-02-04) — proves a density-one subset of odd primes
  is "partially regular" (a bound on vanishing Galois eigenspaces of cyclotomic class groups),
  yielding a PARTIAL (density-one, not universal) Vandiver Theorem via Leopoldt reflection —
  genuine progress toward Vandiver's conjecture (a famous open problem in Iwasawa theory) but not
  a full resolution. Fully Lean/Mathlib-formalized, "produced automatically by AxiomProver from a
  natural-language statement," with Ken Ono (a leading number theorist) among the human
  co-authors — the same credible-coauthor pattern already tracked elsewhere for this
  AxiomMath/Ono collaboration. Below the landmark bar (partial, not full, resolution) — this item
  sat uncaptured for ~9 months (predates this radar). Abstract/authors verified via arXiv API
  this session.
- 2026-11-13 — https://hexagonmath.org/2611.00373v1 — "Re-proving native_decide facts in Lean's
  kernel: a study of 16 public packages and a converter": axis-5 WATCH (formal-proof tooling
  integrity) — surveys whether `native_decide`-dependent facts across 16 public Lean packages can
  be re-proved via the kernel directly, with a converter tool; relevant background for this
  ledger's own reliance on "sorry-free"/"kernel-checked" Lean claims as a vetting signal. Below
  bar (a tooling study, not a new mathematical result). Opened and read via the hexagonmath
  `/rss/all` feed this session.
- 2026-11-12 (v2 revision resurfaced in today's RSS batch; accessed 2026-11-16) — Jingyin Huang,
  "Bestvina metric and tree reduction for $K(\pi,1)$-conjecture" — https://arxiv.org/abs/2602.17982
  — and Nima Hoda, Jingyin Huang, "From Trees to Tripods: Proof of $K(\pi,1)$ for Artin groups
  with $ABI$-type spherical parabolics" — https://arxiv.org/abs/2602.17983 — two related Feb 2026
  papers reducing the 50+-year-old $K(\pi,1)$-conjecture for Artin groups (geometric group theory)
  to tree-type Coxeter diagrams, then proving it for a specific subclass (ABI-type spherical
  parabolics). PARTIAL resolution only (not all Artin groups) — below the landmark bar. Abstracts/
  authors verified via arXiv API this session.
- 2026-08-17 (resurfaced in today's RSS batch; accessed 2026-11-16) — Longfei Fang, Mingqing Zhai,
  Yuhan Zhang, "The Brualdi–Hoffman–Turán problem for odd wheels: Resolving a conjecture of Yu, Li
  and Peng" — https://arxiv.org/abs/2608.16127 — resolves a research-level (not decades-old-named)
  spectral-graph-theory conjecture for odd-wheel-forbidding graphs. Below the landmark bar (narrow
  sub-conjecture, not a long-standing famous problem). Abstract/authors verified via arXiv API
  this session.
- 2026-11-03 — Olivia Aubone, José Iovino, "Every obstruction to noncontextual hidden variables is
  finite: well-founded refutations in infinitary real-valued logic" —
  https://arxiv.org/abs/2611.05656 — axis-4 quantum-foundations result on contextuality
  obstructions, in infinitary real-valued logic. Below bar (a general structural theorem, not a
  named-conjecture resolution) but genuinely on-axis foundational content. Abstract/authors
  verified via arXiv API this session.
- 2026-11-13 — Guoxing Ji, "A counterexample to Arveson's finiteness question for subdiagonal
  algebras" — https://arxiv.org/abs/2611.17636 — operator-algebras counterexample (von Neumann
  factor subdiagonal algebras); distinct from the already-tracked Arveson's hyperrigidity
  counterexample (2026-10-19 entry). Below bar (a "question," not a long-standing named
  conjecture, and narrow). Abstract/author verified via arXiv API this session.
- 2026-10-30 — LHCb Collaboration, "Evidence for the decay $B^0\to\mu^+\mu^-$ and improved
  measurements of the decay $B^0_s\to\mu^+\mu^-$" — https://arxiv.org/abs/2611.00230 — first
  single-experiment EVIDENCE (not yet 5σ discovery) for the rare decay $B^0\to\mu^+\mu^-$, plus
  the world's most precise $B^0_s\to\mu^+\mu^-$ measurements; all results consistent with the
  Standard Model (no anomaly). Below bar (evidence-tier, not discovery-tier; no deviation from
  SM). Abstract/authors verified via arXiv API this session.
- 2026-11-11 — Peter Woit's "Not Even Wrong" blog, "The Yang-Mills Publicity Stunt" — two
  independent human write-ups of the OpenAI Yang-Mills Lean proof named but not yet independently
  opened this session: Martin Hairer (Fields Medalist), https://github.com/hairer/humanise-yang-mills;
  Scott Armstrong, https://github.com/scottnarmstrong/yang-mills-informalization. Chase next
  session (see the Yang-Mills trend's notes for full context).
- 2026-11-13 — "A Statement on Sharing Research Results Produced by AI Companies in Theoretical
  High-Energy Physics" — https://hep-open-release.org/ — a governance/advocacy statement (not
  itself a research result) calling for open release of AI-company physics results, signed by 39
  initial signatories (Edward Witten, Juan Maldacena, Michael Peskin, Cumrun Vafa, David Tong) plus
  216 further signatories. Axis-5 AI-watch-lane vetting-status signal, directly relevant to the
  OpenAI Yang-Mills trend's release-practice debate (Woit cites it the same day). Opened directly
  via `WebFetch` this session; new source staged in SOURCES.md.
- 2026-12-03 — https://arxiv.org/abs/2612.04015 — Thomas Lam, "The amplituhedron is a ball": proves
  the tree amplituhedron for the physical case $m=4$ (Arkani-Hamed–Trnka's 2013 construction
  encoding scattering amplitudes in planar N=4 SYM) is a closed ball — resolving a stated topological
  conjecture about the object. Below this ledger's landmark bar: the amplituhedron program is only
  ~13 years old (<15-year threshold), despite being well-known across combinatorics/hep-th. Strong
  single-author result (a leading combinatorialist); also added to `study_shelf`. Abstract/authors/
  date verified via direct arXiv fetch this session (hep-th daily-tier sweep).
- 2026-12-03 — https://arxiv.org/abs/2611.40306 — Vladimir Chernov, Rustam Sadykov, "A counterexample
  to Manturov's connected-sum conjecture": an explicit 9-crossing Gauss-word counterexample (GPT-6
  Astra-credited) to Manturov's conjecture that his parity-projection map respects connected sums of
  virtual knots. Below bar (conjecture's age/fame not established; narrow knot-theory technical
  question). Abstract/authors verified via direct arXiv fetch this session (math.GT title-triage).
- 2026-12-03 (hexagonmath, AI-generated, BATCH PRODUCERS individual pick) —
  https://hexagonmath.org/2612.00277 — Qiyuan Gu (GPT-6 Astra; "Human understanding: no parts"), "On
  Erdős Problem 1152": claims an affirmative, strengthened answer (the $o(n)$-degree case of
  almost-everywhere Lagrange-interpolation divergence). Below bar (not a long-standing celebrated
  named conjecture by this ledger's definition; zero human understanding disclosed). First posted to
  erdosproblems.com/Zenodo per the paper's own provenance note — flag erdosproblems.com as a possible
  future source-discovery candidate if it recurs. Opened via `WebFetch` this session.
- 2026-12-03 (hexagonmath, AI-assisted, BATCH PRODUCERS individual pick) —
  https://hexagonmath.org/2612.00280 — Tyler B. Hughes (human-directed; Claude + Codex), "Proof of
  Hajnal's Conjecture [2022] and Reshetnikov's Floor Formula": proves the converse direction of
  Hajnal's 2022 "Layman permutations" conjecture, Lean-verified (112 declarations). Below bar (the
  conjecture is only ~4 years old, far short of the 15-year threshold); "No human mathematician has
  yet refereed the proof" per the page itself. Opened via `WebFetch` this session.
- 2026-12-03 (hexagonmath, AI-generated, BATCH PRODUCERS individual pick, EXTREME caution) —
  https://hexagonmath.org/2612.00275 — Ryo Nishimura ("Human understanding: no parts"; Claude Fable
  5.2 + GPT-6.2 Astra), "A proof of the van Geemen-van der Geer conjecture on the base locus of
  $\Gamma_{00}$": claims to characterize Jacobians among indecomposable principally polarized
  abelian varieties of dimension $\ge4$ via the base locus of $\Gamma_{00}$. The underlying
  conjecture (van Geemen–van der Geer 1986) is ~40 years old but no celebrated/independent-expert-
  engagement signal found this session — held below bar, flagged for a promotion check if expert
  commentary surfaces. Page states no human expert has checked the proof. Opened via `WebFetch`
  this session.
- 2026-12-03 — https://arxiv.org/abs/2607.14569 — Anubhav Chaturvedi, "No Finite NPA Level
  Characterizes the Complete Quantum Set in the Simplest Bell Scenario": proves no finite level of
  the Navascués–Pironio–Acín hierarchy (2007/2008, ~18 years) exactly characterizes the quantum
  correlation set even in the minimal CHSH-type Bell scenario — a question that "has remained open"
  since the hierarchy's introduction. Published, and covered independently by The Quantum Insider
  (2026-12-02, trade-press, not quite the Quanta/SciAm/Nature-News tier this ledger treats as
  "celebrated"). Axis-4 (quantum foundations) — held at queue rather than seeded pending a stronger
  independent-engagement signal; candidate for promotion if expert commentary appears. Verified via
  `tvly search` + INSPIRE-HEP/arXiv this session (axis-4 PRL/INSPIRE sweep).
- 2026-12-03 — https://arxiv.org/pdf/2603.21822 (PRL accepted: https://journals.aps.org/prl/accepted/10.1103/8k2b-hgc3)
  — "Self-dual gravity from higher-spin theory": shows self-dual gravity with a cosmological
  constant emerges as the unique rigid part of higher-spin interactions. Axis-2 (theoretical physics)
  — genuinely on-axis structural result but not a named-conjecture resolution; below bar. Verified
  via `tvly search` this session (today's PRL RSS sweep).
- 2026-12-03 (hexagonmath batch, below-bar, not individually evidenced — BATCH PRODUCERS catalog
  pointer) — a further ~45-item same-day hexagonmath `/rss/all` batch (today's full daily batch,
  Dec 2 19:15 UTC -> Dec 3 05:15 UTC) triaged by title; one item individually promoted to a new seed
  trend (the invariant-subspace-problem counterexample, above) and four more individually queued
  (above); the rest bundled to `logs/results_catalog.md` under the hexagonmath producer line.
- 2026-12-17 — Hieronymi, Walsberg, "A proof of Miller's conjecture" — https://arxiv.org/abs/2612.28259
  — proves the Miller conjecture on first-order expansions of the real field (open core satisfies a
  maximal generalization of o-minimality when the expansion does not define the integers), answering
  a question of Hieronymi and Miller. Axis-1. Below bar: a specific technical conjecture in
  model-theoretic tameness, age/fame not independently corroborated this session (the broader
  open-core research program traces to Miller-Speissegger 1999, but this exact named conjecture's
  own posing date is unclear). Abstract + authors verified via direct arXiv API fetch this session
  (math.LO full-abstract Amendment J pass).
- 2026-12-17 — Bodirsky, Hubička, Konečný, "A counterexample to the Ramsey expansion conjecture" —
  https://arxiv.org/abs/2612.28215 — constructs a relational finitely bounded strong amalgamation
  class with no precompact Ramsey expansion, disproving the (finite) Ramsey expansion conjecture
  posed by Nguyen Van Thé (~2013, structural Ramsey theory). Axis-1. Below bar: ~13 years old, short
  of the 15-year domain-cadence floor, and a specialized model-theory/combinatorics sub-area without
  independent expert engagement confirmed this session. Abstract + authors verified via direct arXiv
  API fetch this session (math.LO full-abstract Amendment J pass).
- 2026-12-16 — Paolini, "A solution to the Haar measure problem" — https://arxiv.org/abs/2612.27021
  — resolves a cardinal-invariant question (posed by Przeździecki-Szewczak-Tsaban 2017) about the
  Haar Measure Problem. Axis-1. Below bar: the named problem is only ~9 years old. Abstract + author
  verified via direct arXiv API fetch this session (math.LO full-abstract Amendment J pass).
- 2026-12-17 — "A half-integer power of the fine-structure constant resolves the helium
  ionization-energy anomaly" — https://arxiv.org/abs/2612.29281 — a theoretical QED calculation
  (order $m\alpha^{15/2}$ two-photon-exchange contribution) that closes a 9-sigma gap between measured
  and predicted $2\,^3S_1$ ionization energies in $^4$He/$^3$He, previously prompting proposals of new
  electron-electron forces. Axis-3 (phenomenological physics, anomaly resolution) — below bar: a
  theory-side calculation, not an independent new measurement/confirmation; not yet reviewed by the
  precision-QED community this session. Abstract verified via direct arXiv API fetch this session
  (hep-ph category-rotation title-triage).
- 2026-12-18 — AxiomMath, "Enumerative Combinatorics, Formalized in Lean" — axiommath.ai/research/ —
  a Lean formalization of the main text of both volumes of Richard Stanley's "Enumerative
  Combinatorics." Axis-5 (formalized mathematics, WATCH) — below bar: a formalization of an existing
  textbook, not a new result. Verified live via `tvly extract` on `axiommath.ai/research/` this
  session (the direct-`curl`/`WebFetch` JS-shell-only failure persists a 2nd consecutive occurrence,
  now heal-owed — `tvly extract` is the confirmed working method, recorded in SOURCES.md).
- 2026-12-18 — Vals AI (Autoform-Hard benchmark), GPT-6.2 Astra produced a Lean proof that no graded
  domain has Gelfand-Kirillov dimension strictly between 2 and 3 — a 2006 theorem of Agata
  Smoktunowicz, apparently never previously formalized — vals.ai/blogs. Axis-5 (formalized
  mathematics, WATCH) — below bar: formalization of an existing (20-year-old) theorem, not a new
  result; AI-benchmark self-disclosure, unrefereed. Verified via `tvly extract` on `vals.ai/blogs`
  this session.
- 2026-12-28 — https://arxiv.org/abs/2612.39388 — Catalin Badea, Ryan O'Loughlin, "On the third
  problem of Halmos: a counterexample with annular spectrum": a negative answer to the "inverse
  problem" of Paul Halmos's famous "Ten Problems in Hilbert Space" (Bull. AMS, 1970 — 56 years
  old). Flagged prominently: Halmos's Ten Problems is a celebrated benchmark list in operator
  theory (comparable in stature within its subfield to Smale's problems, already treated as
  landmark-adjacent elsewhere on this ledger), but no independent/celebrated-beyond-subfield
  engagement signal found this session — held below the landmark bar pending that signal (age
  alone is insufficient per AGENTS.md). Abstract/authors verified via direct arXiv API fetch this
  session (math.FA category-rotation title-triage).
- 2026-12-28 — https://arxiv.org/abs/2612.39869 — Federico Caucci, Jinhyung Park, "Counterexamples
  to Mukai's conjecture on syzygies of algebraic varieties": disproves Mukai's syzygy conjecture
  (mid-1990s) in every dimension $\ge2$. Below bar (no independent-engagement signal found this
  session; a technical algebraic-geometry conjecture, fame within subfield only). Abstract/authors
  verified via direct arXiv API fetch this session (math.AG category-rotation title-triage).
- 2026-12-28 — https://arxiv.org/abs/2612.40299 — Zhiqiang Xu, Zili Xu, "Counterexamples to a
  Conjecture of Marcus, Spielman, and Srivastava on Mixed Characteristic Polynomials": disproves a
  conjecture of the Kadison-Singer-problem solvers (MSS, ~2013) on which scalar families maximize
  the largest root of a mixed characteristic polynomial. Below bar (conjecture under 15 years old).
  Abstract/authors verified via direct arXiv API fetch this session (math.FA category-rotation
  title-triage).
- 2026-12-28 — https://arxiv.org/abs/2612.39483 — MohammadTaghi Hajiaghayi, Mahdi JafariRaviz,
  "Deterministic Graph Isomorphism in $n^{o(\log n)}$ Time": improves the authors' own prior
  $n^{O(\log n)}$ bound; a technical refinement, not a resolution of the open P-vs-GI question and
  not independent of Babai's 2015 quasipolynomial landmark (already resolved, not reopened). Below
  bar. Abstract/authors verified via direct arXiv API fetch this session (cs.DS standing-lane
  title-triage).
- 2026-12-28 (hexagonmath, BATCH PRODUCERS individual pick) — https://hexagonmath.org/2612.09996v1
  — "Diffeomorphisms of arbitrary finite smoothness violating Shub's entropy conjecture": claims a
  $C^r$ counterexample, for every finite $r$, to Michael Shub's 1974 entropy conjecture (already
  known false for merely-continuous/non-smooth maps since Shub–Williams 1975; this claims the
  stronger finite-smoothness case). Below bar (hexagonmath unrefereed-preprint caution tier, no
  outside engagement found this session) but flagged — Shub's conjecture is a named, 50+-year-old
  landmark question in dynamical systems if the finite-smoothness case is genuinely new. Title/
  abstract opened via `curl` this session (today's `/rss/all` batch triage).
- 2026-12-28 (hexagonmath, BATCH PRODUCERS individual pick) — https://hexagonmath.org/2612.09988v1
  — "Answers to six questions of Peres, Schramm and Steif on dynamical percolation on trees":
  claims to resolve all six open questions posed by Peres, Schramm and Steif on dynamical
  percolation. Below bar (subfield-technical, no outside engagement found this session). Title/
  abstract opened via `curl` this session.
- 2026-12-28 — DMRadio/CAL (Cal Axion LC) axion dark-matter experiment (Ben Safdi, UC Berkeley;
  part of the DMRadio collaboration) — WATCH item, AI-tooling not a result: per
  `anthropic.com/research` ("Will Claude discover dark matter?", posted 2026-12-22, opened directly
  this session, closing the W52-flagged coverage gap), Claude wrote a finite-element simulation
  package used to optimize the CAL detector design, roughly halving its projected cost; NO
  detection/measurement reported (the post's own framing: "Claude won't find dark matter for us").
  Axis-5 WATCH (AI-assisted experiment engineering, not a physics result) — note the assistance,
  do not track the AI method; flag DMRadio/CAL as a candidate axis-3 Experiments-block facility
  (same class as LZ/DUNE) if/when it reports an actual physics result — a CAL-Pathfinder prototype
  is expected to first run in early 2027.
- 2026-12-29 (hexagonmath, BATCH PRODUCERS individual pick) — Sayed Barez, "A Negative Answer to
  the Generalized Andrews-Curtis Conjecture" — https://hexagonmath.org/2612.10896 — constructs,
  for each $r\geq1$ and $n\geq\max\{2,r\}$, a finitely presented perfect group of weight $r$ with
  infinitely many Andrews-Curtis classes of normally generating $n$-tuples, refuting the
  GENERALIZED Andrews-Curtis conjecture of Borovik, Lubotzky and Myasnikov. Axis 1 (group theory).
  Below the landmark bar: this is a variant/generalization posed by three named mathematicians
  (not independently dated this session, but evidently more recent than the original 1965
  Andrews-Curtis conjecture itself, which REMAINS open and is unaffected by this result); no
  outside engagement found this session; hexagonmath unrefereed-preprint caution tier. Title/
  abstract opened via `curl` this session (today's `/rss/all` batch triage).
- 2026-12-29 — Duc A. Hoang, "Maximum Independent Set in Even-Hole-Free Graphs in Polynomial Time"
  — https://arxiv.org/abs/2612.42143 — resolves the long-open complexity status of Maximum
  Independent Set on even-hole-free graphs (previously only a quasipolynomial-time algorithm was
  known) with a genuine polynomial-time algorithm. Axis 4 (algorithmic graph theory/complexity).
  Below the landmark bar for now: a strong algorithmic result on a long-studied open problem, but
  fame/age beyond its own subfield and independent engagement not established this session —
  flag for a dormancy-probe-style fame/engagement check next session. Abstract + author verified
  via the arXiv API this session (cs.CC/cs.DS standing-lane title-triage, Amendment U).
- 2026-12-29 — Aryeh Lev Zabokritskiy, "Rainbow matchings in random families, resolving the
  Aharoni-Berger conjecture for almost all families" — https://arxiv.org/abs/2612.43370 — proves
  that, for a uniformly random family of $n$ perfect matchings on disjoint $2n$-vertex sets, a
  rainbow matching of the FULL size $n$ (not just the conjectured $n-1$) exists with probability
  $1-e^{-cn^2}$, even after adversarial perturbation. Axis 1 (combinatorics). Below the landmark
  bar: an almost-all/probabilistic result, not a resolution of the (still-open, worst-case)
  Aharoni-Berger conjecture itself. Abstract + author verified via the arXiv API this session
  (math.NT/CO/PR/RT baseline title-triage).
- 2026-12-29 — Scott Armstrong, Ahmed Bou-Rabee et al. (AxiomProver-assisted AI-agent session,
  Dec 12-13 2026), "Fluctuations and curvature in planar first-passage percolation" (+ companion
  growth-model and directed-landscape papers) — https://github.com/scottnarmstrong/FPP-fluctuations
  — EXTREME-significance claim by its own content: a $|z|^{1/3}$ two-sided bound on both the
  standard deviation and the mean-error of first-passage time $T(0,z)$ on $\mathbb{Z}^2$ (i.e. the
  KPZ-predicted $2/3$ variance exponent) for i.i.d. "useful" edge weights with a finite exponential
  moment, plus a $C^2$ limit-shape with positive Hölder curvature and a directed-landscape scaling
  limit. If correct this would resolve one of the most famous open problems in probability theory
  (the FPP/KPZ fluctuation-exponent conjecture, open since the 1960s-70s). EXTREME caution,
  compounding red flags beyond the usual unrefereed tier: explicitly an AI-agent output from a
  single 2-day session, "proposed proofs written by an AI research agent," "No part of this work
  has been refereed by human mathematicians" per the repo's own disclosure; the Lean checks verify
  only that the code compiles and matches frozen statement anchors, NOT that the Lean statements
  match the 117-page planar paper's actual mathematical content; zero independent engagement found
  this session; no arXiv posting located. Found via Gil Kalai's blog round-up (intake only);
  GitHub repo opened directly via `WebFetch` this session. Candidate new self-publication source
  (see SOURCES.md → Discovered-source candidates).
- 2026-12-29 (unverified — via Gil Kalai's "Updates: December 9-23, 2026" blog round-up,
  https://gilkalai.wordpress.com/2026/12/25/updates-december-9-december-23-2026/, opened directly
  this session; individual primaries below NOT independently opened this session, flagged for next
  session's chase) — a cluster of claimed advances named in the round-up not yet captured on this
  ledger: Kaiyi Zhang, a subexponential discrete-logarithm algorithm on elliptic curves over
  $\mathbb{F}_q$ (axis 1, cryptography/number theory — check against the already-tracked "Google
  Cogentic unconditional classical factoring/discrete-log" trend for overlap); a Claude-produced
  improvement to the polytope-graph-diameter upper bound, $\Delta(d,n)\le n^{O(\sqrt{\log d})}$
  (axis 1 — check against the already-tracked "OpenAI's claimed disproof of the polynomial Hirsch
  conjecture" trend); [RESOLVED 2026-12-30 — see "Advances in poset linear-extension theory" above:
  Chan's roadmap (hexagonmath 2612.01981v2) and Heilman's AI-generated completion (hexagonmath
  2612.02085v1) opened directly and appended there as evidence, with the heaviest caution given
  Chan's own "we claim no credit" disclaimer] Chan's roadmap + Heilman's manuscript claims on the
  $1/3$-$2/3$ conjecture for posets width $\le5$/$\ge30$; Song and Zhang, an $O(r^{1/3}\log^7(2r))$ bound on deterministic
  communication complexity for the log-rank conjecture (axis 4); Qiyuan Gu, a lattice
  sphere-packing density claim $n^{3-o(1)}\cdot2^{-n}$ in high dimensions (axis 1); a reader-claimed
  (not the post author's) counterexample to Kalai's 1974 full cascade conjecture, with Lean
  verification, at github.com/wispiANt/lean-proofs. None of these independently verified this
  session — flagged prominently for next session rather than left in report prose only (capture
  discipline).
- 2026-12-29 — Roger Hu, "PA ⊢ LT: Reflection-Principle Equivalences for Laver Tables under
  n-Huge Cardinals" (Dec 13-14 2026 manuscript, AI-generated) —
  https://github.com/Rogerhu12/math-preprints/tree/main/laver-tables — claims, for the assertion
  LT that least periods of Laver tables are unbounded, a provable equivalence between "PA ⊢ LT" and
  arithmetic reflection statements for ZF/ZFC plus a weak-amenability axiom, and separately for
  ZFC plus an $n$-huge-cardinal axiom scheme — NOT a simple "natural ZFC-independent statement"
  (correcting the looser framing this was found under in a community round-up). Axis 1 (set
  theory/logic). Below bar: AI-generated, unrefereed, "awaits independent expert review" per its
  own README, niche technical scope. GitHub repo opened directly via `WebFetch` this session.
- 2026-12-29 — Yu Feng, "Polynomial decay of the one-arm probability for critical percolation in
  dimensions three and higher" — https://arxiv.org/abs/2612.24674 — proves a polynomial decay rate
  for the one-arm probability of critical bond percolation on $\mathbb{Z}^d$ for $3\le d\le10$
  (previously known only for $d=2$ and $d\ge11$); builds on Benjamini-Kalai-Schramm. Axis 1
  (probability). Below bar: closes a specific technical gap in a well-studied problem, not a named
  conjecture's full resolution. Found via Gil Kalai's blog round-up (intake only); abstract +
  author independently verified via the arXiv API this session.
- 2026-12-29 — Ilan Doron-Arad, Elchanan Mossel, "The Three-Body Problem is Computationally Hard"
  — https://arxiv.org/abs/2612.22767 — proves PSPACE-hardness for predicting future positions in
  the Newtonian three-body problem. Axis 2/4 (physics-complexity interface). Below bar: a notable
  new complexity result, not a named-conjecture resolution; no independent engagement found this
  session. Found via Gil Kalai's blog round-up (intake only); abstract + authors independently
  verified via the arXiv API this session.
- 2026-12-29 — Aleksey Lopez, Pablo Soberón, "Asymptotically sharp bounds for the number of
  Tverberg partitions" — https://arxiv.org/abs/2612.22686 — proves a lower bound $((r-1)!)^d\cdot
  e^{-Cdr}$ on the number of Tverberg partitions (Sierksma's conjecture asks for the sharp
  $((r-1)!)^d$, which remains open). Axis 1 (combinatorial geometry). Below bar: asymptotic
  progress, not the exact conjecture. Found via Gil Kalai's blog round-up (intake only); abstract
  + authors independently verified via the arXiv API this session.
- 2026-12-29 — Elizaveta Iarovikova et al. (8 authors), "The Erdős matching conjecture for large
  $n$" — https://arxiv.org/abs/2612.23446 — proves the 1965 Erdős matching conjecture for all
  uniformities/matching-number parameters once $n$ is sufficiently large. Axis 1 (extremal
  combinatorics). Below bar: a "for large $n$" case, not the conjecture for all $n$; a famous,
  long-studied conjecture, so flagged for a fame/engagement recheck once any commentary appears.
  Found via Gil Kalai's blog round-up (intake only); abstract + authors independently verified via
  the arXiv API this session.
- 2026-12-29 — Thomas Karam, "A rank on order-4 tensors and exponentially small density for
  subsets of $\mathbb{Z}_4^n$ without 4-term progressions" — https://arxiv.org/abs/2612.27199 —
  proves $|A|\le 3e^{-n/200}\cdot4^n$ for 4-AP-free subsets of $\mathbb{Z}_4^n$, addressing Problem
  P4 of the Pach-Palincza list. Axis 1 (additive combinatorics). Below bar: a specific quantitative
  bound, not a named landmark conjecture. Found via Gil Kalai's blog round-up (intake only);
  abstract + author independently verified via the arXiv API this session.

## source_rotation

Append-only coverage log MOVED to `logs/source_rotation.md`. Each run APPENDS one dated line
THERE and reads only the recent tail (~7 days) — do not write scans into TRENDS.md.

## strategy_notes

Append-only strategy log MOVED to `logs/strategy_notes.md`. Runs APPEND dated entries
THERE and read only the recent tail (~10 entries) — do not write strategy notes into
TRENDS.md. Curator scope input and vetoes also live there.

## study_shelf

Single strong items worth knowing, newest first (format: `date — [name](url) — one line of
why`). The trend bar does NOT apply here; opened primary sources only.

- 2026-12-31 (shelf-added 2027-01-01) — [OpenAI's "arithmetic tensor curve" claim of the grand Riemann hypothesis and generalized Ramanujan conjecture for GL_n](https://github.com/openai/math/blob/main/preprints/The-arithmetic-tensor-curve-December-30-2026/VII/paper.pdf) —
  a 29-paper claim of the FULL grand RH and generalized Ramanujan conjecture for every unitary
  cuspidal automorphic representation on GL_n over every number field, part of a 4-day, 4-family
  OpenAI disclosure (Dec 28-31) that also claims stable unforced-3D-Navier–Stokes blowup and a
  vacuum cosmic-censorship counterexample — whatever its eventual fate, the single largest
  mathematical claim batch this ledger has logged from one source in one week; worth knowing the
  scale even pending any vetting.
- 2026-12-15 (shelf-added 2026-12-31) — [GWTC-6.0: the final O4 gravitational-wave catalog](https://arxiv.org/abs/2612.23563) —
  100 new LIGO-Virgo-KAGRA events (cumulative ~490), including the first gravitational-wave-only
  Hubble-constant measurement more precise than the original GW170817 standard siren — a landmark
  dataset update for any physicist tracking multi-messenger cosmology.
- 2026-12-29 (shelf-added 2026-12-30) — [Verification of Lean proofs of the Birch and Swinnerton-Dyer and Sato-Tate conjectures for abelian varieties over number fields](https://math.mit.edu/~drew/full-bsd/) —
  Andrew Sutherland's (MIT) completed multi-kernel Lean verification of OpenAI's full-BSD claim:
  all 88 of 88 checks now pass across all eleven comparator challenges, every one depending only
  on Lean's three standard axioms — the single strongest formal-verification signal this ledger
  has on file for its biggest-magnitude tracked claim, worth following even though the page itself
  states this does not settle whether the statements match the Clay Institute's problem or whether
  the mathematics is correct.
- 2026-12-14 (shelf-added 2026-12-30) — [A finite roadmap to the 1/3–2/3 conjecture](https://hexagonmath.org/2612.01981v2) —
  Swee Hong Chan's human-authored reduction of order theory's ~58-year-old 1/3–2/3 conjecture to a
  finite remaining case, paired with Steven Heilman's wholly AI-generated manuscript claiming to
  close that case — worth knowing given the conjecture's fame, but read with the heaviest caution
  this ledger applies: Chan himself explicitly disclaims credit for the two load-bearing
  computations the completion depends on.
- 2026-12-12/13 (shelf-added 2026-12-29) — [Fluctuations and curvature in planar first-passage percolation](https://github.com/scottnarmstrong/FPP-fluctuations) —
  an AI-agent-produced claim, under NYU probabilist Scott Armstrong's name, of the $|z|^{1/3}$
  fluctuation exponent (the KPZ-predicted $2/3$ variance scaling) for first-passage percolation —
  one of probability theory's most famous open problems, unresolved since the 1960s-70s — worth
  knowing regardless of outcome: zero human refereeing per the repo's own disclosure, and the Lean
  checks verify only code-compiles-and-matches-anchors, not that the formal statements match the
  117-page paper's actual mathematical content.
- 2026-12-25 (shelf-added 2026-12-28) — [The strong Birch and Swinnerton-Dyer conjecture for elliptic curves over ℚ](https://raw.githubusercontent.com/openai/math/main/preprints/The-strong-Birch-and-Swinnerton-Dyer-conjecture-for-elliptic-curves-over-Q-December-25-2026/paper.pdf) —
  OpenAI's claimed proof of the COMPLETE Birch–Swinnerton-Dyer conjecture (exact leading-coefficient
  formula, not just rank equality) for every number field — the single most consequential claim
  this radar tracks, with a live independent Lean-kernel verification by Andrew Sutherland (MIT)
  already underway (math.mit.edu/~drew/full-bsd, 70/88 checks passed at fetch time) — worth
  watching this verification complete regardless of outcome.
- 2026-12-19 (shelf-added 2026-12-24) — [Birkhoff's retrograde orbit conjecture in the planar circular restricted three-body problem](https://arxiv.org/abs/2612.32098) —
  a claimed full proof of George Birkhoff's 1915 conjecture on the three-body problem, a 111-year-old
  question with a real history of partial results from major symplectic geometers (Hofer–Wysocki–
  Zehnder among them) — worth knowing regardless of outcome, as classical-mechanics landmarks this
  old and this well-engaged are rare.
- 2026-12-20 (shelf-added 2026-12-23) — [Testing isomorphism of finite groups in time polynomial in the group order](https://arxiv.org/abs/2612.33273) —
  Qiao and Zhang's claimed polynomial-time algorithm for the Group Isomorphism Problem, open since
  the 1970s and a canonical hard case in algebraic algorithms alongside graph isomorphism — worth
  watching regardless of outcome, given the magnitude of the claim and its total lack of
  independent scrutiny so far (3 days old, unrefereed).
- 2026-12-18 (shelf-added 2026-12-22) — [A Frontier de Sitter model in M theory](https://arxiv.org/abs/2612.30255) —
  De Luca, Silverstein, and Torroba's AI-assisted (OpenAI "GPT-Ada") construction of a metastable
  de Sitter vacuum in M-theory, targeting a Nobel-linked, 20+-year-contested problem; drew immediate
  public skepticism from a leading string-landscape critic (Peter Woit) the same week — a story
  worth watching for the physics community's technical reaction, not the AI angle alone.
- 2026-12-19 (shelf-added 2026-12-21) — [OpenAI's claimed proof of the full BSD rank conjecture over ℚ](https://github.com/openai/math/blob/main/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/paper.pdf) —
  if it holds up, the single most significant claim this radar has tracked: a Clay Millennium Prize
  Problem, wholly AI-generated and completely unrefereed — a researcher should know this story is
  developing even while treating the mathematics itself as entirely unverified.
- 2026-12-18 (shelf-added 2026-12-21) — [An exact solution to the three-dimensional Ising model](https://arxiv.org/abs/2612.31314) —
  a claimed resolution of one of statistical mechanics' most famous open problems (exactly solvable
  since Onsager's 2D case in 1944, open in 3D for 80+ years) — EXTREME caution, unrefereed, but a
  researcher in this field would want to be watching this claim regardless of its eventual fate.
- 2026-12-15 (shelf-added 2026-12-17) — [Verification of OpenAI's abc conjecture proof](https://math.mit.edu/~drew/abc/) —
  Andrew Sutherland's (MIT) independent multi-kernel Lean verification of OpenAI's abc-conjecture
  proof: all four named challenges pass every check, on standard axioms only — the single clearest
  piece of outside verification yet on the busiest, most contested claim-cluster this ledger tracks.
- 2026-12-13 (shelf-added 2026-12-17) — [Absolutely Exotic Stein Domains and the Smooth Four-Dimensional Poincaré Conjecture](https://arxiv.org/abs/2612.24357) —
  Selman Akbulut, Anar Akhmedov, and Eylem Zeliha Yildiz build genuinely new exotic-4-manifold
  mathematics directly atop the Alpöge–Claude exotic-four-sphere construction — the first
  engagement by a senior, track-recorded expert in exactly this subfield with either side of this
  ledger's smooth-4D-Poincaré-disproof story.
- 2026-12-10 (shelf-added 2026-12-16) — [The p-local stable Adams conjecture](https://www.math.jhu.edu/~nitu/papers/2026-Kitchloo-The-p-local-stable-Adams-conjecture.pdf) —
  Nitu Kitchloo closes a 63-year-old, 45-year-error-ridden saga (Adams 1963; Seymour's proof
  withdrawn; Friedlander's 1980 proof flawed; a 2022 Annals repair retracted 2025); independently
  Lean-certified by AxiomMath's AxiomProver, which built the needed theory from scratch and caught
  8 real issues in the manuscript before passing.
- 2026-12-14 (shelf-added 2026-12-16) — [On the Whitehead asphericity conjecture](https://arxiv.org/abs/2612.22493) —
  Bartholdi, Ionin, Kuzminskiy, and Mikhailov resolve one of algebraic topology's oldest and most
  famous open problems (Whitehead, 1941); a day later Sadofschi Costa's Lean-formalized resolution
  of the Casacuberta–Dicks conjecture builds directly on it.
- 2026-12-14 (shelf-added 2026-12-15) — [A motivated explanation of the negative solution to the
  invariant subspace problem](https://arxiv.org/abs/2612.21477) — Terence Tao's own technical
  exposition of the
  claimed Hilbert-space invariant-subspace-problem counterexample (originally posted by Anthropic,
  2026-12-03), walking through the intuition and strategic choices behind the construction; the
  strongest independent-engagement signal this ~90-year-old landmark claim has received so far.
- 2026-12-14 — [Reading OpenAI's Proof of the abc Conjecture: Arithmetic Tensor Geometry and the
  Interplay of Addition and Multiplication](https://hexagonmath.org/2612.01760) — Tokuhiro Eto's
  same-day independent reading of OpenAI's claimed abc-conjecture proof, explaining its "arithmetic
  tensor geometry" method via the Mason–Stothers-theorem analogy, giving an explicit low-degree
  example that already exceeds the classical one-third barrier, and reporting an independent
  rebuild/re-check of the Lean formalization by a second kernel — exactly the kind of close,
  substantive independent engagement a frontier number theorist should read while this claim is
  fresh. See the matching new seed trend above.
- 2026-12-09 — [AI Comes for Quantum Field Theory, Partially Solving Yang-Mills Millennium
  Problem](https://www.quantamagazine.org/ai-comes-for-quantum-field-theory-partially-solving-yang-mills-millennium-problem-20261209/)
  — Charlie Wood's Quanta feature on the OpenAI/Anthropic Yang–Mills constructions, with on-record
  assessments from Kasia Rejzner, Antti Kupiainen, and Roland Bauerschmidt — the single best
  general-audience-but-technically-careful synthesis of where the Yang–Mills Millennium-problem
  story actually stands, complementing the sharper critical readings already tracked on the
  matching trend above.
- 2026-12-08 (shelf-added 2026-12-11) — [How OpenAI Proved Parity $\notin$ QAC$^0$ and the State of
  Quantum Circuit Complexity](https://arxiv.org/abs/2612.13040) — Grier, Morris, and Vasconcelos's
  self-contained exposition of OpenAI's resolution of Cristopher Moore's 27-year-old parity/QAC$^0$
  conjecture, with new consequences for quantum pseudorandomness and classical simulation and a
  frank "how close were humans to the proof" retrospective — exactly the kind of independent
  academic digestion of an AI math claim a frontier researcher in quantum complexity should read.
  See the matching new seed trend above.
- 2026-12-07 (shelf-added 2026-12-10) — [Convex bodies saturate the hot spots ratio in high dimensions](https://hexagonmath.org/2612.00650v2) —
  Santiago Pineda Montoya resolves De Dios Pont–Hsu–Taylor's convex-domain hot-spots-ratio
  conjecture outright, with an explicit construction exceeding ratio 8/5 — a clean, fully-worked
  spectral-geometry result adjacent to (but distinct from) this ledger's tracked Atar–Burdzy
  hot-spots counterexample; unrefereed hexagonmath preprint, PDF read directly this session.
- 2026-12-04 (shelf-added 2026-12-09) — [On the OpenAI resolution of the quasitrace problem for C*-algebras](https://arxiv.org/abs/2612.08292) —
  Bruce Blackadar (the quasitrace conjecture's own namesake) and Mikael Rørdam present, in 32 clean
  pages, the AI-generated proof that a type II$_1$ AW*-factor need not be a W*-algebra — a rare,
  genuinely readable human exposition of an AI math claim, from two of the only people on Earth
  qualified to write it. See the matching trend update above.
- 2026-12-08 (shelf-added 2026-12-08) — [Perspectives on Bost, Baum–Connes, Farrell–Jones, Novikov, and Stable GLR](https://arxiv.org/abs/2612.09636) —
  Wolfgang Lück and Thomas Schick's survey of this operator-K-theory conjecture family, written
  in direct response to OpenAI's September 2026 Baum–Connes/Kaplansky disproofs (see the matching
  new trend above); a rare case of top-tier experts formally engaging an AI math claim in print,
  with new inheritance results of their own — exactly the kind of primary a frontier researcher
  tracking this story should read.
- 2026-12-04 — [First measurements of quantum entanglement between Z bosons in Higgs decays](https://arxiv.org/abs/2603.26463) —
  ATLAS's own peer-reviewed (PRL 137, 111804) abstract calls these "the first measurements of
  quantum entanglement between spins in pairs of Z bosons," extending collider entanglement
  measurements from spin-½ (top quarks) to spin-1 for the first time; CMS independently confirms
  at >6σ (see TRENDS.md trend above) — exactly the kind of concrete, well-vetted, peer-reviewed
  axis-3/4 crossover result a frontier physicist should know about.
- 2026-12-04 — [Quantum unique ergodicity and the critical crossover for 1-d Gaussian band matrices](https://arxiv.org/abs/2611.15085) —
  Ghosal (U Chicago) and Remy confirm, for a specific band-matrix model, the 1991 Fyodorov–Mirlin
  prediction for the Anderson localization-delocalization critical crossover — a real named
  academic co-author, a 302-page proof, and a from-scratch Lean4 formalization that the authors
  say caught and forced repair of gaps in the AI-assisted first draft.
- 2026-12-03 — [The amplituhedron is a ball](https://arxiv.org/abs/2612.04015) — Thomas Lam proves
  the tree amplituhedron for the physical case $m=4$ is a closed ball, settling a stated topological
  question about Arkani-Hamed–Trnka's scattering-amplitude geometry; a clean single-author result
  spanning combinatorics and hep-th, below the trend bar on conjecture age but exactly the kind of
  artifact a frontier researcher should know about.
- 2026-11-30 — [A proof of the Manickam–Miklós–Singhi conjecture](https://arxiv.org/abs/2611.41040) —
  a clean, human-authored resolution of a 38-year-old benchmark extremal-set-theory conjecture,
  with extremal-family uniqueness and a quantitative stability theorem — the kind of ordinary,
  well-executed result this radar's `study_shelf` should surface alongside the AI-disclosure noise.
- 2026-11-24 (shelf-added 2026-12-01) — [Strongly polynomial linear programming](https://github.com/openai/math/blob/main/preprints/Strongly-polynomial-linear-programming-November-24-2026/paper.pdf) —
  a claimed deterministic strongly polynomial-time algorithm for linear programming, answering
  Smale's ninth problem (1998) — open since Megiddo first posed the question in the 1980s.
  Independently engaged the same week by Gil Kalai, who situates it against Khachiyan (1979) and
  Karmarkar (1984) and reports a seminar is being organized to study it. See the matching new seed
  trend above.
- 2026-11-24 (shelf-added 2026-12-01) — [An exponential bound for sunflowers](https://github.com/openai/math/blob/main/preprints/An-exponential-bound-for-sunflowers-November-24-2026/paper.pdf) —
  a claimed full proof of the Erdős–Rado sunflower conjecture (1960), sharpening the 2019
  Alweiss–Lovett–Wu–Zhang near-exponential bound to the fixed-base exponential form Erdős and Rado
  originally asked for. Gil Kalai, who ran Polymath10 on exactly this question, calls it resolved.
  See the matching new seed trend above.
- 2026-08-24 (shelf-added 2026-11-30) — [Three-edge-coloring apex cubic graphs](https://arxiv.org/abs/2608.22870) —
  Inoue–Kawarabayashi–Matsuo–Miyashita–Mohar–Sonobe's proof of Tutte's 1966 Snark Conjecture, via a
  constructive reducibility/discharging procedure that also gives a new, independent proof route to
  the Four Color Theorem. A rare case of a major structural-graph-theory landmark that sat
  uncaptured for ~98 days purely because its title carries no conjecture keyword. See the matching
  new seed trend above.
- 2026-11-26 (shelf-added; event dated 2026-11-25) — [Unconditional Integer Factorization in Time L_N[1/3, O(1)]](https://github.com/google-research/google-research/blob/master/cogentic_research_papers/integer_factorization/paper.pdf) —
  Google Cogentic's claimed removal of all unproven-hypothesis reliance from the fastest known
  rigorous classical factoring bound, closing a 34-year gap (Lenstra–Pomerance 1992) and matching
  the heuristic NFS exponent unconditionally — directly relevant to RSA's security foundations if
  correct. MAXIMUM caution: hours old, wholly AI-generated (a new, first-sighted disclosure
  channel), unrefereed, zero independent engagement yet. See the matching new seed trend above.
- 2026-11-26 (shelf-added; event dated 2026-08-19/2026-10-25) — [A simple construction of smooth counterexamples to the Loewner and Carathéodory conjectures](https://arxiv.org/abs/2610.34036) —
  an explicit, AI-assisted (Alpöge/Smith, Anthropic's Claude) disproof of the 102-year-old
  Carathéodory conjecture and the Loewner conjecture — the last of Osserman's "three obdurate
  conjectures of differential geometry" still open — with an independent, simpler confirming
  construction by Ando–Umehara. A genuine ~99-day capture-leak catch; note the standing
  Guilfoyle–Klingenberg counter-claim (a different regularity class) tracked alongside it. See the
  matching new seed trend above.
- 2026-11-25 (shelf-added; event dated 2026-11-24) — [The matrix multiplication exponent is nine fourths](https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf) —
  OpenAI's claimed exact resolution of the matrix-multiplication exponent ($\omega=9/4$), via a new
  lower bound matching its own already-known upper bound — a surprising REFUTATION of the long-hoped
  $\omega=2$ conjecture, one of the most famous open problems in theoretical computer science.
  MAXIMUM caution: hours old at discovery, wholly AI-generated, unrefereed, zero independent
  engagement yet on the lower bound — but the scale and surprise of the claim belong on a frontier
  researcher's radar now. See the matching new seed trend above.
- 2026-11-24 (shelf-added; event dated 2026-11-23) — [VP ≠ VNP over every field](https://hexagonmath.org/2611.00954v1) —
  a claimed resolution of Valiant's 1979 algebraic-complexity flagship conjecture, discovered by an
  internal Anthropic research Claude model and deposited directly by Anthropic to hexagonmath.
  MAXIMUM caution: AI-generated, unrefereed, no Lean repository link given to check the claimed
  formalization — but the conjecture itself is famous well beyond complexity theory, and a result
  this significant, however provisional, belongs on a frontier-researcher's radar now. See the
  matching new seed trend above.
- 2026-11-23 (shelf-added; events dated 2026-11-20/22) — [A proof of the Riemann Hypothesis](https://alpo.ge/remark.pdf) —
  Levent Alpöge's own announcement, "working with Claude," of a Lean-formalized proof of RH and GRH
  for Dirichlet L-functions, independently Lean-kernel-verified (multiple kernels, zero errors, no
  extra axioms) by Andrew Sutherland (MIT) at https://math.mit.edu/~drew/grh/ — by far the largest
  claim this radar has ever tracked. EXTREME caution: days old, the formalized statement's fidelity
  to true RH/GRH is explicitly NOT yet independently confirmed, and no human has yet published an
  understood, checked account of the ~17-million-line argument. See the matching new seed trend
  above for the full picture, incl. the independent rival (and currently shakier) Masullo attempt.
- 2026-11-23 (shelf-added; event dated 2026-11-20) — [Finite-Time Singularity Formation for the Three-Dimensional Euler Equations](https://cims.nyu.edu/~tristanb/cc.pdf) —
  Alpöge, Buckmaster (2019 Clay Research Award) and Coiculescu's claimed UNFORCED 3D Euler blowup,
  with a companion unforced Navier-Stokes blowup claim (github.com/tristanbuckmaster/navier-stokes)
  — if it holds, a direct resolution of the Clay Millennium Problem; Terence Tao calls the Euler
  paper "technically human-readable" with a clear strategy, see the matching new seed trend above.
  EXTREME caution: unrefereed, days old, an acknowledged un-rebuilt Lean patch outstanding.
- 2026-11-20 — [Claude solves two open problems in the physics of black holes](https://www.anthropic.com/research/claude-black-hole-physics) —
  Anthropic's own disclosure of two Claude-produced results (an abrupt Hawking-Page-type
  transition in weak-coupling N=4 SYM; an exact optimal modular-bootstrap mass ceiling for 3D
  gravity) — worth knowing given the scale of the claims and the same-day independent
  cross-checks reported, but EXTREME caution: unrefereed hexagonmath preprints, same AI-watch
  skepticism tier as every other AI-lab self-disclosure this ledger tracks.
- 2026-11-20 — [Certified Discovery of Quantum Phase Diagrams](https://arxiv.org/abs/2611.25064) —
  Liu, Preskill, and Huang construct an efficient quantum algorithm that outputs a phase diagram
  with a verifiable certificate for every transition, from only a classical Hamiltonian family
  description and unverified reference-state preparations — a genuine, rigorously-certified
  result at the complexity-of-quantum-systems/axis-4 frontier, not an AI-assisted-math claim.
  Opened directly via arXiv this session (quant-ph/cond-mat.str-el title-triage hit).
- 2026-11-19 — [Finite-Time Blowup for Navier-Stokes with Smooth Forcing, Part I](https://arxiv.org/abs/2609.35406) —
  Zhen Lei and Xiao Ren's independent, readable reconstruction of the profile-construction core of
  OpenAI's claimed Navier-Stokes Millennium-Prize proof, by an established Navier-Stokes
  researcher who states plainly "we regard OpenAI's work as a major advance" — worth reading as
  the first real mathematical engagement (not just commentary) with this radar's single biggest
  tracked claim. Opened directly via arXiv this session; found via MathHelm, a new source.
- 2026-11-19 — [Uniform Spectral Gap for the AKLT Model on the Square Lattice](https://hexagonmath.org/2611.00580v1) —
  a claimed resolution of the long-open 2D-square-lattice case of the AKLT spectral-gap conjecture
  (1988); worth knowing about given the problem's fame, but read with EXTREME caution — hexagonmath,
  unrefereed, "Human understanding: no parts." Opened directly via `WebFetch` this session.
- 2026-11-18 — [Power loss for the local Mizohata–Takeuchi estimate on smooth hypersurfaces](https://arxiv.org/abs/2611.22465) —
  Hannah Cairo and five co-authors disprove the local Mizohata–Takeuchi conjectures for the
  paraboloid and sphere, a finer sibling of the general conjecture Cairo already disproved last
  year — worth knowing both for the Fourier-restriction-theory implications and as her second
  landmark result on this ledger. Found via today's mandatory math.CA full-abstract pass
  (title-blind); abstract opened directly via arXiv this session.
- 2026-11-18 — [The Minimal Model Program, formalized in Lean](https://axiommath.ai/research/the-minimal-model-program-formalized/) —
  AxiomMath's claimed ~2.1-million-line Lean formalization of the Minimal Model Program in
  dimensions 2–4, folding in OpenAI's claimed resolution of the remaining 4-dimensional cases —
  worth knowing as a large-scale formalization artifact algebraic geometers will want to
  evaluate, though EXTREME caution applies (new org, no independent verification yet; see new
  seed trend). Opened directly via `WebFetch` this session.
- 2026-11-17 — [DES final-dataset cosmology results](https://arxiv.org/abs/2605.27221) (Dark
  Energy Survey collaboration, combined with DESI + CMB) — an independent flagship survey's own
  analysis finding a ~3σ preference for evolving dark energy over ΛCDM, with the CMB/clumping/
  supernova datasets disagreeing pairwise in a way not traceable to any one of them — essential
  context for the DESI dynamical-dark-energy story now promoted to this ledger's own multi-group
  trend. Discovered via a Quanta/Fermilab-syndicated pointer, arXiv abstract opened directly via
  `WebFetch` this session.
- 2026-11-17 — [Full resolution of the Osserman (1990) conjecture](https://hexagonmath.org/2611.00544v1) —
  a genuine, 36-year-old differential-geometry conjecture (Riemannian manifolds with
  direction-independent Jacobi-operator eigenvalues are flat or locally rank-one symmetric),
  closed by resolving its last remaining algebraic case (Nikolayevsky's 2009 reduction) — worth
  knowing about REGARDLESS of its unrefereed, AI-assisted, single-submitter provenance (see this
  ledger's EXTREME-caution flag on the trend itself): a notable claim researchers in the field
  will likely encounter and want to evaluate independently. Opened directly via hexagonmath
  RSS/`WebFetch` this session.
- 2026-11-16 — [MathHelm](https://mathhelm.org/) (guest-announced on Terence Tao's "What's new") —
  a new nonprofit forum for mathematicians to discuss AI-generated papers (born directly from
  OpenAI's Oct 6 722-manuscript release), open worldwide, real-name registration, no stance for
  or against AI, prohibits using forum content to train AI — worth knowing as new axis-5
  vetting-status infrastructure directly relevant to this ledger's own hype-skepticism tracking
  (same class as the already-tracked mathcommunity.github.io/oai-math-revised). Opened directly
  via the Tao-blog post this session (mathhelm.org itself not independently verified this
  session — staged in SOURCES.md, chase on next sighting).
- 2026-11-16 — [Validation of the OpenAI Yang–Mills construction](https://github.com/yang-mills-group/YM/blob/main/docs/assessment-1.pdf)
  (the shepherding committee, Nov 10) — the actual document resolving this ledger's longest-
  running top-priority chase item: a primary-sourced, precise statement of what the Oct 28 Lean
  submission does and does not establish (weak existence via compactness; no mass gap, no
  uniqueness) — essential reading for anyone following the Yang–Mills Millennium Problem story,
  and a model of how a vetting committee should state scope precisely. Read directly via
  `pdftotext` this session (see the Yang-Mills trend for full context).
- 2026-11-13 — [Euler's 1747 conjecture on sums of integers with restricted prime factors](https://hexagonmath.org/2611.00370v1) —
  a genuine 279-year-old conjecture (Euler to Goldbach, 1747), fully resolved: every integer ≡2
  mod 4 is a sum of two integers whose prime factors are all ≡1 mod 4, closed via quaternionic
  Hecke bounds plus a finite arithmetic certificate — worth knowing as a clean, complete result
  in a session otherwise dominated by partial progress and AI-claimed/unrefereed landmarks.
  Opened directly this session.
- 2026-11-12 — [Osterwalder–Schrader axioms for scalar QED₃ in the Higgs phase](https://hexagonmath.org/2611.00321v1)
  (Goldstein, Guevara) — a rare rigorous constructive-QFT result: verifies the
  Osterwalder–Schrader axioms for the 3D lattice abelian Higgs model in the continuum limit —
  worth knowing as a genuine rigor achievement in a field dominated by non-rigorous/AI-claimed
  results this session; opened directly this session.
- 2026-11-11 — [Cluster Algebras, formalized in Lean](https://axiommath.ai/research/cluster-algebras-formalized-in-lean)
  (AxiomMath) — a Lean library covering the first seven chapters of Fomin–Williams–Zelevinsky's
  "Introduction to Cluster Algebras," continuing AxiomMath's formalization-of-foundational-texts
  pattern (Stacks Project, Weil conjectures, CFSG) — opened directly this session.
- 2026-11-10 — [Z is Diophantine in Q](https://github.com/elliotglazer/diophantine-z-q) — Glazer
  et al.'s claimed disproof of Mazur's 1992 finite-components conjecture and independent second
  route to a negative resolution of Hilbert's Tenth Problem over ℚ — worth knowing as the story,
  not as confirmed mathematics (EXTREME caution tier, Lean formalization incomplete; see new seed
  trend). Opened directly via `WebFetch` this session.
- 2026-11-06 — [The Weil conjectures, formalized in Lean](https://axiommath.ai/research/the-weil-conjectures-formalized-in-lean/) —
  AxiomMath's sorry-free Lean formalization of Deligne's four Weil conjectures (rationality,
  functional equation, Betti-number comparison, Riemann-hypothesis-analogue bound), reusing its
  own Stacks Project formalization — worth knowing for anyone tracking the formalized-mathematics
  frontier (axis 5), though EXTREME-caution tier pending outside review (see new seed trend).
  Opened directly via `WebFetch` this session.
- 2026-11-05 — [A Note On Lattice Definition of Gauge Theories With Chiral Fermions](https://arxiv.org/abs/2611.05051) —
  Edward Witten's own engagement with Nathaniel Craig's candidate nonperturbative lattice
  definition of chiral gauge theories (the Standard Model's gauge structure): a variant
  construction, a flagged practical obstruction (non-positive path integral blocks Monte Carlo),
  and a nod to Claude Opus 5.5 for technical help — essential reading for anyone following the
  lattice-chiral-fermion story. Abstract verified via arXiv API this session.
- 2026-11-05 — [The Stacks Project, formalized in Lean](https://stacks.axiommath.ai/) — a new
  Lean/Mathlib formalization of the Stacks Project, the standard reference for modern algebraic
  geometry, with a dependency graph and a human-reviewed/AI-written two-tier contribution model —
  worth knowing for anyone tracking the formalized-mathematics frontier (axis 5). Opened directly
  via `WebFetch` this session.
- 2026-11-04 — [Statement by the shepherding committee on OpenAI's Yang–Mills proof](https://www.kitp.ucsb.edu/sites/default/files/YM_working_group.pdf) —
  Douglas, Gross (chair), Jaffe, Klebanov, Nekrasov's own account of how they are vetting OpenAI's
  claimed Yang–Mills existence proof before release: existence only (mass gap still open), still
  validating the Lean formalization, 1147-page manuscript pending release — essential reading for
  anyone following the field's single highest-magnitude open claim. Read directly via `pdftotext`
  this session.
- 2026-11-04 — [On the abc conjecture](https://arxiv.org/abs/2611.05217) — Christophe Soulé
  proves a weak form of the abc conjecture and a genus-two case of Vojta's conjecture via adelic
  intersection theory, following a method envisioned by Parshin and Moret-Bailly — a rare piece
  of genuine forward motion, by a highly credible author, on one of number theory's most famous
  (and most hype-scarred) open problems. Abstract verified via arXiv API this session.
- 2026-11-03 — [Proof of the entropic $c$-theorem](https://arxiv.org/abs/2610.40874) — Jonah
  Kudler-Flam's new proof of Zamolodchikov's c-theorem in 2D QFT, building a $c$-function from
  mutual information between spacelike-separated wedges via relative entropy (following
  Casini–Huerta, replacing strong subadditivity with an entropic argument that needs no UV
  cutoff) — an elegant, modern entanglement-entropy technique a mathematical-physicist should
  know, caught via today's math category-rotation sweep (cross-listed hep-th/math-ph). Abstract +
  author verified via direct arXiv abstract page this session.
- 2026-10-30; shelf-added 2026-11-02 — [Report of the Summit on Math Research in the Age of
  AI](https://terrytao.wordpress.com/2026/10/30/__trashed/) — a guest post by the summit's
  organizers (Dan Freed, Larry Guth, Bryna Kra, Emily Riehl, Mohammed Abouzaid) on Terence Tao's
  blog; alongside Frank Calegari's "Mathematics has changed. Let's act like it"
  (https://terrytao.wordpress.com/2026/11/01/mathematics-has-changed-lets-act-like-it/) and a UK
  Academy for the Mathematical Sciences report, the clearest single read this week on how the
  working-mathematician community is organizing its response to the AI-disclosure wave; see the
  OpenAI mass-disclosure trend's 2026-11-02 note.
- 2026-10-27; shelf-added 2026-10-28 — [CFSG in Lean (AxiomMath)](https://cfsg.axiommath.ai/) —
  a claimed complete Lean 4 formalization of the Classification of Finite Simple Groups, ~43.1M
  lines, surfacing a genuine gap in the published Unbalanced Group Theorem proof; EXTREME caution
  (new, self-published org, no independent verification yet) but a working mathematician tracking
  the frontier should know this exists and is being discussed; see new seed trend.
- 2026-10-26; shelf-added 2026-10-27 — [Working with academic communities to build scientific
  understanding (OpenAI)](https://openai.com/index/building-scientific-understanding-with-academic-communities/)
  — OpenAI's announced (not yet public) claimed proof of Yang–Mills existence and a QCD/Standard-
  Model completion — if the mass-gap scope holds up, this is a Clay Millennium Prize Problem claim;
  see new seed trend and Peter Woit's critical same-day read.
- 2026-10-25/26; shelf-added 2026-10-27 — [Independent same-day Exponential-Time-Hypothesis
  refutation claims (Anthropic via hexagonmath.org/2610.00577; OpenAI via github.com/openai/math
  #378)](https://github.com/anthropics/formal-math/blob/main/eth) — two AI labs, same week, same
  foundational complexity hypothesis, each with a Lean-checked claim; see new seed trend.
- 2026-10-10 (v1); shelf-added 2026-10-26 — [A counterexample to Vaught's Conjecture for
  $L_{\omega_1,\omega}$ (Ackerman, Freer, Knight)](https://arxiv.org/abs/2610.15217) — completes
  Robin Knight's 24-year-old (2002) construction disproving Vaught's famous 1961 conjecture for
  infinitary logic, with heavy AI-coding-agent assistance (Claude Code, Codex, GPT) in the Lean
  formalization, Comparator-checked and on the Palomar Registry; see new seed trend.
- 2026-10-23 (v1); shelf-added 2026-10-26 — [On the Propeller Conjecture
  (Steven Heilman)](https://arxiv.org/abs/2610.32158) — an independent human simplification,
  sharpening, and de-computerization of OpenAI's AI-generated proof of Khot and Naor's 2008
  propeller conjecture (which underlies a Unique-Games-based NP-hardness result for clustering); a
  clean example of productive human engagement with an AI math claim. See new seed trend.
- 2026-10-22 (v1); shelf-added 2026-10-23 — [Simple and critical zeros of the Riemann zeta-function
  (Caroline Turnage-Butterbaugh, guest post on Terence Tao's blog)](https://terrytao.wordpress.com/2026/10/22/simple-and-critical-zeros-of-the-riemann-zeta-function/)
  — the clearest single exposition on file of the full history and current vetting state of the
  "≥2/3 of zeta zeros are simple and on the critical line" result (Levinson through Claude/
  Anthropic, Lamzouri, and this session's new Guo elementary-proof lead); a model survey for a
  researcher wanting the whole picture in one place.
- 2026-10-22 (v1); shelf-added 2026-10-23 — [The classification of smooth 3-fold flops
  (Gavin Brown, Michael Wemyss)](https://arxiv.org/abs/2610.31073) — a complete analytic
  classification of simple 3-fold flops via their contraction algebras, from two established
  birational geometers; a foundational advance in the minimal model program, held below the trend
  bar (no single named conjecture resolved) but worth a researcher's attention on its own.
- 2026-10-21 (v1); shelf-added 2026-10-22 — [On OpenAI's proof of the Nagata conjecture
  (Jenia Tevelev)](https://arxiv.org/abs/2610.30050) — a leading algebraic geometer's own
  non-expert-accessible exposition of an AI-claimed proof of the 1959 Nagata conjecture (plane-curve
  interpolation / Seshadri constants), one result-family within OpenAI's October mass disclosure;
  a model of how to responsibly digest an AI claim into the literature.
- 2026-10-04/2026-09-24 (v1); shelf-added 2026-10-22 — [Independent AI-lab convergence on the
  percolation-criticality conjecture (Claude/Anthropic and OpenAI)](https://github.com/openai/math)
  — two separate frontier models independently resolved the same landmark open problem
  (Benjamini–Schramm criticality) within three weeks of each other, via different routes; see new
  seed trend for the full picture and the standing vetting caveats.
- 2026-10-20 (v1); shelf-added 2026-10-21 — [A proof of the double-cap conjecture
  (Ibiapina, Gomes, Pio, Belo, Ferreira)](https://arxiv.org/abs/2610.27523) — settles Witsenhausen's
  1974 problem / Kalai's 2009 conjecture on orthogonal-pair-free subsets of the sphere, with a
  direct consequence for the measurable chromatic number of Euclidean space; see new seed trend.
- 2026-10-19 (v1); shelf-added 2026-10-21 — [Tree Lattices and the Neumann-Zagier conjecture
  (Greene, Issa, McCoy)](https://arxiv.org/abs/2610.27095) — resolves a 1985 conjecture in
  low-dimensional topology via a new rigidity theorem for tree lattices; see new seed trend.
- 2026-10-19 (v1); shelf-added 2026-10-20 — [Proof of the Erdős-Szemerédi sunflower conjecture
  (Bucić, He, Lee)](https://arxiv.org/abs/2610.26686) — resolves a famous 1970s Erdős conjecture in
  full for every $k\ge3$, directly continuing the celebrated cap-set/polynomial-method breakthrough
  that settled the $k=3$ case; see new seed trend.
- 2026-09-16 (v1); shelf-added 2026-10-20 — [A Strongly Aperiodic Monotile in Three Dimensions
  ("Chair44," Tsiokos; rapid expert corroboration by Flicker and Goodman-Strauss)](https://arxiv.org/abs/2609.19214)
  — the 3D analogue of the celebrated 2023 2D "einstein" tile, with the co-discoverer of that
  original result (Goodman-Strauss) posting his own clarifying presentation of the same
  construction within days; see new seed trend for the full AI-provenance/reception caveats.
- 2026-01-05 (v1); shelf-added 2026-10-19 — [Resummation of the C-Parameter Sudakov Shoulder Using
  Effective Field Theory (Schwartz)](https://arxiv.org/abs/2601.02484) — a new factorization
  theorem for a QCD precision-calculation problem, notable both on its own physics merits and as a
  genuine (AI-assisted-but-human-steered) axis-5 case study; see queue entry above for the
  AI-watch framing.
- 2026-08-09 (v1); shelf-added 2026-10-16 — [The Mathieu group M23 is a Galois group over ℚ
  (Huang, Jackson, Lee, Poonen, Pries, Zhang)](https://arxiv.org/abs/2608.08538) — completes a
  ~40-year program, realizing the last of the 26 sporadic finite simple groups as a Galois group
  over ℚ via an explicit degree-23 polynomial; see new seed trend (backfilled capture-leak
  closure).
- 2026-10-15 (v1); shelf-added 2026-10-16 — [A Proof of the Area Vanishing Square Peg Conjecture
  (Valerio)](https://arxiv.org/abs/2610.21076) — resolves a Tao-posed open problem via Lagrangian
  Floer homology, an elegant cross-pollination of symplectic topology into a classical planar-
  geometry question; see new seed trend.
- 2026-10-14 (v1); shelf-added 2026-10-15 — [Proof of the Penrose Conjecture for Maximally
  Parameterized Initial Data Sets (Bray, Dolmen, Khuri, Schmidt)](https://arxiv.org/abs/2610.20559)
  — unconditional resolution of a ~50-year-old conjecture in mathematical GR for a broad class of
  data, by one of the 2001 Riemannian case's original provers; explicitly engages with OpenAI's
  concurrent general-case AI claim — see new seed trend.
- 2026-10-14 (v1); shelf-added 2026-10-15 — [A starlike 3-dimensional counterexample to the hot
  spots conjecture (Atar, Burdzy)](https://arxiv.org/abs/2610.19908) — extends the refutation of
  Rauch's hot spots conjecture to simply-connected (starlike) domains, by the author of the
  original 1999 counterexample; see new seed trend.
- 2026-10-13; shelf-added 2026-10-14 — [Evidence of galaxy cluster rotation in the CMB (Goldstein–Hill)](https://link.aps.org/doi/10.1103/lz37-crg1)
  — first robust detection of the rotational kinematic Sunyaev–Zel'dovich effect, PRL 137, 161001;
  clean peer-reviewed first-of-kind, no AI/hype-skepticism caveat; see new seed trend.
- 2026-10-13; shelf-added 2026-10-14 — [A proof of the rational exponents conjecture](https://arxiv.org/abs/2610.18713)
  — Erdős–Simonovits's decades-old extremal-graph-theory conjecture, proof claimed by Epoch AI
  (a third AI org disclosing a major math claim) and human-verified/written up by eight prominent
  combinatorialists; see new seed trend.
- 2026-09-30/10-05; shelf-added 2026-10-13 — [OpenAI's quasi-Riemann-Hypothesis claim](https://github.com/openai/math/blob/main/preprints/The-Quasi-Riemann-Hypothesis-September-30-2026/paper.pdf)
  — a claimed fixed-width zero-free region (ℜs>7/8, companion ℜs>11/12) for Dirichlet/Hecke
  L-functions; wholly unrefereed and AI-generated, but the first result of this kind in decades —
  see new seed trend for the vetting-status watch.
- 2026-10-06; shelf-added 2026-10-13 — [A gauge-invariant measure for lattice chiral fermions
  (Craig)](https://arxiv.org/abs/2610.09093) — a candidate nonperturbative lattice definition of
  the Standard Model, addressing the long-standing chiral-fermion lattice obstruction; see new
  seed trend.
- 2026-10-09 (v1); shelf-added 2026-10-12 — [Finiteness of planar central configurations of five
  bodies for all positive masses (Tomar)](https://arxiv.org/abs/2610.13100) — settles Smale's sixth
  problem for n=5, closing the exceptional-mass-set gap left by Albouy–Kaloshin (2012); see new
  seed trend.
- 2026-03-19 (announced); shelf-added 2026-10-10 — [2026 Abel Prize — Gerd Faltings (Max Planck
  Institute for Mathematics, Bonn)](https://abelprize.no/) — a towering figure in arithmetic
  geometry (the Mordell conjecture/Faltings' theorem among his landmark results); COVERAGE-GAP
  CATCH — this ledger's annual-prize lane had never captured this year's Abel Prize at all until
  this weekly. Official laureate page opened directly this session.
- 2026-10-05 (v1); shelf-added 2026-10-09 — [Truly Subquadratic 3SUM and Truly Subcubic APSP via
  Triangles in Sparse Lopsided Graphs (Alman, Vassilevska Williams)](https://arxiv.org/abs/2610.06783)
  — refutes the 3SUM and APSP hypotheses; AI-discovered (Claude) and Lean-verified; see new seed
  trend.
- 2026-10-08 (v1); shelf-added 2026-10-09 — [Hyperkähler SYZ conjecture (Engel, Mauri)](https://arxiv.org/abs/2610.12277)
  — full proof of the hyperkähler analogue of the Strominger–Yau–Zaslow conjecture; see new seed
  trend.
- 2026-10-07 (v1); shelf-added 2026-10-08 — [A solid-state nuclear clock based on VUV absorption
  spectroscopy of $^{229}$Th (Wang, Pan, et al.)](https://arxiv.org/abs/2610.10056) — first
  sustained, operating thorium-229 nuclear clock (30-hour feedback-locked record); see new seed
  trend.
- 2026-10-07 (v1); shelf-added 2026-10-08 — [Transverse rational curves and the LeBrun–Salamon
  conjecture (Hu, Liu, Wan)](https://arxiv.org/abs/2610.10410) — full resolution of a 30-year-old
  named conjecture in quaternionic-Kähler geometry; see new seed trend.
- 2026-10-06; shelf-added 2026-10-07 — [2026 Nobel Prize in Physics: Francis Halzen](https://www.nobelprize.org/prizes/physics/2026/press-release/)
  — "for decisive contributions to the IceCube Neutrino Observatory and the discovery of
  high-energy neutrinos of astrophysical origin"; see new seed trend.
- 2026-10-06 (v1); shelf-added 2026-10-07 — [OpenAI's mass math-results release, github.com/openai/math](https://github.com/openai/math)
  — 722 AI-generated manuscripts/372 result families across 17 fields, including a claimed partial
  Birch–Swinnerton-Dyer resolution; EXTREME hype-skepticism — see new seed trend.
- 2026-10-06 (v1); shelf-added 2026-10-07 — [An AI-Assisted Formalization of the Poincaré Conjecture (Zhang, Delaval, et al.)](https://arxiv.org/abs/2610.08329)
  — second independent AI-assisted Lean formalization of the Hamilton–Perelman proof; see
  promoted seed trend (with the first effort, arXiv:2609.33842, already shelved 2026-09-29).
- 2026-10-04 (v1); shelf-added 2026-10-06 — [A Proof of the Linear Hadwiger Conjecture (Norin,
  Steiner)](https://arxiv.org/abs/2610.05291) — claims full resolution of the linear/asymptotic
  form of Hadwiger's conjecture (K_t-minor-free graphs are Ct-colorable), by the field's own leading
  expert (Norin), proof credited to GPT-6 Astra under the authors' direction; EXTREME
  hype-skepticism caution (2 days old, unrefereed, zero independent engagement yet) — see
  `observation_queue`, new `seed` trend.
- 2026-09-22 (PRL publication); shelf-added 2026-10-05 — [Observation of e/4 Charge at ν=1/2 in a
  Wide GaAs Quantum Well (Alkalay, Hajigeorgiou, Gupta, Senapati, Tiwari, Tai, Singh, Baldwin,
  Pfeiffer, Shayegan, Banerjee, Heiblum)](http://link.aps.org/doi/10.1103/c73x-q4z7) — peer-reviewed
  (PRL) shot-noise measurement of e/4-charged quasiparticles in the ν=1/2 fractional quantum Hall
  state, evidence for a non-Abelian (Pfaffian-class) topological order; same Weizmann (Heiblum)
  group as the already-shelved/queued ν=5/2 anyon-braiding result — see `observation_queue`.
- 2026-10-01 (v1); shelf-added 2026-10-02 — [A proof of Lehmer's 1965 permutation conjecture for
  neighbor-swap graphs (Verhoeff)](https://arxiv.org/abs/2610.01240) — resolves a 61-year-old
  conjecture posed as an unsolved problem in Knuth's *TAOCP*, with a complete accompanying Lean 4 /
  Mathlib formalization checked against brute-force graphs — see `observation_queue`, new `seed`
  trend.
- 2026-08-23/24 (original claim); 2026-09-27 (independent extension); shelf-added 2026-10-01 —
  [The Hopf problem: a complex structure on S⁶ (Alpöge/Claude; independently extended by Viaclovsky)](https://arxiv.org/abs/2609.33785)
  — a claimed resolution of one of differential geometry's most famous 20th-century open problems
  (1947), via an AI-assisted construction now also independently extended by a credentialed
  geometer; EXTREME unrefereed-preprint caution (mixed MathOverflow reaction, a history of prior
  flawed claims on this exact problem) — see `observation_queue`, new `seed` trend.
- 2026-09-24 (PRL publication; v1 2025-12; shelf-added 2026-09-30) — [A possible resolution of the gallium anomaly (Cadeddu, Cargioli, Dordei, Ferro, Giunti, Pitzalis)](https://arxiv.org/abs/2512.20560)
  — a revised, peer-reviewed (PRL) neutrino-capture cross-section calculation that potentially closes
  a ~30-year, >5σ discrepancy (GALLEX/SAGE/BEST) without new physics; found via the PRL RSS sweep.
  Theoretical proposal, not yet an experimental confirmation — see `observation_queue`.
- 2026-09-28 (v1; shelf-added 2026-09-29) — [A Lean Formalization of the Hamilton–Perelman Proof of the Three-Dimensional Poincaré Conjecture (Qin, Liao, Khaitan, Chow)](https://arxiv.org/abs/2609.33842)
  — formalizes the full Ricci-flow-with-surgery proof of the smooth (and, via Moise smoothing, the
  topological) 3D Poincaré conjecture in Lean; a formalization landmark on the scale of the
  already-shelved Lean FLT proof. Unrefereed, no independent verification of the artifact yet — see
  `observation_queue`.
- 2026-02-17 (final paper; shelf-added 2026-09-29) — [Resolution of Graham's rearrangement conjecture (Pham, Sauermann, closing a 4-paper, 4-group chain from 2022-2026)](https://arxiv.org/abs/2602.15797)
  — a 1971 conjecture on rearranging residues mod p so all partial sums are distinct, resolved
  across four independent groups' papers; caught via a 2026-09-28 Quanta piece. Also a new `seed`
  trend.
- 2026-09-14 (v1; shelf-added 2026-09-28) — [Two proofs of the Cassels–Swinnerton-Dyer conjecture for cubic surfaces (Alexeev, Schreieder)](https://arxiv.org/abs/2609.15930)
  — completes a ~50-year reduction chain (Coray 1976, Voisin 2026) to resolve the Cassels–
  Swinnerton-Dyer conjecture for smooth cubic surfaces over arbitrary fields. Also a new `seed` trend.
- 2026-08-late (computation); 2026-09-25 (guest post; shelf-added 2026-09-28) — [Yes, Claude Can Do Nine Loops (Anthropic)](https://www.anthropic.com/research/yes-claude-can-do-nine-loops)
  — an AI-assisted computation of the nine-loop MHV six-particle amplitude in planar N=4 super
  Yang-Mills, independently verified by Lance Dixon (SLAC/Stanford); notable technique demonstration
  for computational amplitudeology. AI-watch: track the physics result, not the method — see
  `observation_queue`.
- 2026-09-17 (Fauzan claim; Firsching's independent Lean verification 2026-09-23; shelf-added
  2026-09-26) — [Irrationality of ζ(5) (Fauzan; Lean-verified by Firsching)](https://github.com/mo271/zeta5)
  — the first individual-odd-zeta irrationality result since Apéry 1978; an off-arXiv, no-track-record
  claim now backed by a Google DeepMind Lean/Mathlib contributor's complete, `sorry`-free independent
  formalization (technically a variant derivation, not a literal check of the original argument). Also
  a new `seed` trend.
- 2026-09-25 (v1; shelf-added 2026-09-25) — [Proof of the positive trace gap conjecture (Nikolay Bogachev)](https://arxiv.org/abs/2609.29033)
  — resolves Sarnak's ~18-year-old positive trace gap conjecture for cocompact Fuchsian/Kleinian
  lattices via a quaternion-algebra characterization; also new for lattices in $SL_d(\mathbb R)$,
  $d\ge3$. Credible single-author landmark; unrefereed-preprint caution stands. Also a new `seed`
  trend.
- 2026-08-26 (Science Advances, published; shelf-added 2026-09-25) — [Direct experimental test of Feynman's path integral postulates with single photons (Wen, Zhu et al.)](https://pmc.ncbi.nlm.nih.gov/articles/PMC13510607/)
  — first direct experimental verification of Feynman's 1948 path-integral postulates, reconstructing
  amplitudes for >1.4M single-photon paths; peer-reviewed, but note Hossenfelder's skeptical read of
  the press framing vs. the measured precision (17.4% MAPE on postulate II) — see `observation_queue`.
- 2025-10-23 (v1; capture-leak catch via a 2026-09-18 Quanta piece, shelf-added 2026-09-24) — [A proof of the Kim-Vu sandwich conjecture (Behague, Iľkovič, Montgomery)](https://arxiv.org/abs/2510.20765)
  — proves in full generality (all $d=\omega(\log n)$) the 2004 Kim-Vu sandwich conjecture, that a
  random $d$-regular graph can be coupled between two random binomial graphs of asymptotically equal
  edge probability; extends Gao-Isaev-McKay's 2020 partial result. A landmark ~20-year-old
  random-graph-theory conjecture, missed for ~11 months until Quanta's coverage.
- 2026-09-22 (v1; shelf-added 2026-09-24) — [A separably representable counterexample to Naimark's problem in ZFC (Ryotaro Tanaka)](https://arxiv.org/abs/2609.26930)
  — an unconditional (ZFC, no extra set-theoretic axiom) counterexample to Naimark's ~70-year-old
  problem on C*-algebras with a unique irreducible representation, going beyond Akemann-Weaver's
  2004 ◊-dependent example; single-author, unrefereed — see `observation_queue` for the full caveat.
- 2026-09-21 (guest post; shelf-added 2026-09-22) — [Announcing the Advisory Group on Mathematics and Artificial Intelligence](https://agmai.org)
  — nine senior mathematicians (Charles, De Lellis, Gowers, Hairer, Srivastava, Tillmann, Vakil,
  Witten, Wood), hosted at IAS, formed to advise OpenAI on releasing the 100+ open-problem claims its
  internal model reportedly resolved — a field-shaping governance response every frontier researcher
  in this ledger's scope should know about; see `observation_queue` for the underlying (still
  unverified) claim.
- 2026-09-22 (v1 2026-09-20; shelf-added 2026-09-22) — [Fractional illumination and the optimal exponential rate in Hadwiger's covering conjecture (Yegor Gorodzha)](https://arxiv.org/abs/2609.23913)
  — pins the correct exponential growth rate on Hadwiger's covering conjecture, open since 1957 and
  one of convex geometry's most famous unsolved problems.
- 2026-09-17 (arXiv v1; shelf-added 2026-09-21) — [Observation of the doubly charmed baryon $\Omega^+_{cc}$ (LHCb Collaboration)](https://arxiv.org/abs/2609.21921)
  — first observation (8.7σ) of a new doubly-charmed baryon, only the second ever seen after LHCb's
  2017 $\Xi^{++}_{cc}$ discovery.
- 2026-09-17 (arXiv v1; shelf-added 2026-09-21) — [The full De Giorgi conjecture in R^4 is true (Liu, Luo, Wang, J. Wei, Y. Wei, Wu)](https://arxiv.org/abs/2609.21680)
  — resolves the 1978 De Giorgi conjecture unconditionally in dimension 4, building on this year's
  Chan-Fernández-Real-Figalli-Serra breakthrough.
- 2025-12-04 (citation-chase catch, found 2026-09-19) — [The PFR/Marton Conjecture in Integers and Finite Fields via Spectral Stability (Kazemi Moghadam)](https://arxiv.org/abs/2512.04433)
  — claims to extend GGMT's 2024 resolution of Marton's conjecture from bounded-torsion groups to
  the integers and cyclic groups; single-author, unrefereed, ~9.5 months old and missed by every
  recency-triaged daily sweep until this week's arXiv-citation chase.
- 2026-09-11 (weekly-tier coverage catch, found 2026-09-19) — [Navier-Stokes Announcement (Clay Mathematics Institute)](https://www.claymath.org/news/navier-stokes-announcement/)
  — the Millennium Prize steward's own first public statement on the OpenAI Navier-Stokes claim:
  CMI "shares in the excitement" that the problem "has apparently been settled" but stresses its
  evaluation process "is deliberately unhurried" — acknowledgment without an outcome, on a live
  $1M-prize claim.
- 2026-09-18 (CERN news 2026-09-17; primary arXiv:2603.26463, v1 2026-03-27) — [Strong evidence of quantum entanglement between Z bosons (ATLAS, with an independent CMS result)](https://arxiv.org/abs/2603.26463)
  — the first measurement of entanglement between Z-boson pairs (spin qutrits) from Higgs decays at
  the LHC, disfavoring separability at 4.7σ; extends the collaborations' 2023-24 top-quark-
  entanglement observation to a new energy/spin regime — jointly announced by CERN,
  https://home.cern/strong-evidence-for-quantum-entanglement-between-z-bosons-found-by-atlas-and-cms/.
- 2026-09-18 (v1 2026-09-17) — [Proof of the Pach-Tardos conjecture (Gishboliner, Li)](https://arxiv.org/abs/2609.20726)
  — resolves the ~20-year-old central open problem on the extremal function of acyclic forbidden
  0-1 matrix patterns ($\operatorname{Ex}(n,P)=n^{1+o(1)}$), the surviving qualitative form of the
  2005 conjecture after its stronger polylog version was refuted in 2024.
- 2026-09-17 (v1 2026-09-16) — [A proof of Chvátal's conjecture via a sharp correlation inequality (Chang, Liu, Liu)](https://arxiv.org/abs/2609.19123)
  — resolves Chvátal's 1972 conjecture that every hereditary family of subsets has a largest
  intersecting subfamily that is a star, via a sharp correlation inequality for increasing Boolean
  functions with independent interest beyond the conjecture itself — a clean half-century-old
  combinatorics landmark.
- 2026-09-04 (capture-leak catch, found 2026-09-15) — [Formalizing Fermat's Last Theorem (Anthropic/Claude, verified by Kevin Buzzard)](https://www.anthropic.com/research/formalizing-fermats-last-theorem)
  — the first complete, end-to-end computer-checked Lean proof of FLT (13.4M lines, largely
  autonomous), independently compiled and confirmed ("it checks out") by Kevin Buzzard, the human
  academic lead of the EPSRC-funded FLT-in-Lean project this leapfrogs — see `observation_queue`.
- 2026-09-15 — [A short proof of the Erdős–Sós Conjecture (Riordan, Scott)](https://arxiv.org/abs/2609.15893)
  — established human mathematicians reproduce and simplify GPT-6 Astra's claimed full proof of the
  ~63-year-old Erdős–Sós conjecture, the strongest independent-vetting signal yet on any GPT-6 Astra
  math claim — see `observation_queue`.
- 2026-09-11 — [A Severe Misalignment of AI in Mathematics (25 Fields Medallists, incl. Terence Tao)](https://terrytao.wordpress.com/2026/09/11/a-severe-misalignment-of-ai-in-mathematics/)
  — a public declaration, modeled on the Leiden Declaration, that AI companies' push to solve
  mathematical problems as a benchmark is "severely misaligned" with the goals of the mathematical
  community; not a research result, but a field-shaping community event every frontier researcher in
  this ledger's scope should know about, directly tied to the OpenAI/Buckmaster-Alpöge/Anandkumar
  Navier-Stokes-Euler saga tracked above.
- 2026-09-10 (v1 2026-09-10) — [Connes' bicentralizer problem settled (Houdayer, Marrakchi)](https://arxiv.org/abs/2609.11462)
  — settles a 1970s-open foundational problem in von Neumann algebra theory (together with Takesaki's
  classification problem for flows on the hyperfinite II_1 factor), central to the classification of
  type III factors; unrefereed single preprint, but arguably today's top story.
- 2026-09-07 (self-published, opened via Terence Tao's blog, 2026-09-10) — [Stable Singularity of the Euler Equations on R^3 without forcing (Ganeshram, Duruisseaux, Anandkumar)](https://anima-ai.org/2026/09/07/stable-singularity-of-the-euler-equations-on-r3-without-forcing/)
  — a PINN-discovered, interval-arithmetic-argued self-similar blowup for UNFORCED 3D incompressible
  Euler, the fourth entry in this week's AI-assisted fluid-blowup cluster and the closest yet to the
  actual open free-space problem; reviewed pre-release by Tom Hou and Terence Tao. Off-arXiv,
  unrefereed, heavily AI-assisted — provisional.
- 2026-09-09 (v1 2026-09-09) — [Pierce-Birkhoff conjecture is false (Lai, Lim, Ren)](https://arxiv.org/abs/2609.10420)
  — refutes the Pierce-Birkhoff conjecture (1956, ~70 years open) via an explicit piecewise-quadratic
  counterexample not expressible as a finite lattice combination of polynomials in real algebraic
  geometry; unrefereed and found with multi-agent AI assistance (GPT 5.6/6, Claude Opus 5, Claude
  Fable 5.1), but a genuine landmark-scale claim against one of the field's classical named conjectures.
- 2026-09-09 (v1 2026-09-09) — [Distribution of Singular Data Generated by Compact Forced Navier-Stokes Blowup (Cao, Chi)](https://arxiv.org/abs/2609.10262)
  — the first independent mathematical engagement with OpenAI's claimed Navier-Stokes blowup
  construction, one day after its announcement: takes the construction as given and derives a sharp
  $H^{1/2}$ density threshold for which smooth forces reproduce it — a notable vetting-status data
  point (the claim is already being worked with, not yet independently verified) worth knowing
  alongside the OpenAI item below.
- 2026-09-08 — [On the Navier–Stokes Millennium Prize Problem (OpenAI, internal model)](https://openai.com/index/navier-stokes-solution/)
  — OpenAI claims an internal AI system produced an analytical proof and Lean formalization that a
  smooth, finite-energy 3D incompressible fluid under smooth forcing can blow up in finite time,
  resolving the Navier-Stokes Millennium Prize Problem; the single biggest claim this radar has ever
  tracked, but wholly AI-generated, unrefereed, and its announcement circumstances are themselves
  publicly disputed (see the queue entries for full context) — essential to know, not to trust yet.
- 2026-09-08 (v1 2026-09-08) — [Blowup for the Euler Equations with Smooth Forcing (Alpöge, Buckmaster)](https://cims.nyu.edu/~tristanb/euler.pdf)
  — a genuine, substantial 112-page construction of finite-time singularity formation for the 3D
  incompressible Euler equations under smooth forcing, continuing the Córdoba–Martínez-Zoroa program
  and the same authors' already-shelved Boussinesq result; heavily AI-assisted and unrefereed, but
  the clearest human-legible technical escalation this week toward the Navier-Stokes Millennium
  problem, independent of the OpenAI claim above.
- 2026-09-07 (v1 2025-02-20, published Science Advances 2026-09-02) — [Observation of quantum free fall and the consistency with the equivalence principle (Dobkowski, Trok, Skakunenko, Japha, Groswasser, Efremov, Marletto, Fuentes, Penrose, Vedral, Schleich, Folman)](https://arxiv.org/abs/2502.14535)
  — the first direct observation of the quantum phase of a freely-falling matter wave, confirming
  consistency with Einstein's equivalence principle at the quantum level via a new "Quantum
  Galileo Interferometer"; an international collaboration including Nobel laureate Roger Penrose,
  now peer-reviewed in Science Advances — a landmark first-of-kind test at the quantum/general-
  relativity interface a physicist should know.
- 2026-09-07 — [Blowup for the Boussinesq Equations with Smooth Forcing (Alpöge, Buckmaster)](https://cims.nyu.edu/~tristanb/boussinesq.pdf)
  — building on Córdoba–Martínez-Zoroa's multiscale program, constructs finite-time blowup with
  smooth forcing for the 2D Boussinesq equations (with a companion Euler-equations result per
  Terence Tao's commentary) — substantial, heavily AI-assisted, unrefereed partial progress on the
  approach toward the Clay Millennium Navier-Stokes problem, discussed in detail by Tao himself;
  worth knowing as the story the analysis community is actively discussing, not as settled math.
- 2026-09-04 — [A Complete Resolution of Forsythe's Conjecture for Restarted Conjugate Gradients (Colbrook, Stepaniants, Townsend)](https://arxiv.org/abs/2609.04659)
  — settles a 1968 conjecture on restarted conjugate-gradient convergence after ~58 years: true
  for restart lengths 1-3, false for every length ≥4, via an explicit counterexample built from a
  transverse-Hopf-point analysis; the same author group's fourth classical-conjecture refutation
  this ledger has tracked (after the Pompeiu, Schiffer and Berenstein counterexamples), this time
  in numerical linear algebra.
- 2026-09-04 — [Major progress on the Erdős-Sós conjecture, and a 51-year-old Erdős-Graham problem solved as a corollary (Reed, Stein)](https://arxiv.org/abs/2609.05417)
  — two companion papers prove the 1962 Erdős-Sós tree-embedding conjecture for all k ≥ γn and
  resolve its extremal cases; en route, a corollary fully answers a half-century-old Erdős-Graham
  question on multicolor Ramsey numbers of trees — a clean example of partial progress on a famous
  open conjecture yielding a complete resolution of a named companion problem.
- 2026-03-06 (shelf-added 2026-09-05, W36 weekly queue-cleanup — leading date is the original
  preprint's v1, not the add date, so a future 120-day shelf-pruning check does not misread this
  as stale) — [Oort's conjecture on automorphisms of generic supersingular abelian varieties (Viehmann)](https://arxiv.org/abs/2603.06033)
  — proves Oort's conjecture in full generality: generically on the supersingular locus of the
  moduli space of principally polarized abelian varieties of genus g in characteristic p, the
  automorphism group of the universal abelian variety is {±1} (explicit exceptions at g=2,3, p=2);
  a domain-cadence landmark that sat as an unpromoted queue item for 5.5 months (a near-miss
  capture-leak) until a same-day follow-up (Karemaker–Yu, arXiv:2608.16405) cited it, and now a
  further pair of Oort's-conjecture papers (2609.03711, 2609.04072/2609.03188) is active in the
  queue — worth surfacing here rather than leaving buried.
- 2026-09-04 — [θ(p_c) = 0 for Bernoulli bond percolation on ℤ^d in all dimensions (Claude / Justin Leder, Lean 4/Mathlib)](https://github.com/anthropics/formal-math/blob/795efb86f191735c5481675763537cfb4ff37e55/percolation/README.md)
  — a complete formal proof of the "dying percolation" conjecture in every dimension d ≥ 2,
  closing a famous open problem (3 ≤ d ≤ 10, incl. ℤ³) from Grimmett's textbook and
  Duminil-Copin's ICM 2018 list, via Kozma–Nitzan's 2024 reduction; unrefereed but formally
  verified in Lean/Mathlib — a landmark AI-assisted-math claim to watch for independent audit.
- 2026-09-04 — [Bounded gaps between primes down to 186, and an improved large-gaps bound (OpenAI, GPT-6 Astra)](https://cdn.openai.com/pdf/51126fac-1b68-4128-9666-c908bcc16033/short_gaps.pdf)
  — the first improvement on the bounded-gaps-between-primes record since Polymath8b's 246 (2014),
  paired with a further improvement on the Ford–Green–Konyagin–Maynard–Tao large-gaps bound
  (itself built on an intermediate GPT-5.6-Sol result); both Lean-formalized, unrefereed OpenAI
  preprints disclosed alongside the GPT-6 Astra launch.
- 2026-09-03 — [A new, independent proof that >2/3 of the Riemann zeta zeros are simple and on the critical line (Lamzouri)](https://arxiv.org/abs/2609.02882)
  — a human mathematician (York University) independently re-derives, via a shorter and more
  transparent unconditional argument, the SAME record bound (>67.25% simple-on-the-line, ≥83.62%
  distinct) that an unreleased Anthropic Claude research model claimed on 2026-08-10; the paper's
  own abstract states the Claude proof "was subsequently verified by Alpöge and Furman" — the
  strongest public vetting signal yet for one of the biggest AI-assisted-math claims this radar
  has tracked, and a clean worked example (Hilbert-space inequality + Montgomery pair-correlation)
  a number theorist should read regardless of the AI provenance.
- 2026-09-02 — [LZ's most compelling dark-matter hint to date: a single 248 keV nuclear-recoil event](https://newscenter.lbl.gov/2026/09/01/lz-sees-surprising-result-in-search-for-dark-matter)
  — the LUX-ZEPLIN collaboration's own account of an unexplained event in its WIMP search window,
  presented at TeV Particle Astrophysics 2026; explicitly NOT a claimed detection ("we are not
  claiming to have seen dark matter" — spokesperson Rick Gaitskell), but the field's most talked-
  about single data point of the week, already drawing same-day theoretical interpretation papers
  (e.g. [arXiv:2609.01583](https://arxiv.org/abs/2609.01583)); see also [Nature News](https://www.nature.com/articles/d41586-026-01985-9).
- 2026-09-01 — [Supercritical sharpness of percolation (Diskin, Easo, Radhakrishnan, Sudakov, Tassion)](https://arxiv.org/abs/2603.03257)
  — resolves a percolation-theory conjecture open since the 1980s (exponential decay of
  finite-cluster tails above criticality on every infinite transitive graph); newly spotlighted by
  Quanta Magazine (2026-08-31) as "a gem" of a proof.
- 2026-09-01 — [A 112-vertex counterexample to the Petersen Coloring Conjecture (Putman; independently verified by Jooken)](https://arxiv.org/abs/2608.10012)
  — refutes Jaeger's Petersen Coloring Conjecture via an explicit SAT-verified graph, with a
  second, fully independent hand-checkable proof ([Jooken](https://arxiv.org/abs/2608.10028))
  published one day later — a backlog catch, dated 2026-08-08/09.
- 2026-08-31 — [Evidence for coherent elastic scattering of solar neutrinos (LZ 4.5σ; XENONnT 3.3σ)](https://arxiv.org/abs/2512.08065)
  — two independent dark-matter direct-detection collaborations, LZ and XENONnT, each report
  evidence for coherent elastic neutrino-nucleus scattering (CEνNS) from solar ⁸B neutrinos in
  companion PRL papers published the same day (2026-08-28) — the "neutrino fog" floor that will
  also bound future dark-matter search sensitivity; see also the [XENONnT paper](https://arxiv.org/abs/2604.06002).
- 2026-08-31 (v1) — [The Twist Conjecture and the Isomorphism Problem for Coxeter groups (Fioravanti)](https://arxiv.org/abs/2608.28348)
  — proves Mühlherr's Twist Conjecture, which combined with prior work completes the resolution of
  the Isomorphism Problem for Coxeter groups — closing a classification question standing since
  Coxeter groups were first studied via generators and relations.
- 2026-08-28 (v1 2026-08-27) — [A proof of the Arnold-Givental conjecture (Bai, Shelukhin, Wang, Xu)](https://arxiv.org/abs/2608.27242)
  — proves the Arnold-Givental conjecture in full generality: for a closed symplectic manifold with
  an anti-symplectic involution, the Floer-theoretic Lagrangian intersection lower bound holds
  unconditionally — a 1989 conjecture resolved via integral Floer theory and a new Z/2-equivariant
  localization argument.
- 2026-08-28 (v1 2026-08-27) — [Proof of the AGT Conjecture at Generic β (Chen, Zhang)](https://arxiv.org/abs/2608.27447)
  — an all-level proof of the four-point SU(2) AGT correspondence at generic β, completing the
  17-year-old Alday-Gaiotto-Tachikawa link between 4d N=2 gauge theory and 2d Liouville/Toda CFT
  beyond the special/rational-β cases covered by prior partial proofs.
- 2026-08-20 (shelf-added 2026-09-12, W37 weekly queue-cleanup) — [First Search for Ultraheavy Dark Matter Using a Magnetically Levitated Particle (POLONAISE collaboration), arXiv:2608.20464](https://arxiv.org/abs/2608.20464)
  — the first search for ultraheavy dark matter using a milligram-scale ferromagnet magnetically
  levitated in a superconducting trap, a first-of-kind detection technique (axis 3, dark-matter
  detection). Abstract + authors verified via arXiv API this session.
- 2026-08-19 (shelf-added 2026-09-12, W37 weekly queue-cleanup) — [Thompson's Conjecture for Finite Simple Groups of Lie Type over Small Fields (Liao, Wang, Zhang), arXiv:2608.17891](https://arxiv.org/abs/2608.17891)
  — completes the proof of J. G. Thompson's conjecture in full, by settling the remaining case of
  finite simple groups of Lie type over fields of order ≤8 (axis 1, finite group theory). Abstract
  + authors verified via arXiv API this session (v1 2026-08-18). Unrefereed preprint — standard
  caution.
- 2026-08-18 (shelf-added 2026-09-12, W37 weekly queue-cleanup, published Phys. Rev. Lett. 137, 086501) — [Discovery of Berezinskii-Kosterlitz-Thouless Correlations in the Quantum Kagome Compound Cs2Cu3SnF12 (Grbić, Jakovac, Kupčić, Tanaka, Horvatić)](http://link.aps.org/doi/10.1103/bm42-z87g)
  — $^{63,65}$Cu NQR below $T_N=20\,$K finds signatures of Berezinskii-Kosterlitz-Thouless
  correlations in this quantum kagome antiferromagnet, a first-of-kind observation in this
  compound (axis 3, condensed-matter physics). Abstract/authors/date verified via the APS PRL RSS
  feed this session. Peer-reviewed.
- 2026-08-17 (shelf-added 2026-09-12, W37 weekly queue-cleanup) — [A counterexample to the Albertson-Berman conjecture about induced forests in planar graphs (Makarov), arXiv:2608.13964](https://arxiv.org/abs/2608.13964)
  — an independent, non-AI 39-vertex counterexample to the Albertson-Berman conjecture (open since
  1979) on induced forests in planar graphs, a 46-year-old named conjecture independently refuted
  by a human-only proof (axis 1, extremal/structural combinatorics). Abstract verified via arXiv
  API this session (v1 2026-08-14). Unrefereed preprint — standard caution.
- 2026-08-13 (shelf-added 2026-09-05, W36 weekly queue-cleanup) — [The Hayman–Wu constant is π² (Ivanisvili)](https://arxiv.org/abs/2608.12844) —
  determines the exact sharp constant in the 1981 Hayman–Wu problem (the bound, over every
  conformal map from the disk and every line, on the length of the preimage of the line intersected
  with the image domain); a ~45-year-old sharp-constant question settled by an established harmonic
  analyst. Unrefereed single-author preprint — PROVISIONAL, track the vetting outcome.
- 2026-08-13 (shelf-added 2026-09-05, W36 weekly queue-cleanup) — [Heat kernel geometry and Gromov's volume growth conjecture (Ge)](https://arxiv.org/abs/2608.13553)
  — answers Gromov's 1986 question affirmatively via the heat-kernel Fisher metric and Nash entropy,
  bounding the volume growth of complete noncompact manifolds with nonnegative Ricci and scalar
  curvature ≥1; a ~40-year-old named conjecture in comparison geometry. Unrefereed — PROVISIONAL.
- 2026-08-13 (shelf-added 2026-09-05, W36 weekly queue-cleanup) — [A positive answer to the generalized Chang-Yang conjecture on S^N (Gui, Li, Wei, Ye)](https://arxiv.org/abs/2608.13497)
  — proves a Beckner-inequality rigidity statement on spheres of every dimension N≥3, by an
  established PDE group (Juncheng Wei). Unrefereed — PROVISIONAL, track the vetting outcome.
- 2026-08-13 (shelf-added 2026-09-05, W36 weekly queue-cleanup) — [SOP₂=SOP₃ (Chernikov)](https://arxiv.org/abs/2608.13291) — proves the classes of
  SOP₂ and SOP₃ first-order theories coincide, answering a 2004 Džamonja–Shelah question in
  Shelah's classification-theory stability hierarchy, by a leading model theorist. Unrefereed —
  PROVISIONAL, track the vetting outcome.
- 2026-08-13 (shelf-added 2026-09-05, W36 weekly queue-cleanup) — [The Bosch and Simó conjecture on the Shilnikov-Hopf bifurcation (Rodrigues)](https://arxiv.org/abs/2608.13021)
  — proves the 1993 conjecture that "large" strange attractors persistently and robustly arise in
  the unfolding of a Shilnikov–Hopf bifurcation, with SRB measures on a positive-measure parameter
  set. Unrefereed single-author preprint — PROVISIONAL, track the vetting outcome.
- 2026-08-12 (shelf-added 2026-09-05, W36 weekly queue-cleanup) — [A Proof of Gluck's Conjecture (Zhang)](https://arxiv.org/abs/2608.11525) — settles
  a ~41-year-old open problem in finite solvable-group theory (|G:F(G)| ≤ b(G)²). Unrefereed
  single-author preprint — PROVISIONAL, track the vetting outcome.
- 2026-08-12 (shelf-added 2026-09-05, W36 weekly queue-cleanup) — [A solution to Butler's positivity conjecture (Guo, Kang, Xiong)](https://arxiv.org/abs/2608.11543)
  — proves the 1994 Butler positivity conjecture (Schur-expansion coefficients of a
  Macdonald-intersection-polynomial ratio lie in Z≥0[q,t]); a three-author, internally
  cross-verified preprint — lower epistemic risk than a single-author claim. PROVISIONAL, track
  the vetting outcome.
- 2026-08-12 (shelf-added 2026-09-05, W36 weekly queue-cleanup) — [The 196560 auxiliary-function conjecture for the Leech lattice (Zhang, Yang)](https://arxiv.org/abs/2608.12094)
  — resolves Cohn–Kumar's 2009 conjecture on a radial Schwartz function realizing the Leech-lattice
  kissing-number identity, building on the Viazovska-program Fourier-interpolation basis that
  produced the Fields-Medal-winning 8D/24D sphere-packing results. Unrefereed — PROVISIONAL.
- 2026-08-12 (shelf-added 2026-09-05, W36 weekly queue-cleanup) — [Evidence for the First Globular Cluster Stellar Stream beyond the Milky Way (Holm et al.)](https://arxiv.org/abs/2608.12254)
  — Hubble Space Telescope imaging of ultra-diffuse galaxy UGC9050-Dw1 gives the first evidence for
  an extragalactic globular-cluster tidal stream, with a dark-matter-halo mass constraint for the
  host; a first-of-kind observational claim from a single team, track for independent confirmation.
- 2026-08-11 (shelf-added 2026-09-05, W36 weekly queue-cleanup) — [Kohayakawa's conjecture and clique coverings of complements of paths and cycles (Ning)](https://arxiv.org/abs/2608.11132)
  — proves Kohayakawa's 1991 conjecture on the growth rate of maximum induced paths in a
  Kneser-graph-related bipartite construction, a ~35-year-old named conjecture in extremal
  combinatorics. Unrefereed single-author preprint — PROVISIONAL, track the vetting outcome.
## calibration

Append-only self-evaluation log MOVED to `logs/calibration.md` (see `radar-self-eval`).
Weekly runs APPEND there, never here.
