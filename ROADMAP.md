# Research roadmap — Edge First 1.2

Last updated: 8 December 2026.

The new priority is to establish measurable financial value before implementing a new decision engine. The existing paper-trading product is preserved; functional development is frozen while research proceeds one phase at a time. Maintenance and security are not new research phases.

| Phase | Objective | Status / gate |
| --- | --- | --- |
| E0 | Consolidate the existing PAPER pilot and identify the code versions and evidence | Active; planned review on 1 January 2027 |
| E1 | Attribute observed losses and distinguish accounting facts from causal uncertainty | Pending; bounded effort; unknown is an acceptable finding |
| E2 | Establish data suitability, simple benchmarks, economic thresholds and statistical power | Pending; no testing without an adequate protocol |
| E3 | Explore simple daily BTC/EUR spot exposure timing | Pending; one hypothesis at a time |
| E4 | Confirm risk reduction and net-return non-inferiority out of sample | Pending; duration determined by power, not a calendar deadline |
| E5 | Implement a potential replacement decision engine | Pending; E4 approval and resolution of the canonical source-code baseline required |
| E6 | Test implementation fidelity and operational robustness in PAPER | Pending; prospective financial observations are supplementary unless adequately powered |
| E7 | Decide whether to retain, simplify, replace or abandon the candidate | Pending |

## Evaluation principles

- Use an ex-ante fixed-exposure benchmark and a diagnostic constant-exposure benchmark matched to the candidate's realized average exposure in the test window; specify the calculation and costs before testing.
- Require risk superiority and net-return non-inferiority jointly. Sharpe and maximum drawdown are complementary metrics.
- Assess power for both criteria, protect reserved data, and require separate authorization before any holdout use.
- Treat previously explored historical periods as development, not as independent confirmation.
- Publish negative and inconclusive results. Stop or suspend a hypothesis if evidence or feasibility is insufficient.
- PAPER only; no live deployment, leverage or new strategy implementation authorized by this roadmap.

Only E0 is active. All later phases require individual approval. No fixed completion dates or financial performance promises are made.

## Previous roadmap — historical baseline

Recorded on 7 December 2026; superseded as the active roadmap, retained for historical context.

| Milestone | Status |
| --- | --- |
| Quantitative paper-trading prototype | Operational on Android |
| Existing AI adviser | Retained; separate simulated portfolio |
| PAPER 1.2.0 risk-recovery update | Installed; manual recovery activation observed |
| Post-activation risk enforcement and financial observation | Ongoing; not yet demonstrated |
| Experimental AI Analyst 2.3 and 2.4/A1 | Closed; not promoted |
| Comparative A/B/C explanation study | Closed without execution |
| Deterministic explanation layer | Selected direction; implementation not authorized |
| Independent AI shadow evaluation | Suspended; separate authorization required |
| Independent methodological review | Open for collaboration |

The immediate priority is operational observation, not another experimental development cycle. Milestones are research intentions, not release dates or promises. No live execution or public binary release is planned. Historical and recovery-phase results must remain distinguishable.
