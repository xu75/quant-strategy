---
feature_ids: []
topics:
  - github-actions
  - dualmom
  - notifications
doc_kind: bug-report
created: 2026-12-22
---

# DualMom live-data test blocks the strategy pipeline

## Report

- **Reporter:** co-creator, after checking the latest GitHub Actions execution on 2026-12-22.
- **Expected:** Daily market-data refresh is followed by strategy generation, result publication, and Telegram/Webhook notification detection.
- **Actual:** `update-data` succeeds, but `run-strategy` stops in `Run tests`; strategy generation and both notification channels are skipped.

## Diagnosis capsule

| Field | Finding |
| --- | --- |
| **1. Symptom** | Twenty consecutive scheduled runs failed from 2026-12-02 through 2026-12-21. Strategy `latest.json` files remain dated 2026-11-30 although raw market data continues to update. |
| **2. Evidence** | Run `50862190263` reports `2 failed, 264 passed`. Both failures are in `tests/test_dualmom_b_fastre.py`; the pipeline and notification steps are then skipped. The same failures reproduce locally against current canonical data. |
| **3. Root cause** | The integration tests assume the final DualMom trade is always `open`. That is market-state dependent: after the strategy moved to cash, the final trade is legitimately `closed`. Closed trades intentionally omit the optional JSON `status` field, so the second assertion also raises `KeyError`. |
| **4. Diagnostic strategy** | Compare the failing assertions with `Trade.status`, `BacktestResult.has_open_position`, `result_to_dict`, and controlled open-position tests elsewhere in the suite. Preserve the production contracts and remove only the live-market-state assumption. |
| **5. Timeout strategy** | If corrected invariants do not make the targeted tests green, stop after one attempt and trace the generated DualMom position sequence rather than changing production strategy behavior. |
| **6. Warning strategy** | Any change to strategy signals, trade construction, or serializer defaults indicates the fix has escaped scope. This outage is caused by a brittle integration assertion, not by invalid strategy output. |
| **7. User-visible correction** | GitHub Actions can proceed past tests, regenerate every strategy, publish fresh site data, and execute Telegram/Webhook notification detection again. |
| **8. Acceptance** | Targeted DualMom tests pass with the current cash-ending dataset; the full test suite passes; a manual GitHub Actions run reaches strategy generation and notification steps. |

## Root cause analysis

`tests/test_dualmom_b_fastre.py` correctly checks that trade statuses are drawn from `closed` and `open`, but then additionally requires the last trade to be `open`. This is not a stable contract for an integration test backed by continuously refreshed market data. The serializer's contract is also explicit: `status` is emitted only for non-default (`open`) trades, while omission means `closed`.

The market transition to cash exposed the brittle assertions on 2026-12-02. Because the workflow runs all tests before strategy generation, one unrelated market-dependent assertion prevented every strategy and every notification channel from running.

## Fix

- Assert the durable relationship between `has_open_position` and the presence of an open trade.
- Compare serialized statuses using the documented default: missing `status` means `closed`.
- Keep asset and trade-history coverage without requiring a particular current market regime.

## Verification

- Reproduce before fix: `python -m pytest tests/test_dualmom_b_fastre.py -q` → 2 failures.
- Targeted tests after fix: 2 passed.
- Full `tests/` suite after fix: 266 passed, 4 existing resample warnings.
- Local full-backtest dogfood regenerated all five enabled strategies successfully from current market data.
- Notification entrypoint completed safely with delivery secrets removed (`No channels configured, skipping`).
- Manual `Run Strategy` workflow after merge remains the production acceptance check.
