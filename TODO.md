# TODO — Open Questions and Verification

**Status:** Discovery, 2026-12-30. Stack and temporary-session design approved; remaining MVP proposals await approval. Checkboxes record work only after verified.

## Requirements and sample data
- [ ] Obtain sanitized **current PCW** sample(s); determine real format: XLSX, XLS, CSV, TXT, structured text, etc.
- [ ] Confirm encryption method and supported password-protected file types. Do **not** commit credentials.
- [ ] Determine vendor field names and stock semantics (numeric quantity, 'in stock', warehouse, backorder).
- [x] Confirm whether updates are full snapshots or delta feeds. A fresh file is loaded for each use (PROD-006).
- [ ] Confirm condition codes, especially Manufacturer Renewed vs Microsoft Authorized Refurbisher (MAR).
- [ ] Decide whether Certified Renewed / Open Box require minimum warranty or other buyer checks.
- [ ] Clarify behavior when price, quantity or OS edition is missing.
- [x] Confirm data retention needs. Inventory is never stored (PROD-006, PROD-007).

## Hardware technical verification
- [ ] Build maintained CPU model/generation table for Intel Core, Core Ultra, AMD Ryzen/PRO; define recency calculation.
- [ ] Define an objective exceptional-price exception process for ~3-generation-old CPU listings.
- [ ] Validate HP/Dell/Lenovo new business-family branding and exceptions.
- [ ] Confirm how to distinguish installed memory vs upgradable maximum from terse descriptions.
- [ ] Confirm precise webcam/keyboard-layout detection and 'not specified' behavior.
- [ ] Determine manufacturer SKU/part-number verification and warranty source.
- [ ] Define confidence and provenance for docking compatibility (e.g., Dell Thunderbolt dock with HP laptop).
- [ ] Establish workload tiers: general office, medical/dental, Bluebeam, QuickBooks/WorldShip.

## Architecture and UX
- [x] Approve the stack: Electron, React and TypeScript, no database (TECH-008).
- [ ] Approve the remaining MVP proposals (TECH-010 to TECH-016).
- [x] Decide local-only or hosted: local only, no accounts (PROD-009).
- [ ] Choose a maintained `.xlsx` reader (ExcelJS is unmaintained and has vulnerable dependencies).
- [ ] Decide when to pay for Windows signing, and macOS signing if that version ships.
- [ ] Approve screen-size classes (for example, what counts as 14 in).
- [ ] Set the age at which an import is stale (proposed: 24 hours).
- [ ] Create minimal synthetic fixtures for each edge case.
- [ ] Specify initial import error UI and duplicate SKU behavior.
- [ ] Decide first-page filters and approve simple shortlist ordering.
- [ ] Confirm what constitutes 'best value' across condition tiers.
- [ ] Decide quotation/export formats, if any, for MVP.
- [ ] Establish test runner, linting, CI and issue workflow.

## MVP implementation (no work claimed yet)
- [ ] Build in-memory inventory sessions and the import parser.
- [ ] Build the leak test and the large-file speed test.
- [ ] Build normalization for price, SKU, stock, CPU, RAM, condition.
- [ ] Build deterministic policy gate engine with unit tests.
- [ ] Build anomaly warnings with confidence classifications.
- [ ] Build searchable inventory interface.
- [ ] Build saved customer profiles with temporary overrides.
- [ ] Build current-computer entry and comparison.
- [ ] Build recommendation outputs and shortlist.
- [ ] Build product page link reading with user review.
- [ ] Build and test on Windows and Linux; macOS afterward.
- [ ] Run acceptance tests from PRODUCT_REQUIREMENTS.md.
- [ ] Update README, roadmap, decisions and changelog when implementation begins.

## Questions for project owner
- [ ] Is the app initially personal/internal-use, or intended for commercial MSP resale?
- [x] Can an item marked in stock without a count be recommended? No, it goes to review (BIZ-011).
- [ ] Should any prices include markup, tax or shipping?
- [ ] How many rows does a typical PCW file have? (Refresh is daily.)
- [ ] Should the MVP include a "Copy shortlist" button?
- [ ] What exact export or quoting workflow should be supported first?

Do not mark checkboxes complete without evidence (commit, test result, reviewed document, or confirmed answer).
