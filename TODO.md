# TODO — Open Questions and Verification

**Status:** Not started, 2026-12-30. Checkboxes record work only after verified.

## Requirements and sample data
- [ ] Obtain sanitized **current PCW** sample(s); determine real format: XLSX, XLS, CSV, TXT, structured text, etc.
- [ ] Confirm encryption method and supported password-protected file types. Do **not** commit credentials.
- [ ] Determine vendor field names and stock semantics (numeric quantity, 'in stock', warehouse, backorder).
- [ ] Confirm whether updates are full snapshots or delta feeds.
- [ ] Confirm condition codes, especially Manufacturer Renewed vs Microsoft Authorized Refurbisher (MAR).
- [ ] Decide whether Certified Renewed / Open Box require minimum warranty or other buyer checks.
- [ ] Clarify behavior when price, quantity or OS edition is missing.
- [ ] Confirm data retention needs and whether proprietary vendor inventory may be stored in deployed app.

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
- [ ] Compare stack options and choose frontend, backend, DB and deployment target.
- [ ] Decide local-only vs authenticated multi-user hosting.
- [ ] Create minimal synthetic fixtures for each edge case.
- [ ] Specify initial import error UI and duplicate SKU behavior.
- [ ] Decide first-page filters and shortlist scoring rubric.
- [ ] Confirm what constitutes 'best value' across condition tiers.
- [ ] Decide quotation/export formats, if any, for MVP.
- [ ] Establish test runner, linting, CI and issue workflow.

## MVP implementation (no work claimed yet)
- [ ] Build import parser and durable source snapshot persistence.
- [ ] Build normalization for price, SKU, stock, CPU, RAM, condition.
- [ ] Build deterministic policy gate engine with unit tests.
- [ ] Build anomaly warnings with confidence classifications.
- [ ] Build searchable inventory interface.
- [ ] Build customer scenario filtering and recommendation outputs.
- [ ] Run acceptance tests from PRODUCT_REQUIREMENTS.md.
- [ ] Update README, roadmap, decisions and changelog when implementation begins.

## Questions for project owner
- [ ] Is the app initially personal/internal-use, or intended for commercial MSP resale?
- [ ] Where will Sourcerer be hosted and who needs access?
- [ ] What are target inventory row counts and refresh frequency?
- [ ] What exact export or quoting workflow should be supported first?

Do not mark checkboxes complete without evidence (commit, test result, reviewed document, or confirmed answer).
