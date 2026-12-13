# 08. UAT Plan and Test Scenarios
## Harvest-to-Delivery Monitoring System

| Document Information | Details |
|---|---|
| Project | AgriTrack |
| Document Type | UAT Plan and Test Scenarios |
| Version | 1.0 |
| Date | 13 December 2026 |
| Status | Draft - Portfolio Simulation |

> **Note:** AgriTrack is a simulated company. The project scenario, process assumptions, and dataset are created for portfolio purposes and do not represent real stakeholder interviews or company operations. All figures are based on the simulated dataset.

## 1. Purpose and Scope

This document describes the User Acceptance Testing (UAT) approach for the Harvest-to-Delivery Monitoring System. It defines the test scenarios used to review whether the proposed system design meets the business requirements, user stories, use cases, and business rules.

The UAT scope covers the Figma prototype, Excel dashboard, and simulated dataset. Since no working application has been developed, testing is conducted as a structured walkthrough and data validation exercise. The author performs the walkthrough by acting as each user role. Therefore, the results represent a portfolio simulation, not formal acceptance by actual business users.

All scenarios are currently marked **Not Run** until the walkthrough is performed and the results are documented.

## 2. UAT Approach

- **Test basis:** Business Requirements (02), User Stories (04), Use Cases and Business Rules (05), and Data Requirements and Dictionary (06).
- **Test objects:** Figma prototype screens, Excel KPI dashboard, and simulated dataset.
- **Execution method:** Walk through each scenario, compare the observed result with the expected result, and record any gap.
- **Data validation:** Use available shipment and receipt records to verify calculations, status information, and dashboard figures.
- **Limitation:** Interactive system behavior, role-based security, browser compatibility, and offline synchronization cannot be fully verified because there is no deployed application.

## 3. Roles for the Walkthrough

| Role Played | Activities Reviewed |
|---|---|
| Dispatcher | Create orders, assign drivers and vehicles, monitor shipments, record incidents |
| Driver | Update shipment status and record proof of delivery |
| Warehouse Admin | Record received quantities and delivery conditions |
| Finance | Review and manage buyer claims |
| Operations Manager | Review KPI dashboard and access-related design |
| Buyer | Review shipment tracking information |

## 4. Entry and Exit Criteria

### Entry Criteria

- Business requirements, user stories, use cases, and business rules are documented.
- Figma prototype screens and the Excel dashboard are available for review.
- The simulated dataset has completed the planned data integrity checks.
- Test scenarios and expected results are documented.

### Exit Criteria

- All High-priority scenarios have been reviewed.
- Results and observations are documented for each executed scenario.
- No unresolved Critical or High-severity issue remains without a documented decision.
- Any scenario that cannot be tested due to the portfolio simulation limitation is clearly recorded.
- Remaining issues have an agreed workaround or are documented as future improvements.

## 5. Scenario Priority and Defect Severity

### Scenario Priority

| Priority | Meaning |
|---|---|
| High | Covers a Must Have requirement or a critical business rule. |
| Medium | Covers a Should Have requirement or an important quality check. |
| Low | Covers a Could Have requirement or a design review. |

### Defect Severity

| Severity | Meaning |
|---|---|
| Critical | A key function or core data result is incorrect, with no reasonable workaround. |
| High | A key function is affected, but a workaround may be available. |
| Medium | A secondary function or calculation detail is incorrect. |
| Low | A wording, layout, or cosmetic issue. |

**Defect statuses:** New, Open, In Fix, Ready for Retest, Closed, Rejected, Deferred.

**Defect log fields:** Defect ID, Scenario ID, Title, Steps to Reproduce, Expected Result, Actual Result, Severity, Status, Date Found, and Date Closed.

## 6. Scenario Summary

There are 42 test scenarios: 22 High, 17 Medium, and 3 Low priority.

