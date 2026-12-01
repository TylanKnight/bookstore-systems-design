# Proposed lifecycle and risk decisions

This is a condensed design interpretation, not an operational decision log.

| Decision | Source basis | Tradeoff / evidence required |
|---|---|---|
| Use an incremental V-model | Systems Engineering Model | Traceability and staged feedback add review effort. The source trade-study scores are planning judgments, not measured delivery performance. |
| Separate presentation, business, integration, and data layers | Design Processes | Clear responsibilities support change analysis; concrete interfaces and deployment choices remain unspecified. |
| Control baseline changes | Configuration Management | Analyze cost, schedule, security, interface and verification impacts before approval; retain linked change and test records. |
| Separate provider failures from internal failures | Reliability Engineering | Payment and supplier outages require safe states, bounded retries and reconciliation; no provider integration is demonstrated. |
| Pilot before broader deployment | System Deployment | Requires verified rollback, migration reconciliation, training and support readiness; no pilot has occurred. |

## Risk-to-evidence examples

- **Duplicate or lost transactions:** proposed transaction boundaries, duplicate-request protection, and reconciliation. Evidence would include retry and interruption tests.
- **Excessive buyer-data access:** proposed least privilege and protected audit logging. Evidence would include denied-access cases and review of logged fields.
- **Failed cutover:** proposed recoverable prior environment and acceptance gate. Evidence would include a rehearsed restore, record comparison, and a rollback decision.
- **Support dependency on one person:** proposed role-based training and cross-training. Evidence would include observed recovery and escalation exercises.

These controls and evidence examples are plans. Tools named in the original SEMP describe a possible engineering environment and are not evidence that those tools were operated.
