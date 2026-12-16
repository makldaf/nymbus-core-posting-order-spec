# Requirements: Per-Product Posting Order for Nymbus Core

Fee-before-accrual ordering is a common end-of-day (EOD) failure in core banking platforms. In many cores, when a fee posts before the interest accrual it depends on, the balance it reads is a few cents off, and the gap grows each night until it shows up as a GL variance. Changing the global order to fix one product shifts balances on products that never had the problem. This spec hardens Nymbus Core against that failure: a per-product posting sequence setting, so a product's order can change without touching the rest, and a nightly GL reconciliation check that catches any drift before it carries forward.

---

## User Stories

**US-1 (Product configuration)**
As a core banking product manager, I want to define the order that posting steps run for each deposit product, so that fee calculations always read a balance that already includes any interest accrual that period.

**US-2 (Nightly reconciliation report)**
As a bank operations manager, I want a nightly report that lists every product whose posted totals do not match the GL, so that I can catch discrepancies before they carry into the next business day.

**US-3 (Effective-dated changes)**
As a core banking administrator, I want to schedule a posting sequence change with a future effective date, so that the change takes effect at the start of a batch cycle without touching any in-flight posting.

**US-4 (Audit trail)**
As a bank auditor, I want an immutable record of every posting sequence change (who made it, what it replaced, and when it takes effect), so that I can trace any reconciliation variance back to its configuration source.

**US-5 (Pilot before rollout)**
As a bank operations manager, I want to apply a new posting sequence to one product at one pilot client before rolling it to the full portfolio, so that any unexpected balance impact is contained and reversible.

**US-6 (Rollback)**
As a bank technology officer, I want to revert a product's posting sequence to its previously confirmed state, so that I can recover from a misconfiguration the next business day without a manual data correction.

---

## Acceptance Criteria (EARS format)

### Configuration

**AC-1**
WHEN an administrator saves a posting sequence for a product, THE SYSTEM SHALL require an effective date that falls on or after the next scheduled EOD batch.

**AC-2**
WHEN a posting sequence is saved, THE SYSTEM SHALL write an audit record containing: the product ID, the previous sequence (or "platform default" if none existed), the new sequence, the effective date, the user ID of the submitter, and the UTC timestamp of the save.

**AC-3**
WHEN the EOD batch starts, THE SYSTEM SHALL load the posting sequence that is active as of the batch date for each product before processing any accounts under that product.

**AC-4**
IF a product has no configured posting sequence, THE SYSTEM SHALL apply the platform default sequence (interest accrual, then fees, then reversals) for that product's accounts.

### Reconciliation

**AC-5**
WHEN the EOD batch completes for all products, THE SYSTEM SHALL compare each product's total posted balance to the corresponding GL entry and record the result (product ID, batch date, posted total, GL total, delta).

**AC-6**
IF the absolute delta for any product exceeds $0.01, THE SYSTEM SHALL create a reconciliation exception and route it to the operations exception queue before the next business day's opening.

**AC-7**
WHILE a reconciliation exception is in OPEN status, THE SYSTEM SHALL block accounts under that product from participating in the next EOD batch until an authorized operator acknowledges the exception and records a disposition note.

**AC-8**
WHEN an operator acknowledges a reconciliation exception, THE SYSTEM SHALL record the operator ID, the UTC timestamp, and the disposition note, and transition the exception to ACKNOWLEDGED status.

### Rollback

**AC-9**
WHEN an administrator initiates a rollback, THE SYSTEM SHALL create a new posting sequence entry that restores the product's last CONFIRMED sequence, effective the next scheduled EOD batch.

**AC-10**
IF an administrator initiates a rollback for a product that already posted transactions under the current sequence today, THE SYSTEM SHALL require a second authorization from a user with supervisor-level permissions before writing the rollback entry.

**AC-11**
WHEN a rollback entry is written, THE SYSTEM SHALL generate an audit record identical in structure to AC-2.

### Safe defaults and monitoring

**AC-12**
IF a posting sequence change would leave any step type (interest accrual, fees, reversals) absent from the sequence, THE SYSTEM SHALL reject the save with a validation error naming the missing step types.

**AC-13**
WHEN a reconciliation run finds zero exceptions, THE SYSTEM SHALL write a GREEN status record for that batch date to the reconciliation log so the absence of exceptions is itself auditable.
