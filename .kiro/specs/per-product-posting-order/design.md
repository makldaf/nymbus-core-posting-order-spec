# Design: Per-Product Posting Order for Nymbus Core

## Overview

Assumption: Nymbus Core's EOD batch applies one platform-wide posting sequence (interest accrual -> fees -> reversals) to every product. In cores built that way, a product whose fee logic reads a balance before that period's interest has accrued posts a fee a few cents off, and the GL drifts by that amount each night. This design guards against that failure mode.

It adds a `ProductPostingSequence` store that the EOD orchestrator reads at batch start. Each product can carry its own ordered list of posting steps, effective-dated so changes land cleanly on a batch boundary. After every batch, a reconciliation engine compares posted totals to GL entries and writes exceptions to an operations queue for any product that is out of balance. No existing product is affected until an administrator explicitly configures a sequence for it.

---

## Architecture

```
                 Admin UI
                    |
            SequenceConfig API
                    |
         ProductPostingSequenceStore  <-- audit log on every write
                    |
            EOD Batch Orchestrator
           /                    \
   SequenceResolver          Account Posting Workers
   (loads active sequences      (run steps in resolved order)
    at batch start)
                    |
            GL Reconciliation Engine  (runs after batch completes)
                    |
          ReconciliationExceptionQueue
                    |
            Operations UI / Alerts
```

The EOD orchestrator already reads per-product configuration at batch start (Assumption: there is a configuration loading phase before account workers are dispatched). This design adds two steps to that phase: resolve the active posting sequence for each product, and after the batch completes, run the GL reconciliation pass.

---

## Components and Interfaces

### SequenceConfig API

REST endpoints consumed by the Admin UI and by automated tooling (including any AI agent tooling that acts on the core).

```
GET  /api/core/products/:productId/posting-sequence
     -> { productId, activeSequence, pendingChanges[], auditLog[] }

POST /api/core/products/:productId/posting-sequence
     body: { steps: string[], effectiveDate: ISO8601 }
     -> { sequenceId, productId, steps, effectiveDate, createdBy, createdAt }
     errors: 400 if effectiveDate < next batch date
             400 if any required step type is absent (AC-12)
             409 if a pending change already exists for the same effectiveDate

POST /api/core/products/:productId/posting-sequence/rollback
     body: { supervisorAuthToken?: string }
     -> { sequenceId, ... }
     errors: 403 if today's batch already ran under this sequence and no supervisorAuthToken
             404 if no prior CONFIRMED sequence exists to roll back to
```

### SequenceResolver

Called by the EOD orchestrator in its configuration loading phase.

> Assumption: illustrative only. Adapt to the platform's language and ORM.

```typescript
// Assumption: EOD orchestrator exposes a hook called loadProductConfig(batchDate: Date)
// that runs before account workers start.

interface PostingStep {
  stepType: 'INTEREST_ACCRUAL' | 'FEE' | 'REVERSAL';
  order: number;
}

function resolveSequence(productId: string, batchDate: Date): PostingStep[] {
  // 1. Query ProductPostingSequence where productId = ? AND effectiveDate <= batchDate
  //    ORDER BY effectiveDate DESC LIMIT 1
  // 2. If none found, return PLATFORM_DEFAULT_SEQUENCE
  // 3. Mark the returned sequence as CONFIRMED in ProductPostingSequence (used by rollback)
}

const PLATFORM_DEFAULT_SEQUENCE: PostingStep[] = [
  { stepType: 'INTEREST_ACCRUAL', order: 1 },
  { stepType: 'FEE',              order: 2 },
  { stepType: 'REVERSAL',         order: 3 },
];
```

### GL Reconciliation Engine

Runs as a separate step after all account workers finish. The orchestrator calls it with the batch date.

> Assumption: illustrative only. Adapt to the platform's language and ORM.

```typescript
// Assumption: a GL service exposes getProductGLBalance(productId, batchDate): Decimal
// Assumption: account posting workers write their totals to a batch summary table

function runReconciliation(batchDate: Date): ReconciliationSummary {
  for each product that had posting activity on batchDate:
    postedTotal   = sum of posted amounts from BatchSummary where batchDate = ?
    glTotal       = GLService.getProductGLBalance(productId, batchDate)
    delta         = abs(postedTotal - glTotal)
    status        = delta > 0.01 ? 'EXCEPTION' : 'OK'
    write EODReconciliationRecord(batchDate, productId, postedTotal, glTotal, delta, status)
    if status == 'EXCEPTION':
      write ReconciliationException(batchDate, productId, delta, status='OPEN')
      notify(operationsQueue, exception)
  return summary
}
```

---

## Data Models

Technology-neutral. Types are logical; map them to the platform's own conventions. Money columns use fixed-point decimal, never floating point.

### product_posting_sequence

One row per configured sequence version for a product.

