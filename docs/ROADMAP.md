# Sourcerer Roadmap

**Status:** Draft milestones, not a claim of implementation.

## Phase 0 — Discovery and fixtures
**Deliverables:** architecture recommendation, approved MVP, anonymized sample import formats, draft schemas, synthetic test fixtures.
**Exit gate:** owner approves stack/deployment assumptions and can verify the mandatory fields and condition codes.

## Phase 1 — PCW import and normalized inventory
**Deliverables:** upload interface/API, parser, raw-row storage, normalization, import report, snapshot timestamp, in-stock searchable table.
**Exit gate:** representative sample imports without losing SKU/price/description/quantity; bad rows reported without aborting whole import; no leaked secrets.

## Phase 2 — Eligibility and anomaly engine
**Deliverables:** installed RAM gate, positive stock handling, MAR exclusion, accepted condition tiers, business-class classification, customer constraint support, anomaly flags, CPU recency mapping.
**Exit gate:** all baseline tests pass and user can trace each pass/fail/review reason.

## Phase 3 — Comparison and recommendations (MVP target)
**Deliverables:** scenario filters, sortable shortlist, pricing/condition tradeoffs, explanations, required output fields and snapshot date, side-by-side comparison.
**Exit gate:** use synthetic dental, Bluebeam and QuickBooks/WorldShip scenarios to reproduce intended outcomes without fabricated facts.

## Phase 4 — Workflow improvements
**Deliverables:** saved customer profiles, temporary overrides, exports, configurable scoring and refined CPU catalog.
**Exit gate:** saved profiles remain unchanged after temporary searches; exports preserve source identity.

## Phase 5 — Enrichment and historical insights
**Deliverables:** manufacturer-specific verification, dock/port checks, inventory/price history, multi-vendor adapters, optional natural language search.
**Exit gate:** every enrichment has provenance, cross-vendor data is separated, deterministic gates still govern results.

## Future (not MVP)
Quoting system integration, monitoring changing availability, multi-tenant SaaS, shared profiles, automated distributor feeds, rich analytics.

## Project discipline
- Write tests before trusting a new parser or rule.
- Keep TODO.md current and update CHANGELOG.md when behavior changes.
- Do not add an LLM dependency to a feature that can be deterministic.
- Record major architecture choices in DECISIONS.md.
