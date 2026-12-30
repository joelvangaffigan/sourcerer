# Architecture — Proposed Boundaries

**Status:** Planning only, no stack selected or code implemented. The implementation should remain maintainable by a small MSP team.

## Workflow

```text
Vendor upload -> File/format adapter -> Raw immutable import -> Normalizer
  -> Product/stock/condition classifier -> Spec extraction/enrichment
  -> Deterministic eligibility engine -> Explainable scoring
  -> Search / comparison / export UI
```

## Suggested modules
1. **Import:** file validation, format detection, password-decryption adapter where supported, row parsing, dedupe, diagnostics.
2. **Normalization:** canonical SKU/price/currency/quantity/condition/specs plus raw-value preservation.
3. **Rules:** in-stock gate, installed RAM >=16GB, MAR exclusion, per-customer hard requirements, business-family policy, CPU age exception review.
4. **Enrichment:** optional manufacturer reference lookup (cite exact SKU evidence), CPU catalog, warranty/dock compatibility verification.
5. **Ranking:** versioned deterministic scoring with auditable evidence and configurable weights.
6. **Search:** structured query and optional AI-assisted natural-language-to-filter translation.
7. **Application UI:** snapshot status, import history, inventory explorer, customer search scenario, shortlist, comparison, flags and export.
8. **Persistence:** vendor data, immutable imports, normalized specs, scenarios and evaluation history.

## Technical options to evaluate
- **Web UI:** React + TypeScript or a simpler server-rendered frontend.
- **Backend:** Python FastAPI (strong data parsing ecosystem) or TypeScript full-stack.
- **Storage:** SQLite for simplest single-user/local MVP; Postgres for multi-user/hosted deployment and growth.
- **Deployment:** Docker Compose with persistent storage, or managed deployment if requirements justify.
These are options, **not approved decisions**. Claude should compare operational burden, implementation complexity, reliability and developer familiarity before selecting.

## Deterministic vs AI responsibilities
**Deterministic:** money, unit conversion, exact SKU matching, stock/quantity, condition exclusion, RAM requirement, required OS, user filters, age/reference lookups, final eligibility and score calculations.

**AI-assisted (optional):** interpreting natural-language search, extracting uncertain text fields into a structured proposal, writing rationale, identifying likely anomaly candidates. Validate AI-derived proposals against source records and schemas. Display uncertainty; AI may not override hard gates or fabricate values.

## Security and operational constraints
- Public GitHub repository: **never commit vendor password, private inventory, customer data, API keys or purchase contracts**.
- Store runtime credentials outside code, use secrets/environment management; ensure decrypted temporary files are handled securely and deleted.
- Validate uploads and constrain size/type; avoid unsafe spreadsheet macro execution.
- Log import diagnostics without leaking original confidential rows or secrets.
- Track import timestamp; list stale/unknown availability visibly.
- Require authentication and access controls before adding shared or hosted multi-user production data.
- Separate proprietary fixture datasets from synthetic test fixtures.

## Testing and quality gates
- Unit tests for stock/condition/RAM gates, normalization, CPU reference mapping, anomaly states.
- Fixture tests for misleading descriptions: 'MAR Renewed', 'Manufacturer Refurbished', '8GB expandable to 32GB', non-US keyboards and missing webcam text.
- End-to-end test with redacted or synthetic sample inventory.
- Verify ranking explanations reproduce scoring inputs.
- Ensure export retains mandatory fields and provenance.

## Architecture decisions needed
Deployment target, approved implementation languages, inventory sizes and formats, confidentiality of production data, whether internet/spec enrichment is available, user count, cost budget, and customer profile storage.
