# Architecture and MVP Proposal

**Status:** Revised 2026-12-30. The owner has approved the stack and the temporary-session design. The remaining proposals await approval. Nothing here is implemented. Business rules stay in [PROCUREMENT_RULES.md](PROCUREMENT_RULES.md); this document covers what to build first and with what.

## 1. What Sourcerer does

Sourcerer turns a distributor's inventory file into a short, defensible list of computers to buy for a specific customer. It is a temporary analysis tool, not an inventory management system: each use starts with a fresh file, and the inventory is discarded afterward. Someone imports a file or adds a product page, picks a customer profile, adjusts it for this one request, describes the machine being replaced, and gets a shortlist that explains itself.

Four principles shape every design choice:

- **Fixed rules decide, not AI.** A computer qualifies only if it is in stock, has at least 16 GB of installed RAM, and is not MAR Renewed. A customer can make the rules stricter but not looser.
- **Unknown is an answer.** A missing webcam, stock count or RAM size is shown as "verify" and sent to review. It is never guessed.
- **The vendor's own words are shown.** Every result has the exact SKU, price, original description and quantity, plus the time the file was loaded.
- **Inventory is temporary.** It lives in memory and is gone when the session ends.

## 2. Stack

A desktop app for Windows and Linux first, with macOS secondary. It needs no database, server, cloud service or account.

| Part | Choice | Why |
| --- | --- | --- |
| Desktop shell | Electron | One codebase for all three systems, with the same browser engine on each |
| Language | TypeScript throughout | One language for the interface, the rules and the packaging |
| Interface | React | Suits a filter-heavy table and side-by-side comparison |
| Inventory | Memory only, in a background process per session | Keeps the interface responsive, and ending the process discards everything |
| Saved settings | Small local files for profiles and preferences | Too little data to need a database |
| Rules and parsing | Plain TypeScript package with no Electron or interface code | Testable alone, and new distributors can be added without touching the interface |
| Tests | Vitest for rules and parsing, Playwright for the app | Rules get tested without launching the app |
| Installers | electron-builder, run by GitHub Actions on each system | Each system's installer is built and tested on that system |

### Alternatives considered

| Option | Why not |
| --- | --- |
| Tauri | Smaller installers, but it uses each system's own browser engine and adds Rust. Three engines means more differences to test, including when reading product pages. |
| Python with a web interface | Best spreadsheet libraries, but bundling Python into three desktop installers adds a second runtime to maintain. |
| Hosted web app | Runs anywhere without installers, but needs hosting and sign-in, which the owner has ruled out. |
| Local database | Adds storage the app is meant to avoid. Daily files are searched once and discarded. |

### Costs and risks

