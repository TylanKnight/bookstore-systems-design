# Rare bookstore systems design

CS672 Systems Engineering Methods portfolio case study by Tylan Knight. **Status: academic design, not an implemented bookstore application.** This concise portfolio adaptation and its proposed acceptance examples were prepared with AI assistance from the recovered Unit 4 SEMP draft.

## Problem and scope

The hypothetical bookstore relies on paper and separate records. The proposed system coordinates inventory, sales, customer and supplier orders, external payment authorization, employee timekeeping, and payroll-support information. Buyer privacy, transaction integrity, maintainability, and recovery are central design concerns.

Payment processors and suppliers remain external systems. Advertising and predictive buying algorithms are outside the source scope. No live bookstore, payment integration, application code, deployment, or operational measurements are demonstrated here.

## Proposed architecture

```mermaid
flowchart LR
    Staff[Authorized bookstore staff] --> UI[Presentation layer]
    UI --> Business[Business services]
    Business --> Data[Protected business data]
    Business --> Integration[Integration services]
    Integration --> Payment[External payment provider]
    Integration --> Supplier[External suppliers]
```

This new simplified diagram summarizes the source's layered architecture; it is not a deployed topology. Business functions cover inventory, sales, ordering, timekeeping, reporting, and administration. Access rules, audit records, backup, and recovery would apply across layers.

## Lifecycle decisions

The source selects an incremental V-model: requirements and design decisions link to corresponding verification and stakeholder validation activities. It proposes three annual builds: inventory/sales/core data; orders/payments; then timekeeping/payroll support/reporting and transition. These are notional plans, not completed releases or current delivery commitments.

Configuration control links proposed changes to affected requirements, interfaces, tests, risks, training, and release records. Release readiness would require evidence of reconciled data, working rollback, appropriate access controls, and resolved blocking defects.

## Review the design

- [Requirements and proposed acceptance examples](REQUIREMENTS.md): new illustrative IDs, source sections, observable outcomes, and evidence still needed.
- [Lifecycle and risk decisions](DECISIONS.md): proposed controls and release gates.
- [Source and verification boundaries](SOURCE.md): recovered source, provenance, and missing material.

**No acceptance tests have been executed.** The source's 99.5% availability, 99.9% valid internal transaction success, and four-hour priority-service restoration figures are initial planning targets requiring agreement and measurement definitions, not achievements.