| ID | Scenario | Covers | Priority | Status |
|---|---|---|---|---|
| TS-01 | Create an order with all required details | FR-01, BRL-01 | High | Not Run |
| TS-02 | Reject an order with a missing detail | FR-01 | High | Not Run |
| TS-03 | Shipment IDs are unique | FR-01, NFR-03, BRL-01 | High | Not Run |
| TS-04 | Assign a driver and a vehicle | FR-02 | High | Not Run |
| TS-05 | Only master data can be assigned | FR-02 | Medium | Not Run |
| TS-06 | Move a shipment through every status | FR-03, BRL-02 | High | Not Run |
| TS-07 | Only predefined statuses are offered | FR-03, BRL-02 | Medium | Not Run |
| TS-08 | Failed needs a reason | FR-03, BRL-05 | High | Not Run |
| TS-09 | A status update records date, time and user | FR-04, NFR-04 | High | Not Run |
| TS-10 | History lists all updates in time order | FR-04 | Medium | Not Run |
| TS-11 | Record the quantity received | FR-05 | High | Not Run |
| TS-12 | Reject an invalid quantity | FR-05 | Medium | Not Run |
| TS-13 | The discrepancy is calculated | FR-06, BRL-03 | High | Not Run |
| TS-14 | No discrepancy means no flag | FR-06, BRL-04 | High | Not Run |
| TS-15 | A discrepancy is flagged, not called a loss | FR-06, BRL-04 | High | Not Run |
| TS-16 | Assign a discrepancy category | FR-06, BRL-09 | Medium | Not Run |
| TS-17 | Record an incident | FR-07, BRL-10 | High | Not Run |
| TS-18 | An incident needs a follow-up status | FR-07, BRL-06 | High | Not Run |
| TS-19 | Record a rejected shipment | FR-07 | Medium | Not Run |
| TS-20 | Record proof of delivery | FR-08 | High | Not Run |
| TS-21 | Proof stays on the right shipment | FR-08 | Medium | Not Run |
| TS-22 | Filter delivery records | FR-10 | Medium | Not Run |
| TS-23 | A filter with no results | FR-10 | Low | Not Run |
| TS-24 | The dashboard shows the KPI cards | FR-11 | High | Not Run |
| TS-25 | The on-time rate reconciles | FR-11, BRL-07 | Medium | Not Run |
| TS-26 | The dashboard follows the period | FR-11 | Medium | Not Run |
| TS-27 | Role limits: driver | NFR-02 | High | Not Run |
| TS-28 | Role limits: warehouse and manager | NFR-02 | Medium | Not Run |
| TS-29 | A shipment is flagged late | FR-09, BRL-07 | High | Not Run |
| TS-30 | The 30-minute boundary | FR-09, BRL-07 | High | Not Run |
| TS-31 | Open a claim with the data attached | FR-12 | High | Not Run |
| TS-32 | Record a claim decision | FR-12, BRL-11 | High | Not Run |
| TS-33 | Claim handling time in working days | FR-12, BRL-08 | High | Not Run |
| TS-34 | An open claim stays open | FR-12, BRL-11 | Medium | Not Run |
| TS-35 | A buyer sees only their own shipments | FR-13 | Low | Not Run |
| TS-36 | A driver can update a status without help | NFR-01 | Medium | Not Run |
| TS-37 | Changes leave an audit trail | NFR-04 | Medium | Not Run |
| TS-38 | Review browser compatibility | NFR-05 | Medium | Not Run |
| TS-39 | Connectivity: design review | NFR-06 | Low | Not Run |
| TS-40 | Data check: sent minus discrepancy equals received | FR-06, BRL-03 | High | Not Run |
| TS-41 | KPI check: discrepancy rate and value | FR-06, FR-11 | Medium | Not Run |
| TS-42 | KPI check: claim handling time | FR-12, BRL-08 | Medium | Not Run |

## 7. Detailed Test Scenarios

