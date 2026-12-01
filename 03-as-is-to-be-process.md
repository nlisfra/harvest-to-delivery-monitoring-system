
# 🔄 As-Is and To-Be Process

## 1. Purpose
This document describes the current delivery process (As-Is), its main problems, and the proposed process (To-Be) using AgriTrack.

## 2. Key Roles
| Role | Responsibility |
|---|---|
| Collector | Prepares and hands over harvested chili for pickup. |
| Dispatcher | Manages orders, assigns drivers and vehicles, and monitors deliveries. |
| Driver | Picks up and delivers goods and updates shipment status. |
| Warehouse Admin | Records incoming and outgoing quantities. |
| Buyer | Receives goods, checks quantity and quality, and reports issues. |
| Finance | Reviews delivery claims and records decisions. |

## 3. As-Is Process
The current process relies on WhatsApp, phone calls, Excel spreadsheets, and paper documents.

| Step | Activity | Main Problem |
|---|---|---|
| 1 | Collector informs the dispatcher when chili is ready. | Information is scattered across chats. |
| 2 | Dispatcher records orders and assigns drivers and vehicles. | No centralized order tracking. |
| 3 | Driver picks up the goods and reports shipment updates. | Status updates are often missing. |
| 4 | Warehouse staff weigh and record incoming goods. | Quantity differences are not consistently tracked. |
| 5 | Driver delivers goods to the buyer. | Delivery progress is difficult to monitor. |
| 6 | Buyer checks the goods and confirms receipt. | Delivery proof is inconsistent or missing. |
| 7 | Dispatcher and Finance handle complaints and claims manually. | Incident and claim handling takes time. |

## 4. Main Pain Points
The following issues are identified from the project scenario and simulated dataset.

| ID | Pain Point | Simulated Evidence |
|---|---|---|
| P1 | Shipment status is difficult to track. | 14.4% of shipments have no In Transit record. |
| P2 | Delivery delays are not easily identified. | 320 of 1,480 delivered shipments were late (21.6%). |
| P3 | Quantity discrepancies are difficult to investigate. | 59,510 kg discrepancy, approximately 8.0% of shipped quantity. |
| P4 | Delivery proof is inconsistent. | 14.4% of delivered shipments have no proof. |
| P5 | Incident handling is not standardized. | 349 incidents, with 60.7% handled within the target time. |
| P6 | Claim handling relies on manual processes. | Average claim resolution time was 9.2 working days. |

## 5. To-Be Process
AgriTrack introduces centralized shipment records, status updates, delivery proof, incident tracking, and KPI reporting.

| Step | Role | Proposed Activity | Requirement |
|---|---|---|---|
| 1 | Dispatcher | Creates delivery orders and assigns drivers and vehicles. | FR-01, FR-02 |
| 2 | System | Records shipment information and status history. | FR-04, NFR-03 |
| 3 | Driver | Updates shipment status during pickup and delivery. | FR-03 |
| 4 | Warehouse Admin | Records received quantities and product conditions. | FR-05 |
| 5 | System | Calculates quantity differences and identifies delayed shipments. | FR-06, FR-09 |
| 6 | Driver / Dispatcher | Records delivery proof and incidents. | FR-07, FR-08 |
| 7 | Finance | Records and follows up on buyer claims. | FR-12 |
| 8 | Manager | Monitors delivery performance through the KPI dashboard. | FR-11 |

Buyers can also check their shipment status through the tracking page (FR-13).

## 6. As-Is vs To-Be
| Area | As-Is | To-Be |
|---|---|---|
| Shipment tracking | Updates through chats and phone calls. | Centralized shipment status records. |
| Delivery monitoring | Delays are difficult to identify early. | Delayed shipments can be identified using delivery schedules. |
| Quantity control | Weights are recorded separately. | Shipped and received quantities are compared. |
| Delivery proof | Paper documents and chat photos. | Proof is recorded against each shipment. |
| Incident handling | Complaints are handled manually. | Incidents have structured records and follow-up status. |
| Reporting | Data is scattered across files. | KPI dashboard provides operational visibility. |

## 7. Process Improvement Summary
AgriTrack aims to improve delivery visibility, quantity control, and incident handling through centralized shipment records. It also provides delivery proof and KPI reporting to support operational decisions.

Real-time GPS tracking and offline synchronization are not included in the current project scope.

---

**Project Note:** This is a self-initiated simulation project for an IT Business Analysis and System Analysis portfolio. All scenarios and operational data are fictional.
