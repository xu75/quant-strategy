---
feature_ids: []
topics:
  - github-actions
  - dualmom
  - notifications
doc_kind: review-request
created: 2026-12-22
---

# Review Request: Restore the strategy pipeline after live-data test failures

Review-Target-ID: `fix-dualmom-live-data-test`
Branch: `fix/dualmom-live-data-test`

## What

- Replace two market-state-dependent DualMom assertions with stable trade-history invariants.
- Treat an omitted serialized `status` as the documented default, `closed`.
- Add the production-outage diagnosis and verification record.

## Why

Twenty scheduled GitHub Actions runs failed before strategy generation. Raw market data continued to update, but all five enabled strategies, website outputs, Telegram detection, and webhook detection remained stale because the current data legitimately ended DualMom in cash while the test required an open final trade.

## Original Requirements

> “现在是所有策略都不更新了吗？你赶紧改一下。”

- Source: thread `thread_mrfq8n304polwg7x`, message `0001797950340249-000565-9d911747`
- **Please judge whether this restores the complete scheduled pipeline rather than merely hiding the failing assertions.**

## Architecture Ownership

- **Architecture cell:** strategy pipeline / CI verification boundary
- **Map delta:** none
- **Why:** Only the test contract and incident documentation change. No strategy, serializer, workflow, notification, store, queue, router, adapter, dispatcher, or binding changes.

## Tradeoff

- Did not bypass tests or mark the workflow step `continue-on-error`; either would allow real regressions into published strategy data.
- Did not force DualMom to fabricate an open position; current cash is valid strategy output.
- Kept the live-data integration test, but assert durable relationships between `has_open_position`, trade statuses, and JSON defaults instead of a specific current regime.

## Open Questions

### Technical

- Confirm that `serialized.get("status", "closed")` matches `result_to_dict`'s intentional omission of the default closed status.
- Confirm that exactly one open trade when `has_open_position` is true is the right DualMom invariant.

### Value

- None.

## Next Action

Review the test-contract correction and the incident record. Return APPROVE or REQUEST-CHANGES with the reviewed HEAD SHA and independent verification evidence.

## Quality Gate Report

### Vision coverage

| Requirement | Result |
| --- | --- |
| Resume all strategy outputs | Local full-backtest regenerated all five enabled strategies from current data. |
| Resume TG/Webhook stage | Tests no longer block the workflow; notification entrypoint reaches channel discovery. |
| Preserve strategy semantics | No production strategy or serialization code changed. |

### Verification

- Red reproduction: `tests/test_dualmom_b_fastre.py` → 2 failed for `closed != open` and missing optional JSON `status`.
- Targeted after fix: 2 passed.
- Full suite: 266 passed, 4 existing resample warnings.
- Compile: passed.
- `git diff --check`: passed.
- Full-backtest dogfood: all five enabled strategies completed and wrote fresh `updated_at` values.
- Notification entrypoint with secrets explicitly removed: exited 0 with `No channels configured, skipping`.

### Design and artifact hygiene

- No UI change and no matching `.pen` design.
- No root-level media/design artifact in the worktree or PR diff.

### Fresh-context decision

Skipped: the behavioral diff is confined to two assertions in one test file; the second file is the required incident record. Formal independent review remains required.

[砚砚/gpt-5.6-sol🐾]
