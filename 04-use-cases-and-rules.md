
# 📋 Use Cases and Business Rules

## 1. Use Case Diagram

The diagram below shows the main interactions between AgriTrack and its six user roles.

![AgriTrack Use Case Diagram](images/ITBA.png)

## 2. Use Case Summary

| ID | Use Case | Actor |
|---|---|---|
| UC-01 | Create Delivery Order | Dispatcher |
| UC-02 | Assign Driver and Vehicle | Dispatcher |
| UC-03 | Monitor Shipments and KPI Dashboard | Dispatcher, Manager |
| UC-04 | Record Received Quantity | Warehouse Admin |
| UC-05 | Record and Follow Up Incident | Dispatcher, Warehouse Admin |
| UC-06 | Update Shipment Status | Driver |
| UC-07 | Record Proof of Delivery | Driver |
| UC-08 | Manage Claims | Finance |
| UC-09 | Track Shipment | Buyer |

## 3. Business Rules

| ID | Rule |
|---|---|
| BRL-01 | Every delivery order must have a unique shipment ID. |
| BRL-02 | Shipment status must use predefined values: Created, Picked Up, In Transit, Delivered, and Failed. |
| BRL-03 | Quantity discrepancy is calculated as quantity sent minus quantity received. |
| BRL-04 | Every quantity discrepancy must be flagged for investigation and not automatically treated as product loss. |
| BRL-05 | A shipment marked as Failed must include a reason. |
| BRL-06 | Every recorded incident must have a follow-up status. |
| BRL-07 | A shipment is considered on time if it arrives no later than 30 minutes after its scheduled arrival time. |
| BRL-08 | Claim handling time is calculated in working days, from the date opened to the date closed. |
| BRL-09 | Every quantity discrepancy must be assigned a category. |
| BRL-10 | Every incident must use a predefined incident type. |
| BRL-11 | A claim remains open until a decision is recorded: approved, partly approved, or rejected. |

---
