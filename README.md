# NEXUS — AI-Augmented Quantitative Trading Research

**Independent research · Paper trading only · Proprietary core**

NEXUS investigates a specific question: can an AI analyst improve the risk-adjusted, net-of-cost performance of a systematic trading strategy through contextual market interpretation?

This is a research initiative, not an investment product or a trading signal service.

## Research approach

A quantitative engine and a separate AI-assisted portfolio operate in simulation. The existing adviser sees systematic signals, so independence of its judgments has not been demonstrated. Deterministic controls govern risk and simulated execution. We aim to measure the contribution of AI rather than assume that language-model reasoning creates a trading edge.

- Matched experimental portfolios and explicit transaction costs.
- Chronological decision and execution records.
- Separate measurement of exposure, drawdown, availability and latency.
- Clear distinction between engineering verification and financial evidence.

## Current status — 7 December 2026

**NEXUS PAPER 1.2.0 (build 11100) — installed on Android; controlled recovery phase active.** The system remains paper-only.

The historical drawdown guard worked as intended, but a fully liquidated portfolio could not recover automatically because new entries were blocked. Version 1.2.0 introduces explicit manual authorization of a separate, bounded recovery phase while retaining the historical equity peak, cumulative losses and transaction history.

The existing AI adviser remains separate from the quantitative portfolio and has no identified execution authority over it. Experimental AI Analyst versions 2.3 and 2.4/A1 were not promoted. Research on free-text verification has been closed; a deterministic explanation layer is the selected future direction, not an implemented feature. A separate AI shadow study remains suspended.

The update and manual recovery activation were observed on the Android dashboard. Enforcement during subsequent trades and financial performance remain to be observed.

See [release notes](CHANGELOG.md), [risk management](RISK_MANAGEMENT.md) and [results](RESULTS.md).

## Collaboration

We welcome researchers and practitioners interested in:

- Statistical validation and experimental design.
- Risk-adjusted performance attribution and benchmark selection.
- AI decision evaluation, robustness and failure analysis.
- Reliability and security of mobile research systems.

Start with [Collaboration](COLLABORATE.md) or [GitHub Discussions](https://github.com/Fabiotrindade89/nexus-ai-research/discussions). Independent critique and negative results are welcome.

## Public documentation

| Document | Purpose |
| --- | --- |
| [Research methodology](RESEARCH.md) | Evaluation framework and safeguards |
| [Roadmap](ROADMAP.md) | Research milestones |
| [Results](RESULTS.md) | Evidence status and reporting plan |
| [Release notes](CHANGELOG.md) | Operational changes and validation status |
| [Risk management](RISK_MANAGEMENT.md) | Drawdown incident and controlled recovery |
| [Collaboration](COLLABORATE.md) | How to contribute |
| [Security](SECURITY.md) | Responsible reporting |
| [Copyright](COPYRIGHT.md) | Rights and access boundaries |

## Related research — Project EVE

Anthropic's Frontier Red Team, [Project EVE: Claude plays MMORPGs](https://www.anthropic.com/research/project-eve-claude-plays-mmorpgs) (6 November 2026), provides a relevant external study of agentic trading in a simulated virtual economy. Agents were more successful at capturing existing spreads than forecasting price direction; even Fable 5 made a profit in only about half of its directional-trading runs. The authors also observed substantial capital deployment and slow adaptation to some changes in market rules.

For NEXUS, these findings motivate independent quantitative controls, explicit exposure limits, net-of-cost comparisons and separate evaluation of AI advice versus execution. They are research considerations, not new experimental results or changes to the current protocol. EVE's order replay cannot model market responses to agent orders, and its virtual goods market is less efficient than real exchanges. The study does not establish a transferable trading edge, validate NEXUS performance, or justify live deployment.

## Scope and limitations

This repository is a public research showcase, not an open-source software distribution. No implementation, executable, proprietary strategy parameters or private data are provided. Simulated results do not establish achievable live returns. NEXUS does not execute real-money trades in its current research configuration.

Nothing here constitutes investment advice or a solicitation to invest.
