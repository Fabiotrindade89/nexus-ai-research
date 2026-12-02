# Research methodology

## Research question
Does contextual AI interpretation add net-of-cost value to a deterministic quantitative trading strategy, after accounting for risk, exposure, execution latency and provider failures?

## Proposed protocol
- Freeze the production model, prompt version, risk rules and strategy during each evaluation cohort.
- Record a common evaluation boundary and starting equity, positions and cash; preserve the commissioning history without attributing provider downtime to decision skill.
- Use only information available at decision time and simulated prices observed after eligible decisions. Reject stale, invalid or unavailable responses.
- Compare net returns, maximum drawdown, exposure, turnover, costs and execution latency. Report failures, abstentions, and coverage separately.
- Include cash and suitable passive benchmarks where feasible; separate exposure effects from timing and asset selection.
- Report both full operational performance and eligible-decision analyses, with selection limitations made explicit.
- Publish negative and inconclusive results. Avoid claiming statistical significance from a short or underpowered sample.

## Boundaries
This is simulated research; market fills and costs are assumptions, not evidence of live execution quality. Model confidence is uncalibrated unless independently validated. A 30-day observation is preliminary, not proof of durable alpha.

Detailed implementations, prompts and strategy parameters are proprietary and not disclosed here.
