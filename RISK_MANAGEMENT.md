# Drawdown incident and controlled recovery

## Problem

The historical risk guard blocked new purchases after its drawdown threshold was reached. Protective sales remained available. Once the simulated portfolio was entirely in cash, equity could not recover through market movements, and the historical peak did not reset. No automatic re-entry path existed.

The safety rule was intentional; the missing controlled recovery procedure was a design gap.

## Resolution in PAPER 1.2.0

- Explicit manual authorization of a new recovery phase, not automatic re-arming.
- Preserve starting equity, the historical peak, realized losses and prior transactions.
- Maintain a separate fixed recovery risk reference and display the additional risk budget and remaining margin.
- Restrict total exposure at purchase time and prohibit adding to existing positions.
- Retain protective exits and existing entry signals. Restoring a backup suspends the recovery phase.

The reported implementation uses an additional loss budget of 2% of recovery starting equity and a 25% purchase-time exposure ceiling. These are conservative experimental controls, not optimized strategy parameters.

## Limitations

The loss budget is a threshold for blocking further purchases, not a guaranteed maximum loss. Gaps, liquidity constraints, connectivity failures and downtime can result in larger losses; the threshold does not automatically liquidate existing positions. Exposure can exceed the purchase-time ceiling through subsequent appreciation. Recovery does not establish a trading edge.

Manual activation and displayed parameters were observed on Android on 7 December 2026. Subsequent order-level enforcement and financial outcomes remain to be observed. All activity remains simulated; live execution is prohibited.
