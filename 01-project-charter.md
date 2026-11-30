
# 📋 Project Charter

## 1. Project Overview

<p align="justify">
AgriTrack is a simulated delivery monitoring system for a medium-sized chili distributor. The business collects chili from several suppliers, stores the products at a consolidation warehouse, and delivers them to buyers such as traditional markets, retailers, and restaurants.
</p>

<p align="justify">
Currently, pickup and delivery activities are coordinated through WhatsApp, phone calls, and Excel spreadsheets, making shipment information difficult to track in one place.
</p>

<p align="justify">
This project proposes a centralized system to manage orders, assign drivers and vehicles, update delivery statuses, record Proof of Delivery (POD), track incidents, and monitor performance through a KPI dashboard. The simulation focuses on curly red chili and bird's eye chili.
</p>

## 2. Business Problem

<p align="justify">
The lack of a centralized delivery monitoring system makes shipment statuses difficult to track, delays and quantity discrepancies harder to investigate, and incident reporting and buyer claim resolution less efficient.
</p>

## 3. Project Objective

<p align="justify">
The project aims to improve delivery visibility, monitor shipment performance, identify delays and quantity discrepancies, and make incident and claim handling more efficient through centralized monitoring and KPI reporting.
</p>

## 4. Project Scope

### 4.1 In Scope

The project covers the following:
- Creating orders for curly red chili and bird's eye chili.
- Assigning drivers and vehicles based on pickup and delivery schedules.
- Updating shipment statuses: `Created`, `Picked Up`, `In Transit`, `Delivered`, and `Failed`.
- Recording delivery proof through photos and recipient confirmation.
- Recording delays, rejections, returns, damaged goods, incidents, and quantity discrepancies.
- Providing a shipment tracking page for buyers.
- Providing a KPI dashboard for dispatchers and management.
- Preparing business and system requirements, process flows, user stories, use cases, prototypes, test cases, and UAT documentation.

### 4.2 Out of Scope

The project does not cover:
- Monitoring farming activities and harvesting processes at the farm level.
- Real-time GPS tracking and automatic route optimization.
- Full payment and invoicing integration or IoT-based temperature sensors.
- Other commodities beyond chili and deployment of a production-ready application.

## 5. Users and Stakeholders

| Stakeholder | Main Needs |
|---|---|
| Operations Manager | Monitor KPIs, operational costs, and product losses. |
| Dispatcher / Logistics Team | Track shipment statuses and follow up on delays. |
| Driver | Update delivery statuses and upload delivery proof easily. |
| Warehouse Admin | Record incoming and outgoing quantities and identify discrepancies. |
| Supplier | Receive pickup schedules and delivery confirmation. |
| Buyer | Track shipments and submit complaints when issues occur. |
| Finance Team | Review delivery proof and supporting documents for claim handling. |
| IT Team | Support technical requirements, system security, and maintenance. |

## 6. Assumptions and Constraints

### 6.1 Assumptions
- The system is designed for a chili distributor with a delivery process from suppliers to a consolidation warehouse and then to buyers.
- Master data is available in spreadsheets, and drivers use smartphones to update shipment statuses and upload delivery proof.
- The assumed operational volume is 1,500 shipments from January to June 2026. All data used in this project is simulated.

### 6.2 Constraints
- The system focuses only on chili delivery monitoring and does not include real-time GPS tracking, route optimization, or payment integration.
- Internet connectivity in some pickup areas is assumed to be unstable. Offline access and data synchronization are considered for future development.
- The project is limited to requirements analysis, documentation, Figma prototypes, an Excel dashboard, and testing using simulated data. Production deployment is not included.
  
## 7. Initial Risks and Mitigation

| Risk | Proposed Mitigation |
|---|---|
| Drivers may be slow to adopt the system | Keep the interface simple, provide basic user guidance, and involve drivers in design validation. |
| Project requirements may keep changing | Prioritize features and document changes through a change request process. |
| Inconsistent master data | Review and clean the data before using it. |
| Poor internet connectivity affects status updates | Consider offline data storage and synchronization for future development. |
| Missing delivery proof | Make delivery proof a required part of the shipment completion process. |

## 8. Success Criteria

The proposed system will be considered successful if it can:
- Allow users to track shipments from pickup until delivery.
- Identify delayed shipments by comparing scheduled and actual delivery times.
- Calculate quantity discrepancies between shipped and received goods.
- Record incidents and claims and track their resolution status.
- Display delivery KPIs through a dashboard to support operational reviews.
- Ensure system requirements can be traced to test scenarios through UAT.

---

**Project Note:** AgriTrack is a self-initiated simulation project developed for an IT Business Analysis and System Analysis portfolio. All business scenarios, requirements, and datasets are fictional and do not represent the actual operations of any company.
