
# 👤 User Stories and Acceptance Criteria

## US-01 — Create a Shipment

**As a** Dispatcher, **I want** to create a shipment order **so that** delivery information is recorded in one place.

### Acceptance Criteria

- Shipment ID is generated automatically.
- Commodity, quantity, pickup location, destination, and delivery schedule are required.
- The shipment is saved with the initial status `Created`.

## US-02 — Assign Driver and Vehicle

**As a** Dispatcher, **I want** to assign a driver and vehicle **so that** each shipment has a clear delivery responsibility.

### Acceptance Criteria

- The dispatcher can select a driver and vehicle.
- The assignment is linked to the shipment.
- Assignment changes are saved in the system.

## US-03 — Update Shipment Status

**As a** Driver, **I want** to update shipment status **so that** the dispatcher can monitor delivery progress.

### Acceptance Criteria

- The driver can update the status to `Picked Up`, `In Transit`, `Delivered`, or `Failed`.
- Each update records the date and time.
- A reason is required when a shipment is marked as `Failed`.

## US-04 — Record Delivery Receipt

**As a** Warehouse Admin, **I want** to record received quantities **so that** differences between shipped and received goods can be identified.

### Acceptance Criteria

- The received quantity is recorded for each shipment.
- The system calculates the quantity difference automatically.
- Shipments with quantity differences are flagged for follow-up.

## US-05 — Record Incidents and Claims

**As a** Dispatcher or Finance Staff, **I want** to record incidents and buyer claims **so that** delivery problems can be followed up properly.

### Acceptance Criteria

- Users can record the incident type and description.
- Supporting evidence can be attached when available.
- Claims have a recorded status and resolution decision.

## US-06 — Monitor Delivery Performance

**As an** Operations Manager, **I want** to view a delivery dashboard **so that** I can monitor operational performance.

### Acceptance Criteria

- The dashboard displays total shipments and shipment statuses.
- On-time delivery and delayed shipments are displayed.
- Quantity discrepancies and incidents can be monitored.
- Results can be filtered by period.
