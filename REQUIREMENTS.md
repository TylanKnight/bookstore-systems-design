# Requirements-to-verification sample

These IDs, explicit scenarios, and acceptance examples are new AI-assisted portfolio elaborations. They are derived from the named source sections, not recovered approved requirement IDs. All rows are **proposed / not executed**. Expected outcomes are not actual results.

| ID | Source section | Proposed requirement / scenario | Expected outcome | Evidence needed |
|---|---|---|---|---|
| B-01 | Reliability Engineering; Software | A repeated sale submission with the same transaction identifier must not duplicate the accepted sale. | One committed sale and one corresponding inventory change; retry returns the original result. | Transaction records, inventory before/after, retry trace, defined identifier policy. |
| B-02 | Reliability Engineering | A declined payment must not produce a completed sale. | Decline is visible; no completed sale is recorded. | Provider simulator response and persisted sale status. |
| B-03 | Functional Analysis; Reliability Engineering | A supplier outage must preserve an order for reconciliation. | Order remains identifiable and pending; no silent loss. | Stored order, outage/recovery trace, approved retry policy. |
| B-04 | Security Engineering | A cashier must not perform administrator-only account changes. | Request denied and recorded without sensitive values. | Role matrix, authorization test, audit entry. |
| B-05 | Reliability Engineering; System Installation | Recovery must preserve committed sale and time-entry records. | Recovered records reconcile to the controlled pre-failure fixture. | Backup/restore logs, fixture totals and record comparison; recovery-point design still needed. |
| B-06 | System Installation; System Checkout | Migration discrepancies must prevent acceptance until resolved. | A deliberately mismatched record is reported and blocks acceptance. | Source/target counts, exception report, approval decision. |
| B-07 | User Training; Validation | Representative staff must demonstrate a sale and reversal in a test environment. | Authorized workflow completes and the staff member can explain exception handling. | Agreed script, observed results and stakeholder signoff. |

## Open definitions before implementation

Specify sale states, inventory reservation/reversal rules, idempotency-key lifetime, supplier retry limits, user-role permissions, audit retention, recovery point, and acceptance authority. The examples above do not establish that these details existed in the academic draft.

Availability and transaction-success targets need agreed denominators, observation windows, exclusions, and measurement sources. A four-hour recovery target requires an explicit incident start and service-restoration definition. No numerical target is verified by this document review.
