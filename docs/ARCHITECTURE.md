# Architecture

**Status:** Planning only, no code implemented. The stack and the temporary-session design are confirmed owner decisions (see [DECISIONS.md](DECISIONS.md)). Details marked proposed await approval. The implementation should remain simple and maintainable by a small MSP team.

## Purpose
Sourcerer is a temporary inventory analysis tool, not an inventory management system. Each use starts with a fresh distributor file. Nothing from that file outlives the session.

## Workflow

```text
Distributor file -> File/format adapter  \
                                          -> Original rows -> Normalizer
Pasted page link -> Page reader + review /
  -> Product/stock/condition classifier -> Spec extraction
  -> Deterministic eligibility engine (company rules + profile + overrides)
  -> Explainable ordering -> Comparison with current computer
  -> Search / comparison / shortlist

New session or app closed -> everything above is discarded
```

## Stack
Electron, TypeScript and React, packaged for Windows and Linux first, with macOS secondary. No database, web server, cloud service or user accounts. Reasons and alternatives are in [MVP_PROPOSAL.md](MVP_PROPOSAL.md#2-stack).

```text
packages/core       Parsing, normalization, rules, recommendations, comparison.
                    No Electron, interface, disk or network code.
apps/desktop
  main process      Windows, file dialog, saved settings, page reading
  session process   Holds the inventory in memory and runs core
  preload           Small, typed set of allowed calls
  renderer          React interface. No direct file or network access.
fixtures            Synthetic files and saved test pages only
```

## Inventory sessions (process layout proposed)
- A session holds one inventory file, plus any product pages the user adds to it.
- Each session runs in its own background process. Starting a new session or closing the app ends that process, which releases all of its memory at once.
- Parsing and searching happen there, so the interface stays responsive. The import shows progress and can be cancelled.
- The interface requests only the rows it is showing, never the whole file.
- Password-protected files are decrypted in memory. No decrypted temporary file is written.
- If the session process fails, the user is told to load the file again. Nothing is recovered from disk.

## What is saved
Customer profiles, basic preferences and column matching per distributor, as small settings files in the app's own folder. They are kept by a separate module that has no access to inventory data. See [DATA_MODEL.md](DATA_MODEL.md).

## Modules
1. **Distributor adapters:** file validation, format detection, decryption, column matching. A new distributor is a new adapter or mapping, with no change to the rules.
2. **Page reader:** reads pasted links and produces the same records as a file, after user review.
3. **Normalization:** SKU, price, currency, quantity, condition and specs, keeping the originals.
4. **Rules:** in-stock gate, installed RAM >=16GB, MAR exclusion, customer requirements, business-family policy, CPU age review.
5. **Recommendations:** deterministic ordering with a stated reason for each position, and comparison with the current computer.
6. **Settings:** profiles and preferences.
7. **Interface:** load screen, session status, inventory table, profile and overrides, current-computer entry, shortlist, warnings.

## Deterministic vs AI responsibilities
**Deterministic:** money, unit conversion, exact SKU matching, stock/quantity, condition exclusion, RAM requirement, required OS, user filters, age/reference lookups, final eligibility and score calculations.

**AI-assisted (optional):** interpreting natural-language search, extracting uncertain text fields into a structured proposal, writing rationale, identifying likely anomaly candidates. Validate AI-derived proposals against source records and schemas. Display uncertainty; AI may not override hard gates or fabricate values.

## Security and operational constraints
- Public GitHub repository: **never commit vendor password, private inventory, customer data, API keys or purchase contracts**.
- Never write inventory data or file passwords to logs, crash reports, temporary files or persistent browser storage.
- Keep crash reporting off, because a crash report can contain memory. Use an in-memory browser session, with no local storage or disk cache.
- Discard a file password as soon as the file is open.
- The operating system may move memory to disk through its swap or hibernation file. The app cannot prevent that; full-disk encryption covers it.
- Validate files and limit size, type and decompressed size; avoid unsafe spreadsheet macro execution.
- Treat pasted links and page content as untrusted: `http`/`https` only, refuse local and private addresses on every redirect, limit size and time, and isolate page scripts from the app.
- Read a page only when the user asks. Do not bypass sign-ins, bot checks or access restrictions.
- Logs may hold counts, timings and error codes, but never row contents, SKUs, prices or file names.
- Show when the file was loaded and last modified; list unknown availability visibly.
- Separate proprietary fixture datasets from synthetic test fixtures.

## Testing and quality gates
- Unit tests for stock/condition/RAM gates, normalization, CPU reference mapping, anomaly states.
- Fixture tests for misleading descriptions: 'MAR Renewed', 'Manufacturer Refurbished', '8GB expandable to 32GB', non-US keyboards and missing webcam text.
- End-to-end test with redacted or synthetic sample inventory.
- Verify explanations match the reasons used for ordering.
- Leak test: load a file containing marker values, close the session, then search the app's folder and logs for those values.
- Session test: after a new session starts, no value from the previous one can be reached.
- Speed test with a large synthetic file. **Proposed target:** 50,000 rows load within 10 seconds on a typical office computer, with the interface responsive throughout. Confirm against real PCW row counts.

## Architecture decisions needed
Real inventory sizes and formats, Windows signing, and how a finished shortlist leaves the app.
