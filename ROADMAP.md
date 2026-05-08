# Roadmap

Bedrock is built in eight milestones, each representing a distinct capability layer.

## M0 — Product Foundation

Define Bedrock's philosophy, product language, workflows, safety boundaries, and project structure.

**Key deliverables:**
- Product manifesto and anti-goals
- Core object model and vocabulary
- Verification status taxonomy
- Source-quality ladder
- Safety and integrity doctrine
- Golden reference examples for market dossier, resolution audit, and postmortem

## M1 — Market Dossier MVP

A user can paste a Polymarket or Kalshi market URL and receive a structured market dossier.

**Key deliverables:**
- Canonical Market Dossier format with all sections
- URL parsing and market identification
- Contract-first analysis, evidence, catalysts, liquidity, ambiguity, and verdict
- Quick snapshot and deep research modes
- Golden tests

## M2 — Platform Data Integrations

Ingest market metadata, prices, order books, liquidity, volume, open interest, and historical data from supported platforms.

**Key deliverables:**
- Polymarket API integration (metadata, prices, order book, history)
- Kalshi API integration (metadata, order book, history)
- Common market schema normalization
- Freshness checks, rate limits, retry policies
- Integration test fixtures

## M3 — Research and Evidence Engine

Gather, score, timestamp, and cite evidence relevant to market outcomes.

**Key deliverables:**
- Evidence Dossier workflow
- Source collection strategy by market type
- Evidence scoring (relevance, recency, authority, directness)
- Stale and conflicting evidence detection
- Domain playbooks (politics, macro, crypto, weather, sports, legal, tech)
- Citation and source ledger format

## M4 — Probability and Edge Engine

Convert evidence, base rates, and assumptions into probability ranges and compare them to market prices after costs.

**Key deliverables:**
- Forecast Range workflow
- Base-rate research workflow
- Comparable-case methodology
- Breakeven probability after spread and fees
- Slippage and liquidity-adjusted entry modeling
- Edge verdict taxonomy
- Confidence and uncertainty language

## M5 — Monitoring, Alerts, and Watchlists

Track markets over time, detect changes, and alert on catalysts, evidence, price moves, and resolution changes.

**Key deliverables:**
- Watchlist object and lifecycle
- Price move, volume spike, evidence, and catalyst detection
- Thesis/falsifier watch workflow
- Daily brief and weekly review generation
- Alert severity levels

## M6 — Portfolio, Position Review, and Calibration

Support user positions, exposure analysis, postmortems, calibration, and process improvement.

**Key deliverables:**
- Position object and thesis format
- Position review workflow
- Portfolio exposure clustering and correlation detection
- Postmortem workflow for resolved markets
- Calibration tracking and process-review reports

## M7 — UX, Packaging, and Launch

Create the CLI/REPL experience, output format, documentation, and launch-ready packaging.

**Key deliverables:**
- CLI command set and REPL model
- Market URL paste experience
- Artifact browser
- Onboarding flow
- Sample demos, user docs, contributor guide
- Public example gallery

## M8 — Safety, Integrity, and Compliance

Add guardrails for public-information use, manipulation avoidance, sensitive categories, jurisdiction warnings, and market-integrity language.

**Key deliverables:**
- Public-information-only policy
- Manipulation and market-integrity policy
- Restricted-jurisdiction warnings
- Responsible-use language
- Sensitive event category review
- Safety review checklist for every workflow
