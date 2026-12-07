# Operational release notes

## PAPER 1.2.0 (11100) — 7 December 2026

- Added explicitly authorized manual recovery following the historical drawdown lockout, with a separate phase risk reference and no historical equity or loss reset.
- Introduced a reduced purchase-time exposure ceiling and disabled position reinforcement in the recovery phase.
- Retained protective exits, historical drawdown accounting and existing entry signals.
- Added dashboard reporting of recovery status, authorization, remaining risk budget and phase result.
- Added reporting of AI adviser unavailability even when the quantitative engine does not propose a trade; model, prompt and daily limit were unchanged.

Validation: the implementer reported passing 45 Python tests, five Telegram tests, five interface checks and an isolation test. The signed update was installed over the existing application; historical equity values and manual activation were observed on the Android dashboard. The report has not been independently reproduced in full. Subsequent trade-level enforcement, full on-device regression and profitability remain unverified.

Paper trading only. No public binary release. See [risk management](RISK_MANAGEMENT.md) and [results](RESULTS.md).
