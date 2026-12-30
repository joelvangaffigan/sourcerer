# Architecture — Proposed Boundaries

**Status:** Planning only, no code implemented. A stack is proposed in [MVP_PROPOSAL.md](MVP_PROPOSAL.md) and awaits approval. The implementation should remain maintainable by a small MSP team.

## Workflow

```text
Vendor upload    -> File/format adapter  \
                                          -> Raw immutable import -> Normalizer
Pasted page link -> Page reader + review /
  -> Product/stock/condition classifier -> Spec extraction/enrichment
  -> Deterministic eligibility engine (company rules + profile + overrides)
  -> Explainable ordering -> Comparison with current computer
  -> Search / comparison / export UI
```

## Suggested modules
1. **Import:** file validation, format detection, password-decryption adapter where supported, row parsing, dedupe, diagnostics. A separate web-page adapter reads pasted links and produces the same raw records after user review.
2. **Normalization:** canonical SKU/price/currency/quantity/condition/specs plus raw-value preservation.
3. **Rules:** in-stock gate, installed RAM >=16GB, MAR exclusion, per-customer hard requirements, business-family policy, CPU age exception review.
4. **Enrichment:** optional manufacturer reference lookup (cite exact SKU evidence), CPU catalog, warranty/dock compatibility verification.
5. **Ranking:** deterministic ordering first; versioned scoring with auditable evidence and configurable weights once calibrated.
6. **Search:** structured query and optional AI-assisted natural-language-to-filter translation.
7. **Application UI:** snapshot status, import history, inventory explorer, customer profile and overrides, current-computer entry, shortlist, comparison, flags and export.
8. **Persistence:** vendor data, immutable imports, normalized specs, scenarios and evaluation history.

## Proposed stack (awaiting approval)
Electron, TypeScript, React and a local SQLite file, packaged for Windows, macOS and Linux. Reasons, alternatives and risks are in [MVP_PROPOSAL.md](MVP_PROPOSAL.md#2-recommended-stack).

```text
packages/core      Parsing, normalization, rules, comparison. No Electron, database or network code.
apps/desktop
  main process     Files, SQLite, page reading, decryption
  preload          Small, typed set of allowed calls
  renderer         React interface. No direct file, database or network access.
fixtures           Synthetic files and saved test pages only
```

Keeping `core` independent lets the same rules run on a server later if sharing is needed.

## Deterministic vs AI responsibilities
**Deterministic:** money, unit conversion, exact SKU matching, stock/quantity, condition exclusion, RAM requirement, required OS, user filters, age/reference lookups, final eligibility and score calculations.

**AI-assisted (optional):** interpreting natural-language search, extracting uncertain text fields into a structured proposal, writing rationale, identifying likely anomaly candidates. Validate AI-derived proposals against source records and schemas. Display uncertainty; AI may not override hard gates or fabricate values.

## Security and operational constraints
- Public GitHub repository: **never commit vendor password, private inventory, customer data, API keys or purchase contracts**.
- Store runtime credentials outside code, use secrets/environment management; ensure decrypted temporary files are handled securely and deleted.
- Validate uploads and constrain size/type; avoid unsafe spreadsheet macro execution.
- Treat pasted links and page content as untrusted: `http`/`https` only, refuse local and private addresses on every redirect, limit size and time, and isolate page scripts from the app.
- Read a page only when the user asks. Do not bypass sign-ins, bot checks or access restrictions.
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
Stack approval, inventory sizes and formats, user count and data sharing, installer signing, and cost budget.