| Field | Type | Notes |
|---|---|---|
| id | identifier | Primary key |
| product_id | identifier | Not null. References the product |
| steps | ordered list of {step_type, order} | Not null. step_type is one of INTEREST_ACCRUAL, FEE, REVERSAL; all three must be present (AC-12) |
| effective_date | date | Not null. First batch date this sequence applies to |
| status | enum | PENDING, CONFIRMED, SUPERSEDED, ROLLED_BACK. Default PENDING |
| created_by | identifier | Not null. User who saved it |
| created_at | timestamp (UTC) | Not null |

- Primary key: id
- Unique: (product_id, effective_date), which backs the 409 on duplicate dates
- Index: (product_id, effective_date DESC) for the resolver lookup

### product_posting_sequence_audit

Append-only. No updates or deletes (US-4).

| Field | Type | Notes |
|---|---|---|
| id | identifier | Primary key |
| product_id | identifier | Not null |
| previous_steps | ordered list | Null when the product was on the platform default |
| new_steps | ordered list | Not null |
| effective_date | date | Not null |
| change_type | enum | CONFIGURE, ROLLBACK |
| changed_by | identifier | Not null |
| supervisor_id | identifier | Null unless a rollback needed second approval (AC-10) |
| changed_at | timestamp (UTC) | Not null |

- Primary key: id
- Index: (product_id, changed_at DESC) for the audit viewer

### eod_reconciliation_record

One row per product per batch date, including nights with no gap (AC-13).

| Field | Type | Notes |
|---|---|---|
| id | identifier | Primary key |
| batch_date | date | Not null |
| product_id | identifier | Not null |
| posted_total | decimal(18,2) | Not null |
| gl_total | decimal(18,2) | Null when the GL call failed |
| delta | decimal(18,2) | Null when the GL call failed |
| status | enum | OK, EXCEPTION, ERROR |
| exception_id | identifier | Null unless status is EXCEPTION or ERROR. References reconciliation_exception |
| created_at | timestamp (UTC) | Not null |

- Primary key: id
- Unique: (batch_date, product_id), so a rerun of the same night cannot write duplicates
- Index: (status, batch_date) for the nightly report

### reconciliation_exception

| Field | Type | Notes |
|---|---|---|
| id | identifier | Primary key |
| batch_date | date | Not null |
| product_id | identifier | Not null |
| delta | decimal(18,2) | Null when raised by a GL error |
| status | enum | OPEN, ACKNOWLEDGED, RESOLVED. Default OPEN |
| acknowledged_by | identifier | Set on acknowledge (AC-8) |
| acknowledged_at | timestamp (UTC) | Set on acknowledge |
| disposition_note | text | Required on acknowledge |
| created_at | timestamp (UTC) | Not null |

- Primary key: id
- Index: (product_id, status), checked at batch start to hold products with OPEN exceptions (AC-7)

---

## Error Handling

| Scenario | Behavior |
|---|---|
| SequenceResolver finds no sequence for a product | Returns PLATFORM_DEFAULT_SEQUENCE; no error; no exception |
| GLService.getProductGLBalance times out or errors | Reconciliation for that product records status ERROR; generates an exception with delta=null; does NOT block other products |
| Account worker crashes mid-batch for a product | Existing behavior governs the worker; reconciliation for that product runs on whatever partial totals exist and will almost certainly generate an exception |
| Admin submits a sequence with a missing step type | 400 response with field-level error naming the missing step types (AC-12) |
| Rollback with no prior CONFIRMED sequence | 404 response; no rollback entry written |
| Two admins save sequences for the same product and effectiveDate simultaneously | First write wins; second receives 409; both attempts are audited |

---

## Testing Strategy

**Unit tests (Builder, runs in CI)**
- SequenceResolver: product with no sequence returns default; product with two sequences returns the one with the most recent effectiveDate <= batchDate; product with a future-dated pending change returns the previous confirmed sequence.
- GL Reconciliation Engine: delta <= 0.01 produces OK; delta > 0.01 produces EXCEPTION; GLService timeout produces ERROR without blocking other products.
- API validation: missing step type returns 400; effectiveDate in the past returns 400; duplicate effectiveDate returns 409.

**Integration tests (Builder, runs against a test database)**
- Full EOD sequence: configure a sequence, run a mock batch, confirm sequence is marked CONFIRMED and batch summary reflects the custom order.
- Reconciliation exception blocks next batch: insert an OPEN exception, attempt to run EOD for that product, confirm it is held.
- Rollback flow: configure sequence A, confirm it, configure sequence B, roll back to A, confirm A is active on the next batch date.

**Pilot gate (Shipper)**
- Run against one product at one client for two consecutive nightly batches.
- Confirm zero unexpected reconciliation exceptions.
- Confirm the pilot product's GL variance stays at zero.
- Confirm all other products show no change in reconciliation status.
