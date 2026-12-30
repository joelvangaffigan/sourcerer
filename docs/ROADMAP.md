# Sourcerer Roadmap

**Status:** Revised 2026-12-30 for temporary inventory sessions. Awaiting approval to start milestone 1. Not a claim of implementation. Reasoning is in [MVP_PROPOSAL.md](MVP_PROPOSAL.md).

Each milestone ends with the owner trying the result. The next one starts only after that.

## Milestone 0 — Discovery and architecture (in progress)
**Deliverables:** architecture recommendation (stack approved), MVP definition, list of conflicts and gaps, sample import format.
**Exit gate:** owner approves the revised MVP.

## MVP

### Milestone 1 — Load an inventory file
**Deliverables:** desktop app for Windows and Linux; in-memory inventory sessions in a background process; CSV, text and `.xlsx` import, including password-protected `.xlsx`; saved column matching; import report; inventory table; synthetic fixtures; CI on Windows and Linux.
**Exit gate:** a representative file imports without losing SKU, price, description or quantity; bad rows are reported without aborting the import; a large file does not freeze the interface; no inventory data or password remains after the session. Full checklist in MVP_PROPOSAL.md.

### Milestone 2 — Eligibility and warnings
**Deliverables:** stock, installed RAM and MAR rules; condition tiers; business-class classification; CPU age table; eligible/review/ineligible results with reasons; anomaly warnings.
**Exit gate:** every rule in PROCUREMENT_RULES.md has a passing test, and the user can trace each result to its reason.

### Milestone 3 — Customer profiles and overrides
**Deliverables:** profiles and preferences saved locally, separate from inventory; must/prefer requirements, temporary per-search overrides, full search filters.
**Exit gate:** the "Dental Office" example works from 14 in to 16 in and from 16 GB to 32 GB, and the saved profile is unchanged.

### Milestone 4 — Current computer and shortlist
**Deliverables:** current-computer entry from pasted text or fields, field-by-field comparison, shortlist with explanations and mandatory fields. Proposed: copy the shortlist to the clipboard.
**Exit gate:** synthetic dental, Bluebeam and QuickBooks/WorldShip scenarios produce the intended results with no fabricated facts.

### Milestone 5 — Product page links
**Deliverables:** pasted links, structured-data reading, review screen, paste-text fallback, isolation and address checks.
**Exit gate:** saved test pages parse correctly, unreadable pages lead to the fallback, local-network links are refused, and no item becomes a candidate without review.

## After the MVP
- Internal and client-ready exports, with cost and client price kept separate.
- macOS version, if not already working.
- Signed installers.
- More distributors, each through its own adapter, still one temporary session per file.
- Calibrated, configurable scoring.
- Approved exceptions, such as a purchased RAM upgrade.
- Recommendation rules for peripherals.
- Manufacturer verification, dock and port checks, natural-language search.

## Not planned
Inventory database, inventory or price history, saved search results, hosting, web server, cloud services, user accounts, availability monitoring.

## Project discipline
- Write tests before trusting a new parser or rule.
- Keep TODO.md current and update CHANGELOG.md when behavior changes.
- Do not add an LLM dependency to a feature that can be deterministic.
- Record major architecture choices in DECISIONS.md.
