---
name: radar-source-sweep
description: |
  Sweep the primary-source feeds (vendor/lab/research blogs and publication venues) on EVERY daily run (not rotated) so no on-scope release, disclosure or paper is missed. Prefer RSS/Atom feeds over HTML pages to survive JavaScript-rendered indexes. Use at the start of every daily scan, before the rotating exploration slot.
---

# Primary-feed sweep — every run, no rotation

A real radar checks its primary feeds every single day. This sweep is
mandatory on every daily run and is separate from (and in addition to) the
rotating exploration slot. Official lab/vendor blogs are primary sources under
the Hard rules, so anything found here is citable evidence.

The CHECK (fetch every feed and see what is new since the last scan) is owed on
EVERY run, even one minute after another pass — it is cheap triage and may never
be skipped as a "light pass". Only the EXTRACT (open a new post in full) is
conditional on a genuinely new entry.

## Method (efficient)

1. For each source in the list, fetch its FEED first (RSS/Atom), not the HTML
   index — feeds are immune to the JS-rendering that hid `lmsys.org/blog`. To
   find a feed: try `/rss.xml`, `/feed`, `/atom.xml`, `/index.xml`, or read the
   page's `<link rel="alternate" type="application/rss+xml">`.
2. Open only entries dated AFTER the last daily scan (check the previous date in
   `logs/source_rotation.md`). Skip everything older — this keeps the sweep cheap.
3. Apply the evidence rules: open the actual post, cite its own date, match to a
   trend or log to `observation_queue`/`study_shelf` as appropriate.
4. Log the sweep in `logs/source_rotation.md` every run, even when nothing is new
   ("lab-sweep: no new posts").

## arXiv revision stream (Amendment R, applied 2026-W49 — proposed W48, motivated by the
Amendment-I version-history spot-check's repeated catches: 2 genuine previously-uncaptured
revisions at W48 alone, plus 3 further multi-month/year-old revision-triggered catches already on
file before that, and this same W49 session's own batch again surfacing immaterial-but-real
version mismatches on 3+ tracked trends — the revision stream is a persistent, under-exploited
capture channel, not noise)

The arXiv API's `search_query` supports filtering by `announce_type` (`new` vs `replace` vs
`cross`). The standing title-triage/full-abstract sweep above only ever looks at `:new` entries —
a same-author silent revision (a `replace`) carries no new arXiv id, so it is invisible to every
title-keyword scan and surfaces only via the separate, slower Amendment I per-trend version-history
spot-check (AGENTS.md/routines/weekly.md). Each run, ADDITIONALLY query one in-scope category's
`announce_type:replace` entries since the last scan (e.g.
`search_query=cat:math.CO+AND+announce_type:replace&sortBy=submittedDate`), rotating categories the
same way the title-triage/full-abstract passes already do — log which category got the replace-check
alongside the day's other category-rotation lines in `logs/source_rotation.md`. This is a bounded
addition (one category/run), not a full replace-stream read of every category every day. A hit whose
revision changes the claim's substance (a new bound, a withdrawn claim, a fixed gap) routes through
the normal capture rules exactly like any other primary; a cosmetic/typo revision is not evidence
and needs no separate line.

## Venue moves (every run)

When ANY lane surfaces a page on a host or path that SOURCES.md does not list,
but that belongs to an organization already in the primary lists, that is the organization
publishing somewhere new — not a new source awaiting the weekly's verification. Add the new
host's feed (or, if it has none, its index page) to that same source's entry IN THIS RUN,
and log it. Apply the same test to every entry already sitting in the discovered-candidates list:
a staged candidate owned by an already-tracked organization is promoted now, not left staged.

## Source list

The lists live in `SOURCES.md` → "Primary feeds" and "Research / publication venues" (agent-owned: mark
feeds `DEAD` if they stop resolving, add new sources as they appear). Prefer the
feed URL; fall back to the HTML index via `tvly extract` only if no feed exists.

## Title-triage keyword list (standing — amended 2026-W47)

Title-only triage is a cheap first pass, never a substitute for the Amendment J
full-abstract category rotation. Match against (case-insensitive, substring):
`conjectur`, `theorem`, `disprov`, `refut`, `counterexample`, `resolv`,
`resolution`, `classif`, `proof`, `prove`, `proves`, `discover`, `settl`,
`breakthrough`. **`resolution` must be matched as its own term, separately from
`resolv`** — `resolution` does NOT contain the substring `resolv` (found
2026-11-18: a title using only the noun form "resolution" was silently
unmatched by a `resolv`-only regex for an unknown prior span). If a future
session finds another keyword gap of this shape, add the missing term here
rather than leaving each session to reconstruct its own regex from memory.

## Notes

- The sweep complements, never replaces, the rotating exploration slot.
- Vendor/lab/research blogs often disclose releases or techniques that never become
  papers — those are exactly what this sweep exists to catch.
- Keep this list in sync with any unified source registry if one is introduced.
