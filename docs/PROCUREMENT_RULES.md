# Procurement Rules

**Status:** Confirmed BRT policy unless marked **Proposed** or **Needs verification**. These rules are independent of any AI model.

## Rule priority
1. **Hard gates:** confirmed in stock and quantity >0 (when provided), installed RAM >=16GB, condition not MAR Renewed, and customer mandatory requirements. Unknown mandatory data -> review/not eligible for an unqualified recommendation.
2. **Candidate classification:** business-class family preferred; uncertain family -> review bucket.
3. **Preferences:** New and Manufacturer Renewed first; Certified Renewed/Open Box considered as value alternatives; contemporary CPUs, good warranty, price/performance.
4. **Anomalies:** visible warnings, not automatic exclusion, unless a customer hard requirement is violated.
5. **Ranking:** deterministic scoring only among eligible items; show rationale and confidence.

## Stock (hard)
- Recommend **in-stock items only**.
- Positive quantity alone is insufficient if the vendor explicitly says backordered/out of stock; contradictory data -> review.
- Unknown stock or null quantity must not be labeled available; an item the vendor marks in stock without a count goes to **review**, shown as "quantity not reported", and is not recommended until the user confirms the quantity.
- Never claim live availability based on an old snapshot. Show source/import time.

## RAM (hard)
- All computers >=16 GB **installed** RAM.
- Customer can raise RAM to 32 GB or higher.
- Max supported/upgradable memory does not satisfy installed RAM.
- Uncertain installed memory -> review.

## Condition taxonomy
| Original / normalized designation | Policy |
| --- | --- |
| New | Preferred |
| Manufacturer Renewed / Manufacturer Refurbished | Accepted, preferred among refurbished |
| Certified Renewed / Certified Refurbished | Evaluate as clearly labeled value candidate; warranty details may need verification |
| Open Box | Evaluate as clearly labeled value candidate; completeness/warranty to verify |
| MAR Renewed / Microsoft Authorized Refurbisher (MAR) | **Excluded by default**, not equivalent to manufacturer-renewed |
| Seller/third-party refurbished / unknown | Review, do not silently classify as Manufacturer Renewed |

Preserve raw condition text and normalized enum plus classifier confidence. **Needs verification:** actual distributor condition codes and warranty policies.

## Business-class families
- Dell: Latitude, Precision, OptiPlex, Dell Pro, Dell Pro Max.
- HP: EliteBook, ProBook, EliteDesk, ProDesk, ZBook, and equivalent renamed commercial lines.
- Lenovo: ThinkPad, ThinkCentre, ThinkStation.
- Other commercial families may qualify after explicit classification.

Marketing prefixes by themselves do not guarantee class. Prefer specific SKU/model evidence. Consumer devices may be shown separately only when requested.

## CPU suitability
- Prefer current and recent generations and appropriate performance class for workload.
- Generally avoid ~three generations old unless exceptional price, all essential criteria satisfied, and an explicit justification is supplied.
- **Proposed:** compute generation/recency using a maintained reference table of model IDs and release periods, not an assumed single numeric increment across Intel Core, Core Ultra and AMD Ryzen families.
- **Proposed:** older-but-exceptional candidate appears in an 'exception review' section, not silently above contemporary candidates.
- Never assume any T-series, U-series, low-power, H-series etc. is universally bad or good. Compare expected sustained performance, power/thermal envelope and workload.
- CPU benchmarks are optional enrichment, need method, source/date and comparability warnings.

## Configuration checks
Flag and classify as **Confirmed issue**, **Potential concern**, or **Verify specification**.

**Laptop:** webcam/microphone, keyboard language/layout (US QWERTY), screen size/resolution/panel, USB-C video/charging, Thunderbolt/USB4/dock support, Ethernet if required, weight, battery, memory soldering, SSD size, Windows Pro licensing, graphics suitability.

**Desktop:** Ethernet/Wi-Fi as required, monitor outputs/count, unusual CPU/power budget, proprietary power/components, expansion limits, OS/license, storage, missing standard accessories/peripherals, discrete GPU if needed.

If data is missing, show 'not confirmed' or 'verify'; do not claim absent. Do not exclude flagged-but-eligible products by default.

## Customer overrides
Customer requirements can narrow eligible devices (e.g. 32GB RAM, 15-16-inch display, discrete GPU, Dell SD25TB4 dock compatibility). Temporary changes do not alter profile defaults. Overrides cannot quietly disable organization hard gates; explicit authenticated exception workflow is future work.

## Ranking policy (**Proposed**)
- Separate eligibility from value score.
- Use transparent dimensions: workload fit, CPU, RAM, storage, business-class quality, warranty/condition, price, availability and upgradeability.
- Report tradeoffs rather than asserting one 'best' on missing data.
- Avoid unreliable cross-vendor CPU ranking without supporting evidence.
- Scores/weights and thresholds require calibration with real inventory.

## Mandatory result columns
**SKU | Price | Original Description | Quantity Available**; also manufacturer/model, condition, CPU, RAM, storage, OS, screen if relevant, warnings, provenance and reasoning.

## Test cases
- 'Manufacturer Renewed' passes condition gate; 'MAR Renewed' fails.
- 'Certified Renewed' and 'Open Box' remain separately labeled optional-value tiers.
- 0 stock, out-of-stock, negative/unknown quantity fail unconditional in-stock filtering.
- 8GB installed + 32GB max fails RAM gate.
- Missing webcam data warns 'verify'; explicitly absent webcam warns 'confirmed missing'.
- Explicit foreign keyboard layout is flagged.
- 3-generation-old CPU is exception review only, with exceptional-price explanation.
