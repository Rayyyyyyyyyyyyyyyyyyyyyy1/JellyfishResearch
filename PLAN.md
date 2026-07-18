# Project Plan — Jellyfish Data Pipeline

Goal: make it easy to pull jellyfish occurrence data from the OBIS API
(`api.obis.org/v3`, documented in [obis_jellyfish_coverage.md](obis_jellyfish_coverage.md))
based on human instructions, and save it locally in a consistent place.

## Verdict on the plan

The three-step plan is **valid** and correctly ordered: build the client, set up
storage, then wire up instruction-driven downloads. Notes and refinements below.

## Step 0 — Research OBIS API limits

Before building the client, use an agent to research the OBIS API constraints so
`db_helper` is designed correctly.

- [ ] Rate limits (requests/sec, any 429 behavior)
- [ ] Per-request `size` cap and max total records per query
- [ ] Pagination mechanism (`after`/`id` cursor vs. offset)
- [ ] Any auth, API key, or quota rules for bulk pulls
- [ ] Recommended courtesy delay / batch size for large downloads
- [ ] Record findings back into this file

## Step 1 — `helpers/db_helper`

Build a thin OBIS API client (the "db" is an HTTP REST API, not SQL).

- [ ] `helpers/__init__.py` + `helpers/db_helper.py`
- [ ] Base URL + session with retries and a timeout
- [ ] Handle pagination — OBIS caps `size` per request; loop until `.total` is
      exhausted (or use the `after` cursor if available)
- [ ] Core functions:
  - `get_occurrences(taxonid, **filters)` → list of records
  - `get_taxon(name)` → taxonomy + habitat flags
  - `get_year_stats(taxonid)` → counts by year
- [ ] Return plain dicts / a DataFrame; keep parsing separate from fetching
- [ ] Basic rate-limit courtesy (small delay / respect 429)

## Step 2 — Data save path

- [ ] Create a `data/` directory (raw + processed, e.g. `data/raw/`, `data/processed/`)
- [ ] Add `data/` to `.gitignore` so large downloads aren't committed
      (`downloads/` is already ignored, but `data/` is the clearer name here)
- [ ] File format: **CSV** (flatten nested record fields to columns)
- [ ] Filename convention that captures the query, e.g.
      `data/scyphozoa_1758-2026_20260718.csv`

## Step 3 — Download by human instruction

Split into two concerns:

- [ ] **Instruction → query params**: map a request like
      "box jellyfish in Australian waters since 2000" to OBIS params
      (`taxonid`, date range, bounding box / `geometry`)
  - Keep a small lookup of the four jellyfish classes and their taxonIDs
    (Scyphozoa 135220, Cubozoa 135219, Staurozoa 265044, Hydrozoa 1337)
- [ ] **Execute + save**: call `db_helper`, write to the `data/` path from Step 2
- [ ] Log what was requested and how many records landed

## Open questions

- ~~Output format preference~~ → **CSV** (decided)
- Should instruction parsing be manual (explicit args) first, LLM-assisted later?
- ~~API limits~~ → now **Step 0** (research before building)
