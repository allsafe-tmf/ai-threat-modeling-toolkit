# Who downloaded the monthly report?

[Source brief](brief.md) · Fictional staging review · [Toolkit](../README.md)

## 1. Scope

Should the product owner expand the CSV pilot while completed exports cannot be attributed to an individual? The review covers the Reports API, invoice store and event sent to the platform team. The audit service's internal operations are outside scope (E1–E3).

**A1** — Does each manager receive only their organization's totals? The walkthrough describes that rule. Test evidence is pending (E2, E4).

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

## 4. Control review

| ID | Question | Status | Evidence and follow-up |
| --- | --- | --- | --- |
| C1 | Did the pilot distinguish managers from ordinary members on I1? | Yes | E3 covers the two reviewed cases |
| C2 | Does I5 capture all four required fields? | Partial | E1 and E3 confirm three fields. User identity is absent |
| C3 | Are totals on I2–I4 limited to the manager's organization? | Unknown | Request staging results using two synthetic organizations with distinct totals (E4) |

## 5. Risk register

**T1 · Completed exports lack user attribution** — C2 / I5 / E3

**Description** — The audit record omits the initiating user ID. No linked record supplies it.

**Scenario** — Two managers export reports on the same day. If one export is disputed, support can identify the organization but cannot establish which manager initiated it. Finance must investigate manually (E4).

**Proposed impact** — Medium, given the investigation burden and unmet audit requirement. **Likelihood** — Unknown because dispute frequency is unavailable. **Severity** — Needs Assessment. The owner has supplied no scoring matrix.

C3 stays open as a question. The available evidence establishes no cross-organization disclosure.

## 6. Countermeasure

**M1 → T1** · Proposed owner — Reports API lead · Due date — TBD · Open

Record the initiating user's stable internal ID from the authenticated session alongside organization, time and outcome. Agree on the event schema with the platform team.

In staging, have two authorized test managers export the same report. Both should receive the expected CSV. Each event must identify the correct manager and contain all four fields. Attach redacted events and test results to T1. Historical events still lack attribution.

## 7. Decision brief

**Recommendation** — Keep the pilot at its current size while the team verifies M1 and obtains C3 evidence. This delays broader access while preserving the current pilot. The product owner's decision is pending.

| Open findings | Needs Assessment | Open actions | Separate evidence requests |
| --- | --- | --- | --- |
| 1 (T1) | 1 (T1) | 1 (M1) | 1 (C3) |

T1 has no confirmed owner. Ask the API lead to accept M1 and the QA lead to supply C3 results. Both dates remain TBD. Review the evidence with the product owner before expansion.
