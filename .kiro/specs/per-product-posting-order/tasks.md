# Tasks: Per-Product Posting Order for Nymbus Core

Written for a Forge squad (Builder, Architect, Shipper). Tasks are ordered so each one is independently buildable in Kiro. Each references the requirement numbers it satisfies.

---

## Phase 1: Data layer

- [ ] **1. Create schema migration for product_posting_sequence and product_posting_sequence_audit** [Builder]
  Satisfies: US-1, US-3, US-4, AC-1, AC-2, AC-11
  Create both tables per design.md Data Models, with the unique key and indexes listed there. Make the audit table append-only. Use the platform's standard migration tooling.

- [ ] **2. Create schema migration for eod_reconciliation_record and reconciliation_exception** [Builder]
  Satisfies: US-2, US-6, AC-5, AC-6, AC-7, AC-8, AC-13
  Create both tables per design.md Data Models, including the (batch_date, product_id) unique key. Use the platform's standard migration tooling.

- [ ] **3. Write SequenceResolver service** [Builder]
  Satisfies: US-1, AC-3, AC-4
  Implement `resolveSequence(productId, batchDate)` from design.md. Returns `PLATFORM_DEFAULT_SEQUENCE` when no configured sequence exists. Marks the returned sequence as `CONFIRMED`. Write unit tests covering: no sequence returns default; two sequences returns the most recent one effective on or before batchDate; future-dated pending change returns prior confirmed.

---

## Phase 2: EOD integration

- [ ] **4. Wire SequenceResolver into the EOD batch orchestrator** [Builder]
  Satisfies: AC-3, AC-4
  In the orchestrator's configuration loading phase, call `resolveSequence` for each product and pass the result to account posting workers. Workers run steps in the resolved order for that product.
  Assumption: the orchestrator has a `loadProductConfig(batchDate)` hook before workers dispatch.

- [ ] **5. Write unit tests for EOD sequence resolution edge cases** [Builder]
  Satisfies: AC-3, AC-4
  Cover: product with pending but not-yet-effective sequence; product whose sequence was just rolled back; product with no sequence (must get default without error).

---

## Architect review gate [Architect]

  Review the following before Phase 3 begins:
  - Data model (task 1 and 2 migrations): confirm column types and index strategy are consistent with the platform's existing schema conventions.
  - SequenceResolver API contract (task 3): confirm the `batchDate` parameter aligns with how the orchestrator stamps its run date.
  - EOD integration point (task 4): confirm the hook location is safe to modify without touching other product configuration loading.
  - Sign off in a comment on this task or in the squad's Kiro review thread before the Builder picks up task 6.

---

## Phase 3: Reconciliation engine

- [ ] **6. Write GL Reconciliation Engine** [Builder]
  Satisfies: US-2, AC-5, AC-6, AC-13
  Implement `runReconciliation(batchDate)` from design.md. Reads per-product posted totals from the batch summary table. Calls `GLService.getProductGLBalance`. Writes `EODReconciliationRecord` for every product, GREEN (OK) or EXCEPTION. Writes `ReconciliationException` for each EXCEPTION and routes to the operations queue.
  Assumption: `GLService.getProductGLBalance(productId, batchDate)` exists and returns a Decimal.

- [ ] **7. Handle GLService timeout and error without blocking other products** [Builder]
  Satisfies: design.md Error Handling table
  If `GLService.getProductGLBalance` throws or times out for one product, write an ERROR record for that product and continue reconciliation for all others. Write unit tests for the timeout path.

- [ ] **8. Add EOD batch block for products with OPEN reconciliation exceptions** [Builder]
  Satisfies: AC-7
  At the start of each EOD batch, query `ReconciliationException` for OPEN records. Any product with an OPEN exception is excluded from the batch. Log the exclusion with the exception ID. Write an integration test: insert an OPEN exception, run mock batch, confirm affected product is held.

- [ ] **9. Write exception acknowledgment API** [Builder]
  Satisfies: AC-8
  `POST /api/core/reconciliation/exceptions/:exceptionId/acknowledge` with body `{ dispositionNote: string }`. Records `acknowledgedBy`, `acknowledgedAt`, and transitions status to `ACKNOWLEDGED`. Returns 400 if already acknowledged or resolved.

---

## Phase 4: Configuration API and rollback

- [ ] **10. Write SequenceConfig GET endpoint** [Builder]
  Satisfies: US-1, US-4
  `GET /api/core/products/:productId/posting-sequence` returns active sequence, any pending changes, and the last 20 audit log entries.

- [ ] **11. Write SequenceConfig POST endpoint** [Builder]
  Satisfies: US-1, US-3, AC-1, AC-2, AC-12
  `POST /api/core/products/:productId/posting-sequence`. Validates effectiveDate >= next batch date. Validates all three step types are present. Writes `ProductPostingSequence` and `ProductPostingSequenceAudit`. Returns 400 on validation failure, 409 on duplicate effectiveDate.

- [ ] **12. Write rollback endpoint** [Builder]
  Satisfies: US-6, AC-9, AC-10, AC-11
  `POST /api/core/products/:productId/posting-sequence/rollback`. Finds the last CONFIRMED sequence. If today's batch already ran under the current sequence, requires a `supervisorAuthToken` in the request body (returns 403 if absent). Writes a new `ProductPostingSequence` entry restoring the prior steps, effective next batch date. Writes audit record with `changeType: ROLLBACK`.

---

## Phase 5: Operations UI

- [ ] **13. Build posting sequence configuration screen** [Builder]
  Satisfies: US-1, US-3, US-5
  Admin screen for a single product: shows the current active sequence, any pending change, and a form to add a new sequence change with an effective date picker. Calls task 10 and task 11 endpoints.

- [ ] **14. Build reconciliation exception queue screen** [Builder]
  Satisfies: US-2, AC-6, AC-7, AC-8
  Operations screen: lists OPEN reconciliation exceptions sorted by delta descending. Each row shows product, batch date, delta, and an Acknowledge button that calls task 9 endpoint.

- [ ] **15. Build audit log viewer** [Builder]
  Satisfies: US-4, AC-2, AC-11
  Read-only table on the product configuration screen showing the last 50 audit records for a product: change type, previous sequence, new sequence, effective date, changed by, timestamp.

---

## Shipper release gate [Shipper]

  Complete each step before general availability:

  - [ ] **16. Client communication** [Shipper]
    Satisfies: US-5
    Send advance notice to all client bank operations contacts explaining: (a) no change to existing products unless an administrator explicitly configures a sequence, (b) the new nightly reconciliation report and what an exception means, (c) how to acknowledge an exception and what the batch block means in practice. Notice must go out at least 5 business days before the pilot.

  - [ ] **17. Pilot: one product at one client, two consecutive nights** [Shipper]
    Satisfies: US-5, AC-5, AC-6
    With the client, choose one deposit product whose fee depends on that period's interest accrual. Configure its posting sequence effective the first pilot batch date. After each night: confirm the product's reconciliation record shows OK; confirm GL variance on that product stays at zero; confirm all other products at that client show no change in reconciliation status. If any other product generates a new exception during the pilot, pause and involve the Architect before continuing.

  - [ ] **18. Staged rollout** [Shipper]
    After both pilot nights pass, enable the feature for all clients. Roll out in cohorts: community banks first, credit unions second, any client with a custom GL integration last. Monitor the exception queue for the first 3 nights of each cohort.