| ID | Scenario | Test Data | Steps | Expected Result | Priority |
|---|---|---|---|---|---|
| TS-01 | Create an order with all required details | New order based on SHP-00001: cabai merah keriting, 710 kg, destination BYR-12. | 1. Open the new order screen.<br>2. Fill in commodity, quantity, pickup location, destination, and schedule.<br>3. Save. | The order is saved with a unique shipment ID and the status Created. | High |
| TS-02 | Reject an order with a missing detail | Same order, with quantity left empty. | 1. Leave the quantity empty.<br>2. Save. | The order is not saved, and the missing quantity is indicated. | High |
| TS-03 | Shipment IDs are unique | Two new orders; sample dataset contains 1,500 shipment rows. | 1. Create two orders one after another.<br>2. Compare their shipment IDs.<br>3. Count distinct shipment IDs in the sample data. | The two IDs differ. The sample data contains 1,500 distinct IDs for 1,500 rows. | High |
| TS-04 | Assign a driver and a vehicle | Order from TS-01; driver DRV-04 and vehicle KND-03. | 1. Open the order.<br>2. Choose DRV-04 and KND-03.<br>3. Save.<br>4. Review the driver's assigned list. | The selected driver and vehicle appear on the order, and the order appears in the driver's assigned list. | High |
| TS-05 | Only master data can be assigned | Driver ID DRV-99, which does not exist in the master data. | 1. Try to assign DRV-99. | DRV-99 cannot be selected as an assigned driver. | Medium |
| TS-06 | Move a shipment through every status | Shipment SHP-00001. | 1. Review the status flow: Created, Picked Up, In Transit, and Delivered. | Each predefined status is represented in the shipment flow and appears in the correct sequence. | High |
| TS-07 | Only predefined statuses are offered | Any open shipment. | 1. Open the status list.<br>2. Review the available status options. | Only Created, Picked Up, In Transit, Delivered, and Failed are available. | Medium |
| TS-08 | Failed needs a reason | Shipment SHP-00053. | 1. Choose Failed and attempt to save without a reason.<br>2. Enter a reason and save again. | Saving without a reason is rejected. The status can be recorded when a reason is provided. | High |
| TS-09 | A status update records date, time and user | Any shipment. | 1. Update the status as a driver.<br>2. Review the shipment history. | The status history records the date, time, and user responsible for the update. | High |
| TS-10 | History lists all updates in time order | Shipment SHP-00001. | 1. Open the shipment history.<br>2. Review the order of recorded updates. | All recorded updates are displayed in chronological order. | Medium |
| TS-11 | Record the quantity received | Shipment SHP-00001: 710.4 kg sent. | 1. Enter 710.4 kg as the received quantity.<br>2. Save. | The received quantity is recorded and can be viewed alongside the sent quantity. | High |
| TS-12 | Reject an invalid quantity | Test values: 0, -5, and abc. | 1. Enter each value as the received quantity.<br>2. Attempt to save. | Invalid quantity values are rejected. | Medium |
| TS-13 | The discrepancy is calculated | Shipment SHP-00226: 455.0 kg sent and 427.6 kg received. | 1. Enter the received quantity.<br>2. Save and review the result. | The discrepancy is calculated as 27.4 kg, approximately 6.0%. | High |
| TS-14 | No discrepancy means no flag | Shipment SHP-00001: 710.4 kg sent and 710.4 kg received. | 1. Enter the received quantity.<br>2. Save and review the shipment. | The discrepancy is 0 kg and the shipment is not flagged for a quantity discrepancy. | High |
| TS-15 | A discrepancy is flagged, not called a loss | Shipment SHP-00034: 700.3 kg sent, discrepancy 170.8 kg (24.4%). | 1. Save the receipt.<br>2. Open the shipment record. | The discrepancy is flagged for investigation and is not automatically labelled as product loss. | High |
| TS-16 | Assign a discrepancy category | Shipment SHP-00052: 210.3 kg rejected by the buyer. | 1. Open the receipt with a discrepancy.<br>2. Select a discrepancy category. | A discrepancy category is assigned to the record. | Medium |
| TS-17 | Record an incident | Shipment SHP-00042: 646 minutes late, with traffic as the stated cause. | 1. Add an incident.<br>2. Select the relevant incident type.<br>3. Add a description and follow-up status.<br>4. Save. | The incident is saved and linked to the shipment. | High |
| TS-18 | An incident needs a follow-up status | Same shipment as TS-17. | 1. Add an incident.<br>2. Leave the follow-up status empty.<br>3. Attempt to save. | The incident cannot be saved without a follow-up status. | High |
| TS-19 | Record a rejected shipment | Shipment SHP-00052: 210.3 kg of 714.9 kg rejected. | 1. Add an incident with the type Rejected Goods.<br>2. Enter a description.<br>3. Save. | The rejection incident is recorded against the correct shipment. | Medium |
| TS-20 | Record proof of delivery | Shipment SHP-00001. | 1. Add recipient confirmation and a delivery photo.<br>2. Save.<br>3. Review the shipment record. | The proof of delivery information is associated with the shipment. | High |
| TS-21 | Proof stays on the right shipment | Two shipment records; proof is added to only one. | 1. Add proof of delivery to the first shipment.<br>2. Open the second shipment. | The proof of delivery is visible only on the shipment to which it was added. | Medium |
| TS-22 | Filter delivery records | Sample data containing 1,500 shipments. | 1. Filter by status Failed.<br>2. Filter by driver DRV-04.<br>3. Filter by destination BYR-12.<br>4. Apply DRV-04 and Failed together. | The resulting counts are 20, 126, 106, and 2, respectively. | Medium |
| TS-23 | A filter with no results | A combination of status and driver with no matching shipments. | 1. Apply the filter combination. | The result indicates that no shipments match the selected filters. | Low |
| TS-24 | The dashboard shows the KPI cards | Full-period sample data. | 1. Open the dashboard in the manager view.<br>2. Review the KPI cards. | The dashboard displays 1,500 shipments, 320 late shipments, an on-time rate of 78.4%, 1,356 discrepancy records, and 349 incident records. | High |
| TS-25 | The on-time rate reconciles | Sample delivery data. | 1. Count on-time delivered shipments.<br>2. Divide by total delivered shipments.<br>3. Compare the result with the dashboard. | 1,160 of 1,480 delivered shipments equals approximately 78.4%, consistent with the dashboard. | Medium |
| TS-26 | The dashboard follows the period | Dashboard period: March 2026. | 1. Select March 2026.<br>2. Review the displayed figures. | Dashboard figures reflect the selected month. The simulated data contains 236 delivered shipments in March. | Medium |
| TS-27 | Role limits: driver | Driver role. | 1. Review the driver's shipment list in the role design.<br>2. Review access to the manager dashboard. | The role design limits the driver to relevant delivery activities and does not provide manager dashboard access. Actual security enforcement is not tested in the prototype. | High |
| TS-28 | Role limits: warehouse and manager | Warehouse Admin and Operations Manager roles. | 1. Review the Warehouse Admin permissions.<br>2. Review the Operations Manager permissions. | Warehouse Admin is not assigned driver/vehicle management access, while the Operations Manager can access the KPI dashboard. Actual permission enforcement is not tested in the prototype. | Medium |
| TS-29 | A shipment is flagged late | Shipment SHP-00042: arrival recorded 646 minutes after schedule. | 1. Review the shipment against its scheduled arrival time.<br>2. Check the late-shipment indicator. | The shipment is identified as late according to the 30-minute business rule. | High |
| TS-30 | The 30-minute boundary | SHP-00021: 30 minutes after schedule; SHP-00675: 47 minutes after schedule. | 1. Review the arrival time for each shipment.<br>2. Apply the on-time rule. | SHP-00021 is considered on time. SHP-00675 is considered late. | High |
| TS-31 | Open a claim with the data attached | Shipment SHP-00052: discrepancy recorded. | 1. Open the shipment as Finance.<br>2. Start a claim using the shipment discrepancy information. | The claim record refers to the related shipment and its discrepancy information. | High |
| TS-32 | Record a claim decision | Receipt RCV-00006: claimed amount Rp1,587,200. | 1. Record the decision as partly approved.<br>2. Enter the approved value of Rp1,006,044.<br>3. Save. | The claim records the decision, approved value, and closing date. | High |
| TS-33 | Claim handling time in working days | Receipt RCV-00052: opened 10 January 2026 and closed 2 February 2026. | 1. Open the closed claim.<br>2. Review its handling time. | The handling time is displayed as 15 working days. | High |
| TS-34 | An open claim stays open | Receipt RCV-01296: opened 13 June 2026, with no decision recorded. | 1. Open the claim record. | The claim remains open, with no closing date or completed handling time. | Medium |
| TS-35 | A buyer sees only their own shipments | Tracking page for buyer BYR-12. | 1. Open the buyer tracking page.<br>2. Review the displayed shipment information. | The tracking view displays only shipments associated with BYR-12, including their status and scheduled arrival. This is a design review, not a live access-control test. | Low |
| TS-36 | A driver can update a status without help | Driver screen in the Figma prototype. | 1. Review the steps needed to update a shipment status.<br>2. Check whether the labels and actions are understandable. | The status update flow is clear and usable. A three-step completion target may be used as a design review target, not as an approved business requirement. | Medium |
| TS-37 | Changes leave an audit trail | Any receipt or shipment record. | 1. Review the proposed history/audit information for a record change.<br>2. Check the required old value, new value, time, and user information. | The design and data requirements identify the information needed to trace important changes. Actual audit logging is not tested in a working application. | Medium |
| TS-38 | Review browser compatibility | Figma prototype and Excel dashboard, viewed in available major browsers. | 1. Open the prototype and dashboard in representative current browsers.<br>2. Review whether the content can be viewed consistently. | Any visible display issues are recorded. This review does not establish full application browser compatibility. | Medium |
| TS-39 | Connectivity: design review | Prototype screens and NFR-06 requirement. | 1. Review the requirement for future offline storage and synchronization.<br>2. Record design considerations and dependencies. | Offline storage and synchronization are documented as future design considerations. No offline functionality is claimed or tested in this phase. | Low |
| TS-40 | Data check: sent minus discrepancy equals received | All 1,480 receipt records in the sample dataset. | 1. Compare sent quantity minus discrepancy with received quantity for each receipt. | No receipt differs by more than 0.1 kg. The dataset check recorded 0 mismatches. | High |
| TS-41 | KPI check: discrepancy rate and value | Full-period sample data. | 1. Sum the discrepancy quantity and total sent quantity.<br>2. Calculate the discrepancy rate and value.<br>3. Compare with the dashboard. | 59,510 kg of 743,924 kg is approximately 8.0%, with a simulated discrepancy value of Rp3,074,042,900. | Medium |
| TS-42 | KPI check: claim handling time | Closed and open claims in the sample dataset. | 1. Calculate the average working-day handling time for closed claims.<br>2. Compare with the KPI figure. | The 759 closed claims average 9.2 working days. Another 59 claims remain open. | Medium |

## 8. Sign-off

This document is prepared for a portfolio simulation. No external business user or project sponsor has participated in or approved the walkthrough. Therefore, this document does not represent formal UAT sign-off.

In a real implementation, the designated business owner or authorized user representative would review the executed scenarios, outstanding issues, and exit criteria before providing acceptance.
