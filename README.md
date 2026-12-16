# Per-product posting order for Nymbus Core

Fee-before-accrual ordering is a common end-of-day failure in core banking platforms. Here's how I'd spec protection against it for Nymbus Core, run by a Forge squad.

## The problem

In many cores, the nightly end-of-day batch can post a fee before the interest accrual it depends on. The fee reads the wrong balance, the account lands a few cents off, and the general ledger drifts a little more each night. The usual fix, changing the global posting order, moves balances on products that never had the problem.

## The fix

1. **A posting sequence per product.** Change the order only where a product needs it. Every other product keeps the platform default.
2. **Effective-dated changes.** A new sequence starts on a batch boundary, never mid-run.
3. **A nightly GL check.** After each batch, posted totals are compared to the GL per product. Any gap over $0.01 opens an exception and holds that product from the next batch until someone signs off.
4. **Audit and rollback.** Every change is logged. Rollback restores the last confirmed sequence for the next batch, with a second approver if today's batch already ran.

## How a Forge squad ships it

- **Builder** builds tasks 1 to 15, one at a time in Kiro.
- **Architect** signs off on the data model and the batch hook before the reconciliation work starts.
- **Shipper** sends client notice, pilots one product at one client for two nights, then rolls out in cohorts.

## Metrics

- Products with a GL gap over $0.01 after each nightly batch (target: zero)
- Hours from an exception opening to an operator signing off
- Products held from a batch by an open exception
- Rollbacks per quarter, and how many needed a second approver

## How to use this spec

| File | Contents |
|---|---|
| [requirements.md](.kiro/specs/per-product-posting-order/requirements.md) | 6 user stories, 13 EARS acceptance criteria |
| [design.md](.kiro/specs/per-product-posting-order/design.md) | Architecture, interfaces, neutral data models, error handling, tests |
| [tasks.md](.kiro/specs/per-product-posting-order/tasks.md) | 18 tasks tagged Builder, Architect or Shipper |

Open the repo in Kiro and run the tasks in order. Anything that depends on Nymbus Core internals is marked "Assumption:" in design.md for the squad to confirm.

---

Markos Daget · linkedin.com/in/markosdaget
