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

## Working technical policies — proposed for approval
| ID | Proposal | Status |
| --- | --- | --- |
| TECH-001 | Deterministic gates independent of LLM | Proposed |
| TECH-002 | Immutable raw imports plus normalized snapshot tables | Proposed |
| TECH-003 | Unknown mandatory attributes route to review, not pass | Proposed |
| TECH-004 | Versioned rule engine and transparent scoring | Proposed |
| TECH-005 | Saved profiles with temporary search overrides | Proposed / post-MVP |
| TECH-006 | AI enrichment optional with source-tagged facts | Proposed |
| TECH-007 | Begin with single-vendor, single-team MVP | Proposed |

## Open decisions
- Backend, frontend, database and deployment model.
- Initial accepted import formats and encrypted file support.
- Whether PCW exports are complete snapshots or incremental.
- Whether unknown stock quantity with positive stock flag can be recommended (baseline assumes quantity must be available for results).
- Warranty requirements for Open Box and Certified Renewed.
- How to establish CPU age and exceptional-value threshold.
- Multi-user access, client privacy and export destinations.
- What counts as business-class for renamed Dell/HP lines and edge cases.

## Decision process
For each architectural change, add: ID, date, decision, alternatives, rationale, consequences, approval status and links to implementation/tests. Do not silently convert proposals into approved requirements.
