
# 📊 Data Requirements and Dictionary

## 1. Purpose

This document summarizes the main data entities, key fields, relationships, and KPI definitions used in AgriTrack. All records and figures are simulated for portfolio purposes.

## 2. Data Model

```mermaid
erDiagram
  COLLECTOR ||--o{ HARVEST : supplies
  HARVEST ||--|| SHIPMENT : "is shipped as"
  BUYER ||--o{ SHIPMENT : receives
  DRIVER ||--o{ SHIPMENT : drives
  VEHICLE ||--o{ SHIPMENT : carries
  SHIPMENT ||--o{ STATUS_LOG : has
  SHIPMENT ||--o| RECEIPT : "ends with"
  SHIPMENT ||--o{ INCIDENT : "may raise"
```

| Entity | Source Table | Records |
|---|---|---:|
| Harvest Transactions | `transaksi_panen` | 1,500 |
| Shipments | `pengiriman` | 1,500 |
| Delivery Receipts and Claims | `penerimaan` | 1,480 |
| Status History | `log_status` | 7,120 |
| Incidents | `insiden` | 349 |
| Collectors | `master_pengepul` | 10 |
| Drivers | `master_driver` | 12 |
| Vehicles | `master_kendaraan` | 10 |
| Buyers | `master_buyer` | 15 |

**Data Relationships:**
- Each harvest transaction is linked to one shipment.
- Each shipment is linked to a buyer, driver, and vehicle.
- A shipment can have multiple status logs and incidents.
- Delivered shipments have a receipt record, which also stores claim information.
- The sample dataset does not include a user table.

## 3. Key Data Requirements

| Data Area | Main Fields |
|---|---|
| Harvest | Harvest ID, date, collector, commodity, grade, gross weight, pickup location |
| Shipment | Shipment ID, harvest ID, buyer, driver, vehicle, scheduled and actual times, loaded weight, delivery status |
| Receipt | Receipt ID, shipment ID, sent quantity, received quantity, discrepancy, discrepancy category, delivery proof |
| Incident | Incident ID, shipment ID, incident type, severity, response time, response target, follow-up status |
| Claim | Claim status, opening and closing dates, handling duration, approved claim value |
| Status History | Shipment ID, status, timestamp, recorded by, update source |
| Master Data | Collector, driver, vehicle, and buyer IDs and relevant details |

### Important Data Values

| Field | Main Values |
|---|---|
| `status_pengiriman` | Delivered, Failed |
| `status_ketepatan` | On time, Late, Not delivered |
| `log_status.status` | Created, Picked Up, In Transit, Arrived, Delivered, Failed |
| `kategori_selisih` | Natural weight loss, Damaged goods, Rejected goods, Weighing error, Wrong delivery, No discrepancy |
| `status_klaim` | No claim, In progress, Approved, Partly approved, Rejected |
| `jenis_insiden` | Late delivery, Weighing difference, Rejected goods, Damaged goods, Vehicle problem, Failed delivery, Wrong delivery |

## 4. KPI Definitions

The following KPIs are calculated using the simulated dataset.

| KPI | Definition | Result |
|---|---|---:|
| On-time Delivery Rate | On-time delivered shipments / all delivered shipments | 78.4% |
| Late Shipments | Deliveries more than 30 minutes late | 320 |
| Failed Delivery Rate | Failed shipments / all shipments | 1.3% |
| Discrepancy Rate | Total discrepancy / total quantity sent | 8.0% |
| Discrepancy Value | Estimated value of quantity discrepancies | Rp 3,074,042,900 |
| Claims Opened | Receipts with a claim | 818 |
| Average Claim Handling Time | Average working days to close claims | 9.2 days |
| Incidents | Total recorded incidents | 349 |
| Incident Response Within Target | Incidents responded to within target time | 60.7% |

## 5. Data Quality Notes

- Total shipments: 1,500, consisting of 1,480 delivered and 20 failed.
- Failed shipments do not have delivery receipt records.
- Blank fields are intentional when information does not apply.
- Discrepancies include natural weight loss, damaged goods, rejected goods, weighing errors, and wrong delivery.
- 14.4% of shipments have no `In Transit` record in the status history.
- `Arrived` is an optional event. The five main statuses are `Created`, `Picked Up`, `In Transit`, `Delivered`, and `Failed`.
- Calculated fields, such as quantity discrepancy and claim handling duration, are stored as values in the sample data.
- Data checks confirm valid record relationships and consistent sent, discrepancy, and received quantities.
- All names, prices, vehicle details, and operational records are fictional.

---
