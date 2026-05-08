# Workflows

Workflows are the primary unit of interaction in Bedrock. Each workflow produces a structured artifact.

## Market Dossier

**Trigger:** User pastes a prediction market URL or provides a market identifier.

**Output:** A structured research report covering contract analysis, market data, evidence, forecast range, edge analysis, and verdict.

**Sections:**
1. Market identity — title, platform, URL, deadline
2. Contract analysis — exact wording, outcomes, resolution source, resolution criteria
3. Market data — implied probability, spread, volume, liquidity, open interest
4. Evidence for Yes — scored, cited, timestamped
5. Evidence for No — scored, cited, timestamped
6. Base rates — comparable historical cases
7. Catalyst calendar — upcoming events that could move the market
8. Forecast range — probability estimate with assumptions
9. Edge analysis — forecast vs. market price after costs
10. Ambiguity and resolution risk — contract ambiguities, resolution disputes
11. Monitoring plan — what to watch and when
12. Research verdict — summary assessment with confidence level

**Modes:**
- **Snapshot** — Quick triage with market data, contract summary, and top-level assessment
- **Deep** — Full dossier with all sections populated

## Resolution Audit

**Trigger:** User requests resolution analysis for a market.

**Output:** Detailed inspection of contract wording, resolution criteria, ambiguity, precedent, and risk.

**Sections:**
1. Exact contract wording (verbatim)
2. Resolution source and oracle
3. Resolution criteria interpretation
4. Ambiguity inventory — unclear terms, edge cases, subjective language
5. Precedent — how similar contracts resolved historically
6. Resolution risk rating — low / medium / high / critical
7. Disputes and appeals process

## Evidence Dossier

**Trigger:** User requests evidence gathering for a market.

**Output:** Structured evidence collection with scoring and citation.

**Sections:**
1. Evidence for Yes — each item scored by relevance, recency, authority, directness
2. Evidence for No — same scoring
3. Evidence gaps — what information is missing
4. Conflicting evidence — contradictions between sources
5. Stale evidence — items that may no longer be current
6. Source ledger — full citation with timestamps

## Base Rate Research

**Trigger:** User requests historical comparison for a market.

**Output:** Reference class analysis with comparable cases.

**Sections:**
1. Reference class definition
2. Comparable cases — historical outcomes for similar events
3. Base rate calculation
4. Adjustment factors — how this case differs from the reference class
5. Adjusted base rate range

## Forecast Range

**Trigger:** User requests a probability estimate for a market.

**Output:** Probability range with explicit assumptions.

**Sections:**
1. Central estimate range (e.g., 60–70%)
2. Assumption table — each assumption with impact direction
3. Upside scenario — conditions that push probability higher
4. Downside scenario — conditions that push probability lower
5. Confidence level — high / medium / low
6. Key uncertainties

## Edge Analysis

**Trigger:** User requests edge computation for a market.

**Output:** Comparison of forecast to market price after all costs.

**Sections:**
1. Market price (mid, bid, ask)
2. Forecast range
3. Spread cost
4. Platform fees
5. Slippage estimate at target size
6. Breakeven probability
7. Edge estimate (if any)
8. Edge verdict — clear edge / marginal / no edge / avoid

## Cross-Market Comparison

**Trigger:** User provides multiple related markets.

**Output:** Dislocation analysis across related markets.

**Sections:**
1. Market list with implied probabilities
2. Logical constraints between markets
3. Arbitrage or dislocation detection
4. Possible explanations for dislocations
5. Risk of persistence

## Watch

**Trigger:** User adds a market to their watchlist.

**Output:** Watch configuration with thesis and alert conditions.

**Sections:**
1. Market identifier and current state
2. User thesis and key assumptions
3. Falsifiers — what would invalidate the thesis
4. Alert conditions — price, volume, evidence, catalyst, resolution
5. Review schedule

## Postmortem

**Trigger:** User requests analysis of a resolved market.

**Output:** Process review of the research and any positions taken.

**Sections:**
1. Market outcome and resolution details
2. User forecast vs. closing price vs. outcome
3. What the evidence said at decision time
4. What was missed or underweighted
5. Process assessment — what to repeat, what to change
6. Calibration update

## Portfolio Risk

**Trigger:** User requests exposure analysis.

**Output:** Portfolio concentration and correlation assessment.

**Sections:**
1. Position summary — markets, sizes, entry prices
2. Exposure clustering — correlated events
3. Platform concentration
4. Liquidity concentration
5. Maximum loss scenarios
6. Recommendations (research-oriented, not trading commands)
