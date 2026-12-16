# Per-Product Posting Order and Nightly Reconciliation

A Kiro spec for the Core Banking Settlement and Processing squad.

## The problem

In the nightly end-of-day batch, a fee can post before the interest accrual it depends on. The fee reads the wrong balance, the account ends up a few cents off, and the general ledger drifts every night. Changing the global posting order would move balances on products that never had the problem.

## The fix

1. **A posting sequence per product.** Change the order only on the products that are broken. Every other product keeps the platform default.
2. **Effective-dated changes.** A new sequence starts on a batch boundary, never mid-run.
3. **A nightly GL check.** After each batch, posted totals are compared to the GL per product. Any gap over $0.01 opens an exception and holds that product from the next batch until someone signs off.
4. **Audit and rollback.** Every change is logged. Rollback restores the last confirmed sequence for the next batch, with a second approver if today's batch already ran.

## What's in the spec

| File | Contents |
|---|---|
| [requirements.md](.kiro/specs/per-product-posting-order/requirements.md) | 6 user stories, 13 EARS acceptance criteria |
| [design.md](.kiro/specs/per-product-posting-order/design.md) | Architecture, interfaces, neutral data models, error handling, tests |
| [tasks.md](.kiro/specs/per-product-posting-order/tasks.md) | 18 tasks tagged Builder, Architect or Shipper |

## How it ships

- **Builder** builds tasks 1 to 15, one at a time in Kiro.
- **Architect** signs off on the data model and the batch hook before the reconciliation work starts.
- **Shipper** sends client notice, pilots one product at one client for two nights, then rolls out in cohorts.

Anything that depends on platform internals is marked "Assumption:" in design.md for the squad to confirm.
