# Research methodology

## Primary research question — Edge First 1.2 (8 December 2026)
Can a simple dynamic BTC/EUR spot exposure rule reduce risk without materially sacrificing net returns relative to a transparent fixed-exposure benchmark? This is a proposed new strategy, not a validated improvement or a repair of the current intraday engine.

## Proposed evaluation principles
- Treat previously explored historical data as development; walk-forward analysis within it is exploratory, not independent confirmation.
- Define an executable fixed-exposure benchmark ex ante and a diagnostic constant-exposure benchmark matched to realized average candidate exposure in the test window. Pre-register the exposure calculation and costs; the latter benchmark is an attribution device, not an ex-ante executable strategy.
- Require joint evidence of risk superiority and net-return non-inferiority. Sharpe and maximum drawdown are complementary, not equivalent substitutes.
- Set economically justified thresholds, sample requirements and dependence-aware uncertainty methods before confirmatory testing. Both gates require a power assessment. Do not weaken criteria after seeing results.
- Protect reserved data and require separate authorization before use. If power or independence is inadequate, report inconclusive or stop.
- Validate implementation fidelity and operational robustness separately from financial superiority; PAPER cannot prove real exchange execution quality.

E0 is the only active phase. No new experiments or implementation are authorized by this document. See [roadmap](ROADMAP.md).

## Previous research question — AI contribution (secondary)
Does contextual AI interpretation add net-of-cost value to a deterministic quantitative trading strategy, after accounting for risk, exposure, execution latency and provider failures? This remains an unproven secondary research question.

## Existing evaluation safeguards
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

## Research decision — 7 December 2026

The G1a evaluation of the experimental 2.3 analyst failed its safety gate. The revised 2.4/A1 verifier detected all seven known defects but only 14 of 33 individual critical defects on a fresh sealed adversarial set, with two false-positive critical flags among 30 clean responses. These are reported internal evaluation results, not a population-wide estimate.

The experiment was closed without promoting either candidate. The selected future direction is typed facts, deterministic comparisons, controlled templates and fail-closed behavior. This is an engineering decision, not a demonstration that deterministic explanations outperform raw data or other AI systems. The planned A/B/C comparison was not executed. Future independent AI shadow evaluation remains suspended, not ruled out.

The operational adviser remains unchanged in model and prompt, except for improved availability diagnostics in PAPER 1.2.0. Its incremental value has not been established.