- **Signing.** Windows and macOS both warn about or block unsigned apps. Smooth Windows installs need a signing certificate or service, and macOS needs a paid Apple Developer membership. Unsigned builds are fine for internal testing, so this can wait until wider distribution. See [Electron's signing guide](https://www.electronjs.org/docs/latest/tutorial/code-signing).
- **Closing loses the shortlist.** This follows from the design, so the user needs a way to take the result with them. Section 3 proposes a copy button.
- **No sharing between computers.** Profiles stay on the computer where they were made.
- **Size and updates.** Electron installers are large, and Electron needs regular version updates to stay secure.
- **Memory.** Very large Excel files expand several times when opened. The app limits file size and explains a refusal instead of crashing.
- **Excel library.** A trial on 2026-12-30 opened a synthetic password-protected `.xlsx` in Node using `officecrypto-tool`, and rejected a wrong password. The common reader used in that trial, ExcelJS, has had no stable release since 2023 and pulls in packages with known vulnerabilities, so it should not be adopted as is. Milestone 1 must choose a maintained reader. Real PCW files are untested.

## 3. MVP

### Included

1. **Import** CSV, delimited text and `.xlsx`, including password-protected `.xlsx`. The user matches the file's columns to Sourcerer's fields once per vendor, and the match is remembered. Only the column headings are saved.
2. **Inventory table** with search, filters, load time and a report of rows that could not be read.
3. **Eligibility** as eligible, review or ineligible, with the reason for each.
4. **Customer profiles** with temporary overrides (section 4).
5. **Current computer** entry and comparison (section 5).
6. **Product page links** as an additional source (section 6).
7. **Shortlist** with side-by-side comparison, warnings and all mandatory fields. **Proposed:** a "Copy shortlist" button, so the result can be pasted into an email or ticket before the session ends.
8. **Installers** for Windows and Linux. macOS follows if it needs little extra work.

### Not included

**Ruled out by the owner:** an inventory database, inventory or price history, saved search results, hosting, a web server, cloud services and user accounts.

**Later, if wanted:** client-facing exports and quotes, AI features, weighted scores, CPU benchmarks, manufacturer lookups, and recommendation rules for peripherals.

**Ordering instead of scoring.** The MVP sorts eligible items by how many preferences they meet, then condition tier, then price. Weighted scores need calibration against real inventory, and an uncalibrated score would look more certain than it is.

## 4. Customer profiles and overrides

Each requirement in a profile is marked **must** or **prefer**. A "must" decides eligibility; a "prefer" affects order only.

Example with a saved "Dental Office" profile:

| Requirement | Saved profile | This search | Used |
| --- | --- | --- | --- |
| Type | Laptop (must) | | Laptop |
| Screen | 14 in (must) | 16 in | **16 in** |
| Installed RAM | 16 GB (must) | 32 GB | **32 GB** |
| Operating system | Windows 11 Pro (must) | | Windows 11 Pro |

- Overridden values are visibly marked, and one action resets them.
- The profile changes only through a separate "Save to profile" action.
- An override cannot go below the company minimums, such as 16 GB of RAM.
- Overrides are discarded with the session. Profiles are kept.
- Screen sizes match by class, so "14 in" includes 14.0 and 14.1. Exact ranges need approval.

## 5. The computer being replaced

One box accepts pasted text, such as a line from an inventory tool or a typed description. Sourcerer fills in the fields it recognizes, and the user corrects or completes them. The original text stays visible, and everything in the box is discarded with the session.

The shortlist then shows each candidate against the current computer, field by field, as higher, same, lower, different or unknown. A lower value, such as less storage or a missing port, is highlighted. CPUs are compared by generation and age, not by a performance claim, until a benchmark source is approved.

This box describes one computer. It should not hold customer names, usernames or serial numbers.

## 6. Product page links

The user pastes one or more links. Sourcerer opens each page once and fills in what it can. The user reviews every field before the item becomes a candidate.

1. Read the structured product data that many stores publish. Where present, it can include price, stock status, condition and SKU, though [stock, condition and SKU are optional](https://developers.google.com/search/docs/appearance/structured-data/merchant-listing).
2. Otherwise, look for labeled values in the page.
3. If the page cannot be read, the user pastes the page's text or types the details.

**Limits to expect.** Some stores block automated reading, and Sourcerer will not try to get around that. Pages that need a sign-in use the paste option. Most stores show "in stock" without a count, so those items go to review until the user confirms the quantity. A web price can change at any time, so the time it was read is always shown.

**Safety.** Only `http` and `https` links are opened. Addresses on the local network are refused, including after a redirect. Pages run isolated from the app and its data. Page text is treated as data, never as instructions.

## 7. Conflicts and gaps

### Conflicts in the documents

| # | Conflict | Proposed resolution |
| --- | --- | --- |
| 1 | An item marked in stock without a count: PROCUREMENT_RULES allows showing "quantity not reported", while PRODUCT_REQUIREMENTS says not to recommend it. | **Decided 2026-12-30:** send it to review until the user confirms the quantity (BIZ-011). |
| 2 | Business class is an eligibility rule in README, but a preference in PROCUREMENT_RULES. | Known consumer models are hidden unless requested. Unknown models go to review. |
| 3 | Saved profiles were post-MVP, but the owner has now prioritized them. | Moved into the MVP. |
| 4 | An 8 GB computer may qualify with an approved RAM upgrade in one place, but the rules cannot be bypassed in another. | It does not qualify in the MVP. An approved-exception process comes later. |
| 5 | MAR Renewed is excluded "by default", which implies a switch, but it is also listed as a hard rule. | No switch in the MVP. |
| 6 | Side-by-side comparison is post-MVP in PRODUCT_REQUIREMENTS but in the MVP phase of ROADMAP. | In the MVP. |
| 7 | The MVP asks for a score, but the weights are uncalibrated. | Simple ordering first, as in section 3. |

### Missing requirements

| # | Gap | Working assumption |
| --- | --- | --- |
| 8 | Current computer, product links and desktop versions were not in the documents. | Added as confirmed requests. |
| 9 | Peripherals are a project goal, but the rules cover computers only. | Peripherals can be imported and searched. The RAM rule does not apply to them, and they are not recommended. |
| 10 | "About three generations old" and "exceptional price" have no definition. | Older CPUs go to an exception review list with no automatic approval. |
| 11 | Distributor cost, web retail price and client price are different things, and markup, tax and shipping are not mentioned. | Prices are shown as given, labeled by source. Nothing is client-facing yet, so cost cannot leak into a client document. |
| 12 | Nothing says how old an import can be before it is stale. | Show when the file was loaded and last modified. Warn if either is more than 24 hours ago. |
| 13 | Web pages may have no SKU, but a SKU is mandatory. | Send to review until the user enters one. |
| 14 | The HP family list predates HP's current names. | Add model-number patterns such as EliteBook 6/8/X, ProBook 4 and EliteDesk 8, [as HP now uses](https://www.hp.com/us-en/newsroom/press-releases/2026/hp-enables-best-work-in-more-places.html), and Dragonfly for older stock. |
| 15 | Warranty rules for Open Box and Certified Renewed are undecided. | Show them labeled, with a "verify warranty" warning. |

## 8. First milestone: import an inventory file

**Goal:** prove that a real inventory file can be read without losing or inventing anything. Every later feature depends on this.

**Build**
- The desktop app with one load screen, one inventory table and a "New session" button.
- A background process that holds the inventory in memory.
- CSV, delimited text and `.xlsx` import, including password-protected `.xlsx`.
- Column matching, saved per vendor.
- Each original row kept in memory next to its interpreted values.
- Interpretation of SKU, price, quantity, stock status, condition and installed RAM only.
- An import report with counts and a reason for each problem row.
- Synthetic test files, and automated tests and unsigned builds on Windows and Linux.

**Do not build:** recommendations, profiles, product links or comparisons.

**Done when**
- [ ] Every source row is either loaded or listed as a problem, and the counts add up.
- [ ] SKU, price, description, quantity and condition match the source exactly, including SKUs with leading zeros.
- [ ] "8GB expandable to 32GB" reads as 8 GB installed.
- [ ] "MAR Renewed" and "Manufacturer Renewed" are never confused.
- [ ] Missing stock shows as unknown, not zero and not available.
- [ ] One bad row does not stop the import.
- [ ] After a new session or closing the app, no inventory value or password is found in the app's folder, logs or browser storage.
- [ ] A large synthetic file loads with the interface still responsive.
- [ ] The app builds and passes its tests on Windows and Linux.
- [ ] The owner has imported a real PCW file on their own computer and confirmed the result.

The remaining milestones are in [ROADMAP.md](ROADMAP.md).

## 9. Questions for the owner

1. Can you provide a PCW sample? Column headings and a few rows with altered values are enough. Do not commit a real file, because this repository is public.
2. Should the MVP include the "Copy shortlist" button?
3. Is this for internal use only, or might it be sold to other MSPs? That affects signing, licensing and whether the repository should stay public.

Only question 1 affects milestone 1, and building can start on synthetic files before it is answered.
