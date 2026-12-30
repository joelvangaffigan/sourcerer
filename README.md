# Sourcerer

**MSP hardware inventory intelligence and procurement assistant**

Sourcerer is a planned application for quickly converting distributor hardware inventory into accurate, explainable, customer-specific purchasing recommendations. Initial distributor: PCW. Initial user: Blue Ridge Technology (BRT). The project is being developed in Claude, with this repository serving as the durable source of truth.

> **Status (2026-12-30):** Requirements and discovery documentation only. The stack (Electron, React, TypeScript) is approved. The rest of the [architecture and MVP proposal](docs/MVP_PROPOSAL.md) awaits approval. No application, imports, integrations, or scoring engine are implemented yet.

Sourcerer is a **temporary analysis tool, not an inventory management system**. A fresh file is loaded for each use, held in memory, and discarded when the app closes or a new session starts. Only customer profiles and basic preferences are saved, on the user's own computer.

## Core workflow

1. Load a fresh vendor inventory file (including password-protected files where technically supported), or paste links to product pages.
2. Normalize manufacturer, model, SKU, price, condition, stock, CPU, RAM, storage and other specifications.
3. Apply deterministic eligibility rules: **in stock**, business class, **at least 16 GB installed RAM**, accepted condition, and customer-specific requirements.
4. Flag unusual or unknown specifications without silently inventing product attributes.
5. Compare and rank eligible products with explainable tradeoffs.
6. Start from a saved customer profile, override it temporarily where needed, and compare candidates with the hardware being replaced.
7. Present SKU, **price**, **original description**, and **quantity available** for every recommendation.
8. Optionally export a purchasing shortlist or customer comparison.

## Default procurement position

- Prefer **New** and **Manufacturer Renewed/Refurbished**.
- Also evaluate **Certified Renewed** and **Open Box** when warranty, provenance and price justify consideration.
- **Exclude MAR Renewed** by default; it is not the same as Manufacturer Renewed.
- Prefer current or recent CPUs; older (~3 generations behind) only via explicit, explained exceptional-value review.
- Preserve all vendor-supplied data, including uncertain stock or configuration fields.
- A missing spec is **unknown**, not confirmation of absence or presence.

## Documentation

| Document | Purpose |
| --- | --- |
| [Product requirements](docs/PRODUCT_REQUIREMENTS.md) | Scope, workflows, MVP, acceptance criteria |
| [Procurement rules](docs/PROCUREMENT_RULES.md) | Eligibility, condition classification, processor policy, anomaly flags |
| [Data model](docs/DATA_MODEL.md) | What is temporary, what is saved, and proposed fields |
| [Architecture and MVP proposal](docs/MVP_PROPOSAL.md) | Recommended stack, MVP, conflicts, first milestone, open questions |
| [Architecture](docs/ARCHITECTURE.md) | Stack, inventory sessions, modules, security and AI boundaries |
| [Decisions](docs/DECISIONS.md) | Confirmed rules and unresolved architectural decisions |
| [Roadmap](docs/ROADMAP.md) | Phased implementation and verification gates |
| [TODO](TODO.md) | Actionable open tasks and technical verification |
| [Changelog](CHANGELOG.md) | Documentation and implementation changes |
| [Working instructions](AGENTS.md) | Rules for AI assistants and developers |

## Claude development kickoff

Read **all** repository Markdown documentation before recommending architecture or editing code. Summarize the intended MVP and propose stack options. The repository is the requirements source of truth, but distinguish **confirmed procurement rules** from **proposals** and **open decisions**. Build the MVP one milestone at a time, in the order in [ROADMAP.md](docs/ROADMAP.md). Do not implement a large multi-vendor product or require an LLM for deterministic filtering.

When discussing implementation changes: update documentation and tests, note unresolved items in TODO.md, and never claim code is implemented until present and tested.

## Privacy and credential handling

The repo is **public**. Never commit proprietary inventory, customer identifiers, vendor credentials, passwords, API keys, purchase terms, or production data. Use synthetic fixtures and environment-based secrets. Inventory decryption must happen only when a valid user-supplied credential is available and must not expose it in logs or exports.

## Current state

No code, CI, deployments, sample datasets or working prototype have been committed. Product and architectural decisions must be reviewed before development.
