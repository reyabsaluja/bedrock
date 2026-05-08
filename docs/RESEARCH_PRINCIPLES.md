# Research Principles

These principles govern how Bedrock produces research. They are non-negotiable.

## 1. No unsupported probability

Every probability claim must trace to at least one of:
- Cited evidence with timestamp and source
- A base rate from comparable historical cases
- An explicit model assumption
- A stated uncertainty acknowledgment

If none of these exist, the claim cannot be made.

## 2. Ranges over points

Probability estimates are ranges, not point values. A range communicates both the estimate and the uncertainty. "65–75%" is more honest than "70%."

## 3. Evidence is timestamped

Evidence decays. Every evidence item carries:
- Collection timestamp
- Source publication timestamp
- Staleness threshold (domain-dependent)

Evidence older than its staleness threshold is flagged, not silently used.

## 4. Sources are scored, not trusted

No source is unconditionally trusted. Every source is scored on:
- **Relevance** — How directly does this bear on the resolution criteria?
- **Recency** — How current is this information?
- **Authority** — How credible is this source for this domain?
- **Directness** — Is this primary evidence or interpretation of evidence?

## 5. Separate evidence from inference

Evidence is what happened. Inference is what it means for the market. These must be clearly separated. A news article is evidence. "This means the market should be at 70%" is inference.

## 6. Both sides get evidence

Every market gets evidence for Yes and evidence for No. One-sided evidence gathering is a research failure. If you cannot find evidence for one side, that itself is a finding worth noting.

## 7. Ambiguity is surfaced, not hidden

Contract ambiguity, resolution-criteria vagueness, and interpretation disputes are research findings, not inconveniences. They directly affect the probability of the stated outcome.

## 8. Base rates anchor, evidence updates

Start with the base rate for the reference class. Adjust based on case-specific evidence. This prevents both overreaction to recent news and ignorance of prior probability.

## 9. Costs are real

Edge is measured after:
- Bid-ask spread
- Platform fees
- Slippage at realistic size
- Opportunity cost of capital lockup

A market that looks mispriced before costs may offer no edge after costs.

## 10. Calibration is tracked

Forecasts are only as good as their track record. Bedrock tracks:
- Forecast vs. outcome for resolved markets
- Forecast vs. closing price
- Calibration curves over time
- Systematic biases (overconfidence, domain blind spots)

## 11. Process over outcome

A good process can produce a bad outcome. A bad process can produce a good outcome. Postmortems evaluate the process, not just the result.

## 12. No certainty theater

Language must reflect actual confidence:
- "The evidence strongly suggests..." (high confidence, directional)
- "Base rates imply..." (anchoring, not certainty)
- "This is uncertain because..." (honest about limits)
- Never: "This will happen" / "Guaranteed" / "Certain"

## Source-quality ladder

From highest to lowest reliability for prediction-market research:

1. **Primary official sources** — Government filings, court records, official announcements
2. **Authoritative domain sources** — Domain-specific expert institutions, peer-reviewed research
3. **Quality reporting** — Major wire services, established investigative journalism
4. **Informed commentary** — Domain experts with track records, specialized analysts
5. **Market signals** — Price movements, volume, order flow (circular for probability, useful for sentiment)
6. **General commentary** — Social media, opinion pieces, prediction-market forums
7. **Unverified claims** — Anonymous sources, rumors, leaked documents (flag explicitly)

## Verification statuses

Every evidence item and claim carries a verification status:

- **Verified** — Confirmed from primary source, directly checkable
- **Inferred** — Logically follows from verified facts, but not directly confirmed
- **Unverified** — Claimed but not independently confirmed
- **Blocked** — Cannot verify due to access, timing, or source limitations
- **Stale** — Was verified but may no longer be current
- **Contradicted** — Conflicts with other verified evidence
