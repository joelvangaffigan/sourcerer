# Product Requirements

**Status:** Working requirements baseline, 2026-12-30. No features implemented.

## Purpose and success criteria
Sourcerer helps an MSP move from a fresh distributor inventory file to a defensible customer hardware shortlist within minutes, with no invented prices or specifications. It is a temporary analysis tool, not an inventory management system: a new file is loaded for each use, and inventory is discarded afterward. It is initially for BRT using PCW inventory, with extensibility for more vendors later.

## Users and primary jobs
- MSP owner / procurement: find appropriate business-class hardware rapidly; inspect price, quantity, condition and suitability.
- Sales / technical consultant: compare options for a customer, identify limitations, generate evidence-backed recommendations.
- Whoever sets up the app: match distributor columns, manage profiles, review import problems. There are no accounts or roles.

## MVP (P0)
The scope below reflects the owner's requests of 2026-12-30. Build order is in ROADMAP.md.

1. Import at least CSV and plain text, with ingestion adapters for other formats after examination of real input samples. Support XLSX/password-protected files where practical; document unsupported encryption cases.
2. Parse/normalize products, preserving raw description, exact SKU, stock indicator, price, condition, source and import timestamp. Provide per-record parse warnings and import summary.
3. Search and filter by manufacturer, product family, device type, display size, CPU, installed RAM, storage, condition, price and stock.
4. Apply hard eligibility rules deterministically: confirmed in stock, >=16 GB installed RAM for computers, and no MAR Renewed; customer constraints must be enforced. No undocumented bypass.
5. Classify business/consumer product families and CPU age with confidence indicators. Unresolved class or CPU family should be 'review' rather than automatic favorable classification.
6. Detect anomalies, label *confirmed / potential / verify*, and do not automatically discard otherwise eligible anomalies.
7. Display a comparable shortlist with **SKU, price, original vendor description, quantity available**; include condition, specs, explanation and warnings, with side-by-side comparison. **Proposed:** simple ordering instead of a weighted score until weights are calibrated.
8. Save reusable customer requirement profiles (for example, "Dental Office"). Any requirement can be overridden for one search without changing the saved profile or weakening the baseline rules.
9. Expose import freshness and data provenance; never present a loaded file as live stock.
10. Provide unit tests for parsing and every hard-rule decision, including unknown stock, MAR vs manufacturer renewed, sub-16GB RAM and missing attributes.
11. Provide an input box for the current specs of the hardware being replaced, and compare candidates against them.
12. Accept pasted website URLs as a source of candidates, alongside uploaded inventory files. Extracted values are reviewed by the user before use.
13. Run as a desktop application on Windows and Linux, with macOS as a secondary target. No hosting, server, cloud service or account is needed.
14. Hold inventory in memory only, and discard it when the app closes or a new session starts. Keep no inventory history, price history or earlier results.
15. Save profiles and basic preferences locally, separate from inventory.
16. Process large inventories without freezing the interface.
17. Never write inventory data or file passwords to logs, crash reports or persistent browser storage.

## Post-MVP (P1/P2)
- Exports for internal/client use.
- Recommendation rules for peripherals.
- Multi-vendor import adapters, per-vendor terminology mapping.
- Manufacturer spec enrichment with SKU/configuration-specific provenance.
- CPU performance references and refreshed generation mapping.
- Natural-language query interpretation with visible interpreted criteria.
- Optional AI rationale/description extraction, never bypassing hard rules.
- Quoting integrations only after demand established.

## Representative scenarios
**Dental / medical office:** compact, reliable business desktop or 14/16-inch business laptop, minimum 16 GB, Windows 11 Pro where needed, competitive lifecycle cost.

**Construction with Bluebeam:** 15-16-inch business notebook, 32 GB installed, good sustained CPU performance, graphics and display adequacy, dock compatibility; weight matters.

**QuickBooks + WorldShip:** business desktop, 16 GB minimum, modern mainstream CPU (watch low-power 'T' and similar variants), SSD, Win 11 Pro and required ports; do not automatically reject lower-power CPUs if workload supports them.

**Nonprofit general office:** budget-conscious business system, M365/browser/video meeting suitability, 16 GB minimum and reasonable longevity.

## Output requirements
Every displayed recommendation: exact vendor SKU; price with currency; complete unaltered vendor description; vendor-reported quantity available (an item marked in stock without a count shows 'not reported' and goes to review until the user confirms the quantity); brand/model; condition; normalized CPU/RAM/storage/OS; notebook display size; configuration flags; reasons for recommendation; time the source was loaded.

## Detailed acceptance tests
- New/Manufacturer Renewed, 16 GB, positive stock, business-class candidate passes primary eligibility when other mandatory customer requirements pass.
- MAR Renewed with same specs fails by default.
- Certified Renewed/Open Box is evaluated as a separately labeled conditional value candidate, not silently ranked as New.
- '8GB expandable to 32GB' fails baseline unless explicitly approved to purchase a separately priced RAM upgrade; don't count upgradable capacity as installed.
- Missing stock status or quantity is not marked in stock.
- Webcam not listed -> 'verify webcam', not 'webcam missing'; confirmed absent -> anomaly warning.
- Non-US keyboard explicitly stated -> prominent warning.
- The user can temporarily choose 16-inch/32 GB for a customer without changing a saved default.
- Ranking never overrides hard eligibility rules.
- Bad/partial row never crashes entire import; report parsing issue.
- Source data retains exact vendor terms, including condition and SKU.
- After a new session or restart, no earlier inventory, search or result can be seen or found on disk, while saved profiles and preferences remain.
- Resetting overrides restores the saved profile values exactly.
- Pasted current specs keep the original text; unrecognized fields show as unknown and are never reported as an upgrade or downgrade.
- An unreadable web page offers manual entry and never produces guessed values.
- A link to a local-network address is refused, including after a redirect.

## Open product questions
See TODO.md for real inventory file formats, warranty handling, stock semantics, GPU thresholds, budget definition, matching duplicate SKUs and export format.
