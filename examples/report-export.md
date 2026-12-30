# Who downloaded the monthly report?

[Source brief](brief.md) · Fictional staging review · [Toolkit](../README.md)

## 1. Scope

Should the product owner expand the CSV pilot while completed exports cannot be attributed to an individual? The review covers the Reports API, invoice store and event sent to the platform team. The audit service's internal operations are outside scope (E1–E3).

**A1** — Does each manager receive only their organization's totals? The walkthrough describes that rule. Test evidence is pending (E2, E4).

| Asset | Business consequence | Criticality | Source |
| --- | --- | --- | --- |
| Invoice totals | Another company could see financial data | Unknown | E1 |
| Export history | Disputes require manual investigation | Unknown | E4 |

Ask Finance for impact thresholds. Managers initiate exports, the API reads invoices and the platform team receives audit events.

## 2. Data flow diagram

```mermaid
flowchart TD
  B["Manager's browser"]
  subgraph Product["Product team"]
    A["Reports API"]
    D[("Invoice store")]
  end
  subgraph Platform["Platform team"]
    L["Audit service"]
  end
  B -->|I1 Request monthly export| A
  A -->|I2 Query by organization| D
  D -->|I3 Return totals| A
  A -->|I4 Deliver CSV| B
  A -->|I5 Record completion| L
```

The arrows show data movement from E2. I3 and I4 are responses. The browser and platform service sit outside the product team's boundary.

## 3. Interface register

| Flow | Data and direction | Boundary | Transport | Identity and permission | Source |
| --- | --- | --- | --- | --- | --- |
| I1 | Browser → API, export request | Customer to product | HTTPS | Session cookie, finance role and membership check | E2 |
| I2 | API → store, organization filter | Within product | Unknown | Service identity, read access, authentication method unknown | E2 |
| I3 | Store → API, totals | Within product | As I2 | Response to I2 | E2 |
| I4 | API → browser, CSV | Product to customer | HTTPS | Response to I1 | E2 |
| I5 | API → audit service, completion | Product to platform | Unknown | Service authentication and write permissions unknown | E2, E3 |

| Flow | Exposure | Encryption | Credential lifecycle | Evidence request |
| --- | --- | --- | --- | --- |
| I1 | Manager browser, network reach unknown | HTTPS (E2) | Session handling unknown | C4 |
| I2 | API, reach unknown | Unknown | Service credentials unknown | C5 |
| I3 | Response to I2 | As I2 | As I2 | C5 |
| I4 | Response to I1 | As I1 | As I1 | C4 |
| I5 | API, reach unknown | Unknown | Unknown | C6 |

All five IDs match the diagram. E2 describes callers without specifying network restrictions.

## 4. Control review

| ID | Question | Status | Evidence and follow-up |
| --- | --- | --- | --- |
| C1 | Did the pilot distinguish managers from ordinary members on I1? | Yes | E3 covers the two reviewed cases |
| C2 | Does I5 capture all four required fields? | Partial | E1 and E3 confirm three fields. User identity is absent |
| C3 | Are totals on I2–I4 limited to the manager's organization? | Unknown | Request staging results using two synthetic organizations with distinct totals (E4) |
| C4 | Which clients can start I1 and how are sessions protected? | Unknown | E2 describes cookies only. Request access and session policies |
| C5 | How does the invoice store restrict and protect I2–I3? | Unknown | E2 describes read access only. Request network, transport and credential lifecycle settings |
| C6 | How does the audit service restrict and protect I5? | Unknown | E2–E3 describe events only. Request caller permissions, network, credential and transport settings |
| C7 | What happens to the export if audit delivery fails? | Unknown | E1 requires traceability. Request a staging failure test |

**Coverage** — Identity and permissions C1, C3–C6. Data handling and A1 C3. Transport and credentials C4–C6. Audit C2. Availability and platform dependency C6–C7.

## 5. Risk register

**T1 · Completed exports lack user attribution** — C2 / I5 / E3

**Description** — The audit record omits the initiating user ID. No linked record supplies it.

**Scenario** — Two managers export reports on the same day. If one export is disputed, support can identify the organization but cannot establish which manager initiated it. Finance must investigate manually (E4).

**Proposed impact** — Medium, given the investigation burden and unmet audit requirement. **Likelihood** — Unknown because dispute frequency is unavailable. **Severity** — Needs Assessment. The owner has supplied no scoring matrix.

C3–C7 remain unresolved. C3 stays open as a question. The available evidence establishes no cross-organization disclosure.

## 6. Countermeasure

**M1 → T1** · Proposed owner — Reports API lead · Due date — TBD · Open

**Proposed priority** — Before expansion because Finance requires attribution (E1). **Complexity** — Medium because the API and platform teams must agree on the event schema.

Record the initiating user's stable internal ID from the authenticated session alongside organization, time and outcome. Agree on the event schema with the platform team.

In staging, have two authorized test managers export the same report. Both should receive the expected CSV. Each event must identify the correct manager and contain all four fields. Attach redacted events and test results to T1. Historical events still lack attribution.

## 7. Decision brief

Disputed exports require manual investigation (E4). Keep the pilot at its current size while reviewing M1 and C3–C7, delaying broader access to preserve traceability for future exports. The product owner's decision is pending.

| Open findings | Needs Assessment | Open actions | Separate evidence requests |
| --- | --- | --- | --- |
| 1 (T1) | 1 (T1) | 1 (M1) | 5 (C3–C7) |

| Action | Proposed owner | Due | Closure evidence |
| --- | --- | --- | --- |
| M1 → T1 | Reports API lead | TBD | Redacted events and successful CSV checks for both managers |

| Open control | Evidence needed | Proposed owner | Due |
| --- | --- | --- | --- |
| C3 | Two-organization isolation results | QA lead | TBD |
| C4 | Access and session policies | API lead | TBD |
| C5 | Store connection and identity policies | Database lead | TBD |
| C6 | Audit connection and write policies | Platform lead | TBD |
| C7 | Audit outage test results | QA lead | TBD |

T1 has no confirmed owner or reviewed rating. No orphan actions. Finance still needs to confirm criticality thresholds and the review period.
