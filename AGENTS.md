# AGENTS.md

This file defines the conventions and context for AI agents working on this repository.

## Project context

Bedrock is a research terminal for prediction markets. It produces structured research artifacts — market dossiers, resolution audits, evidence dossiers, forecasts, edge analyses, and postmortems — for event markets on Polymarket, Kalshi, and other platforms.

## Core principle

**No unsupported probability.** Every claim about likelihood must trace back to evidence, a base rate, a model assumption, or explicit uncertainty. Never present a number without its basis.

## Language standards

- Use research language, not trading language. "The evidence supports..." not "Buy YES."
- Use probability ranges, not point estimates. "65–75%" not "70%."
- Distinguish verified facts from inferred claims from unverified assertions.
- Never hide ambiguity. Surface it explicitly.
- Never produce output that could constitute trading advice or manipulation.

## Object model

Core objects in Bedrock:
- **Market** — A prediction market contract on a platform
- **Contract** — The exact wording, outcomes, and resolution rules
- **Evidence** — A timestamped, scored, cited claim relevant to a market outcome
- **Forecast** — A probability range with assumptions and confidence level
- **Edge** — The difference between forecast and market price, adjusted for costs
- **Watch** — A monitored market with thesis, falsifiers, and alert conditions
- **Position** — A user's exposure to a market with entry price and rationale

## Workflow naming

Workflows are the primary unit of user interaction:
- `market-dossier` — Full structured research report
- `resolution-audit` — Contract and resolution analysis
- `evidence-dossier` — Evidence gathering and scoring
- `base-rate` — Historical comparison research
- `forecast` — Probability range estimation
- `edge-analysis` — Edge computation after costs
- `liquidity` — Spread, depth, and flow analysis
- `cross-market` — Multi-market comparison
- `watch` — Market monitoring setup
- `postmortem` — Resolved market analysis
- `portfolio-risk` — Exposure and concentration analysis
- `market-design` — Market structure and rule analysis

## Safety boundaries

- Never execute or recommend trades
- Never access non-public information
- Never help manipulate markets
- Never suppress ambiguity or risk
- Never present forecasts as certainties
- Always cite sources with timestamps
- Always warn about sensitive categories

## Code conventions

- TypeScript for application code
- Strict types for all domain objects
- All evidence must carry timestamps and source metadata
- All forecasts must carry assumption tables
- All outputs must be reproducible from inputs
- Tests must include golden examples for every workflow
