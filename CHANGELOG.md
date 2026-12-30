# Changelog

All notable documentation and implementation changes are recorded here.

## 2026-12-30 — Temporary inventory sessions
- Recorded owner approval of Electron, React and TypeScript.
- Replaced the planned SQLite storage with in-memory sessions that are discarded on close or new session.
- Removed inventory history, price history, saved results, hosting and accounts from the plan.
- Limited saved data to customer profiles and basic preferences.
- Made Windows and Linux the first targets, with macOS secondary.
- Added leak, session and large-file tests to the plan.
- **No app code implemented yet.**

## 2026-12-30 — Architecture and MVP proposal
- Added docs/MVP_PROPOSAL.md: recommended stack, MVP, conflicts and gaps, first milestone, open questions.
- Recorded new owner requests: saved profiles with temporary overrides in the MVP, current-hardware input, product page links, and Windows, macOS and Linux versions.
- Reorganized the roadmap into five MVP milestones.
- Updated the requirements, architecture, data model, decisions, README and TODO to match.
- Added AGENTS.md and CLAUDE.md with working instructions.
- Recorded the owner's decision that items in stock without a count go to review (BIZ-011).
- **No app code implemented yet.**

## 2026-12-30 — Initial project documentation
- Added README describing Sourcerer and its initial PCW inventory focus.
- Documented product requirements, minimum RAM and inventory eligibility.
- Captured accepted hardware conditions and MAR Renewed exclusion.
- Documented required SKU, price, original description and available quantity fields.
- Defined a proposed normalized data model, architecture boundaries, roadmap and TODO verification checklist.
- **No app code or functionality implemented yet.**
