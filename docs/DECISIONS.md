# Project Decisions

Use this log to distinguish settled business policy from technical proposals. Date: 2026-12-30.

## Confirmed procurement policy
| ID | Decision | Rationale |
| --- | --- | --- |
| BIZ-001 | In-stock items only | Avoid quoting unavailable inventory |
| BIZ-002 | Computers require at least 16 GB **installed** RAM | BRT baseline |
| BIZ-003 | Prefer business-class product lines | MSP reliability and manageability |
| BIZ-004 | Prefer New / Manufacturer Renewed | Acceptable primary procurement conditions |
| BIZ-005 | Evaluate Certified Renewed / Open Box as value options | Don't miss attractive deals |
| BIZ-006 | Exclude MAR Renewed by default | Distinct, unwanted condition |
| BIZ-007 | Avoid ~three-generation-old CPUs unless exceptional value | Lifecycle and performance |
| BIZ-008 | Flag unusual hardware rather than blanket-exclude | Allow reviewed purchasing tradeoffs |
| BIZ-009 | Every recommendation includes SKU, price, description, available quantity | Purchasing actionability |
| BIZ-010 | Customer-specific constraints can raise baseline requirements | Different software workloads |
| BIZ-011 | Items marked in stock without a count go to review until the user confirms the quantity (2026-12-30) | Keeps the in-stock rule strict without hiding possible deals |

## Confirmed product scope
Requested by the owner on 2026-12-30.

| ID | Decision | Rationale |
| --- | --- | --- |
| PROD-001 | Saved customer profiles with temporary overrides are a priority feature | Recurring client requests with small variations |
| PROD-002 | An input box captures the specs of the hardware being replaced | Compare current with recommended |
| PROD-003 | Pasted website URLs are a candidate source alongside uploaded inventory | Find candidates outside distributor files |
| PROD-004 | The app supports Windows and Linux first, with macOS secondary | Desktop use without hosting |
| PROD-005 | Build incrementally, validating each major component before the next | Catch problems early |
| PROD-006 | Each imported inventory is a temporary session, held in memory whenever practical and discarded on close or new session | Inventory changes daily; this is an analysis tool, not inventory management |
| PROD-007 | No inventory database, inventory history, price history or saved search results | Same |
| PROD-008 | Basic preferences and customer profiles may be saved locally, separate from inventory | Reuse without keeping inventory |
| PROD-009 | No hosting, web server, cloud infrastructure or user accounts required | Keep the app simple |
| PROD-010 | No inventory data or file passwords in logs, crash reports or persistent browser storage | Confidentiality |
| PROD-011 | Large inventories must not freeze the interface | Usability |
| PROD-012 | More distributors can be added later, each import still a temporary session | Growth without redesign |

## Working technical policies — proposed for approval
| ID | Proposal | Status |
| --- | --- | --- |
| TECH-001 | Deterministic gates independent of LLM | Proposed |
| TECH-002 | Original rows kept beside interpreted values, in memory only | Revised 2026-12-30 by PROD-006; stored tables dropped |
| TECH-003 | Unknown mandatory attributes route to review, not pass | Proposed |
| TECH-004 | Versioned rule engine and transparent scoring | Proposed |
| TECH-005 | Saved profiles with temporary search overrides | Superseded by PROD-001 |
| TECH-006 | AI enrichment optional with source-tagged facts | Proposed |
| TECH-007 | Begin with a single-vendor MVP | Proposed |
| TECH-008 | Electron, React and TypeScript, with no database | **Approved by owner 2026-12-30**; SQLite was proposed and rejected; alternatives in MVP_PROPOSAL.md |
| TECH-009 | Rules, parsing and recommendations are modular and independent of the interface | **Approved by owner 2026-12-30** |
| TECH-010 | Simple ordering in the MVP; weighted scoring after calibration | Proposed 2026-12-30 |
| TECH-011 | Web-page values require user review; no bypassing of site restrictions | Proposed 2026-12-30 |
| TECH-012 | Known consumer models hidden unless requested; unknown class goes to review | Proposed 2026-12-30 |
| TECH-013 | No exceptions to the RAM or MAR rules in the MVP | Proposed 2026-12-30 |
| TECH-014 | One background process per session, ended to discard its data | Proposed 2026-12-30 |
| TECH-015 | Column matching per distributor counts as a saved preference (headings only) | Proposed 2026-12-30 |
| TECH-016 | "Copy shortlist" button in the MVP | Proposed 2026-12-30 |

## Open decisions
- Approval of the remaining MVP proposals (TECH-010 to TECH-016).
- Initial accepted import formats and encrypted file support.
- Warranty requirements for Open Box and Certified Renewed.
- How to establish CPU age and exceptional-value threshold.
- How a finished shortlist leaves the app.
- What counts as business-class for renamed Dell/HP lines and edge cases.

## Decision process
For each architectural change, add: ID, date, decision, alternatives, rationale, consequences, approval status and links to implementation/tests. Do not silently convert proposals into approved requirements.
