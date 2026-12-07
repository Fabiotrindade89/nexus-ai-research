# Public results register

Last updated: 7 December 2026.

## Evidence available
- Initial valid AI decision observed in the Android prototype.
- Controlled production-configuration tests were reported as 10 consecutive valid model responses. This is an engineering result, not financial evidence or an independently reproduced result.
- The prospective evaluation described below has not established financial superiority.

## Planned reporting
For each evaluation window, publish the dates, starting equity, net performance, maximum drawdown, exposure, trade count, estimated costs, model availability, invalid/late response counts, and limitations.

Commissioning and provider outages will be identified separately. Results will be reported even if negative or inconclusive. Historical internal data and sensitive market-decision logs will not be published.

**No proven financial edge, live returns or investment recommendation is claimed.**

## PAPER incident and recovery — 7 December 2026

A reported audit of the historical simulated portfolio found a net return of **−10.24%**, a drawdown of approximately **13.30%** from its equity peak, and no open positions. The drawdown guard prevented new purchases while the portfolio held only cash. This exposed a missing authorized recovery path rather than evidence that the guard should be removed.

Version 1.2.0 was signed, installed and manually authorized for a separate recovery phase. The Android dashboard showed the original starting equity, historical peak, accumulated loss and the new phase's risk budget. The phase began with a zero phase-specific result; historical losses were not reset.

This is an operational engineering milestone, not evidence of improved returns. Post-activation order-level enforcement and profitability have not yet been established. See [risk management](RISK_MANAGEMENT.md).

## Experimental AI verification

| Experiment | Reported outcome |
| --- | --- |
| 2.3 / G1a | NO-GO; six items with critical undetected defects |
| 2.4 / A1, known regression | Seven of seven known defects detected |
| 2.4 / A1, fresh sealed evaluation | 14/33 critical defects detected; 19 missed; 2/30 clean responses falsely flagged |
| A/B/C comparison | Closed without execution |

The experimental candidates were not deployed. The existing adviser remains a separate simulated component. No independent predictive advantage or explanatory superiority has been established.
