# Sourcerer Roadmap

**Status:** Proposed milestones, awaiting approval. Not a claim of implementation. Reasoning is in [MVP_PROPOSAL.md](MVP_PROPOSAL.md).

Each milestone ends with the owner trying the result. The next one starts only after that.

## Milestone 0 — Discovery and architecture (in progress)
**Deliverables:** architecture recommendation, MVP definition, list of conflicts and gaps, sample import format.
**Exit gate:** owner approves the stack and MVP.

## MVP

### Milestone 1 — Import an inventory file
**Deliverables:** desktop app for Windows, macOS and Linux; CSV, text and `.xlsx` import, including password-protected `.xlsx`; saved column matching; raw-row storage; import report; inventory table; synthetic fixtures; CI on all three systems.
**Exit gate:** a representative file imports without losing SKU, price, description or quantity; bad rows are reported without aborting the import; no leaked secrets. Full checklist in MVP_PROPOSAL.md.

### Milestone 2 — Eligibility and warnings
**Deliverables:** stock, installed RAM and MAR rules; condition tiers; business-class classification; CPU age table; eligible/review/ineligible results with reasons; anomaly warnings.
**Exit gate:** every rule in PROCUREMENT_RULES.md has a passing test, and the user can trace each result to its reason.

### Milestone 3 — Customer profiles and overrides
**Deliverables:** saved profiles, must/prefer requirements, temporary per-search overrides, full search filters.
**Exit gate:** the "Dental Office" example works from 14 in to 16 in and from 16 GB to 32 GB, and the saved profile is unchanged.

### Milestone 4 — Current computer and shortlist
**Deliverables:** current-computer entry from pasted text or fields, field-by-field comparison, shortlist with explanations and mandatory fields.
**Exit gate:** synthetic dental, Bluebeam and QuickBooks/WorldShip scenarios produce the intended results with no fabricated facts.

### Milestone 5 — Product page links
**Deliverables:** pasted links, structured-data reading, review screen, paste-text fallback, isolation and address checks.
**Exit gate:** saved test pages parse correctly, unreadable pages lead to the fallback, local-network links are refused, and no item becomes a candidate without review.

## After the MVP
- Internal and client-ready exports, with cost and client price kept separate.
- Signed installers and automatic updates.
- Calibrated, configurable scoring.
- Approved exceptions, such as a purchased RAM upgrade.
- Recommendation rules for peripherals.
- Manufacturer verification, dock and port checks, price history, more vendors, natural-language search.

## Future
Shared server and accounts, quoting integration, availability monitoring, multi-tenant SaaS, automated distributor feeds, analytics.

## Project discipline
- Write tests before trusting a new parser or rule.
- Keep TODO.md current and update CHANGELOG.md when behavior changes.
- Do not add an LLM dependency to a feature that can be deterministic.
- Record major architecture choices in DECISIONS.md.
