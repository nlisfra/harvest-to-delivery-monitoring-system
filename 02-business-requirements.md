
# 📋 Business Requirements

## Functional Requirements
| ID | Requirement | Priority |
|---|---|---|
| FR&#8209;01 | Authorized users shall create and manage chili delivery orders with shipment details, quantities, pickup locations, destinations, and schedules. | Must |
| FR&#8209;02 | Dispatchers shall assign drivers and vehicles to delivery orders. | Must |
| FR&#8209;03 | Users shall update shipment statuses: Created, Picked Up, In Transit, Delivered, and Failed. | Must |
| FR&#8209;04 | The system shall record the user, date, and time of every status update. | Must |
| FR&#8209;05 | Warehouse staff shall record received quantities and product conditions. | Must |
| FR&#8209;06 | The system shall calculate quantity differences between shipped and received goods. | Must |
| FR&#8209;07 | Authorized users shall record delivery incidents, including delays, damaged goods, rejected deliveries, and returns. | Must |
| FR&#8209;08 | Users shall record Proof of Delivery (POD), including recipient confirmation and supporting photos or documents. | Should |
| FR&#8209;09 | The system shall identify delayed shipments based on scheduled and actual delivery times. | Should |
| FR&#8209;10 | The system shall allow users to search and filter shipments by date, status, destination, and driver. | Should |
| FR&#8209;11 | Managers shall view delivery performance through a KPI dashboard. | Should |
| FR&#8209;12 | Authorized users shall record and track buyer claims related to delivery discrepancies. | Should |
| FR&#8209;13 | Buyers shall view their shipment status and estimated arrival schedule through a tracking page. | Could |

## Non-Functional Requirements
| ID | Requirement |
|-----|---|
| NFR-01 | The interface shall be simple and easy to use on desktop and mobile devices. |
| NFR-02 | Users shall only access features and data permitted by their assigned roles. |
| NFR-03 | Each shipment shall have a unique ID to maintain data consistency across records. |
| NFR-04 | Important activities and status changes shall be recorded with timestamps and user information. |
| NFR-05 | The system shall support current major web browsers. |
| NFR-06 | The system design should allow future implementation of offline data storage and synchronization. |

## Reporting Requirements
- Total shipments by month and status
- On-time delivery rate
- Delayed shipments by reason
- Quantity discrepancies between shipped and received goods
- Estimated value of product discrepancies
- Incidents by type and follow-up status
- Total claims and average claim resolution time

## Data Requirements
- Shipment ID and order date
- Commodity and shipped quantity
- Pickup location and delivery destination
- Pickup and delivery schedules
- Driver and vehicle information
- Shipment status and activity history
- Received quantity and product condition
- Delivery proof and recipient confirmation
- Incident details and follow-up status
- Claim details and resolution records
- User information and access roles

---
