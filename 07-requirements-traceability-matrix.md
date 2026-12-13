
# 🗒️Requirements Traceability Matrix

The RTM links AgriTrack's functional requirements to user stories, business rules, and UAT scenarios to ensure that key requirements are covered by testing.

| Requirement | Related Story | Acceptance / Rule | UAT Scenario | Status |
|---|---|---|---|---|
| FR-01 Create delivery orders | US-01 | BRL-01, required shipment details | TS-01 to TS-03 | Not Run |
| FR-02 Assign driver and vehicle | US-02 | Valid driver and vehicle assignment | TS-04, TS-05 | Not Run |
| FR-03 Update shipment status | US-03 | BRL-02, BRL-05 | TS-06 to TS-08 | Not Run |
| FR-04 Record status history | US-03 | User, date, and time retained | TS-09, TS-10 | Not Run |
| FR-05 Record received quantity | US-04 | Valid received quantity | TS-11, TS-12 | Not Run |
| FR-06 Calculate quantity discrepancy | US-04 | BRL-03, BRL-04, BRL-09 | TS-13 to TS-16, TS-40 | Not Run |
| FR-07 Record delivery incidents | US-05 | BRL-06, BRL-10 | TS-17 to TS-19 | Not Run |
| FR-08 Record Proof of Delivery | — | Recipient confirmation and supporting evidence | TS-20, TS-21 | Not Run |
| FR-09 Identify delayed shipments | US-06 | BRL-07 | TS-29, TS-30 | Not Run |
| FR-10 Search and filter shipments | — | Filter by date, status, destination, and driver | TS-22, TS-23 | Not Run |
| FR-11 KPI dashboard | US-06 | Approved KPI definitions | TS-24 to TS-26, TS-41 | Not Run |
| FR-12 Track buyer claims | US-05 | BRL-08, BRL-11 | TS-31 to TS-34, TS-42 | Not Run |
| FR-13 Buyer shipment tracking | — | Buyer can view their own shipment status | TS-35 | Not Run |

## Traceability Review

- Every Must-priority requirement must have at least one UAT scenario.
- Failed or deferred scenarios must remain linked to their requirements.
- Requirement changes must be reflected in the RTM and UAT scenarios.
