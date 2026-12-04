# Order-to-Cash Process Improvement | Business Analyst Case Study

## Executive summary
This simulated B2B distribution case compares a manually administered order-to-cash (O2C) process with an integrated ERP-supported workflow. It covers order receipt through payment allocation and transaction closure. No company data was supplied: every baseline, volume, cost and target below is an illustrative planning assumption, not a measured outcome.

## Scope and stakeholders
In scope: order capture and validation, credit approval, inventory reservation, dispatch, invoicing, payment follow-up, reconciliation and closure. Out of scope: procurement, returns, partial shipments, credit notes, disputes requiring legal escalation and detailed ERP implementation. Customer is an external pool; the company pool contains Sales, Credit Control, Warehouse and Accounts Receivable lanes. Finance owns controls, Operations owns throughput, and IT owns integration.

## AS-IS process
![AS-IS BPMN-style preview](AS_IS_Preview.svg)

| Step | Owner | BPMN activity |
|---|---|---|
| 1 | Sales | Message start: receive customer order |
| 2 | Sales | Manually enter and validate order |
| 3 | Sales | XOR: valid? No: obtain corrections and repeat validation; Yes: move to credit |
| 4 | Credit Control | Manually check credit; XOR: approved? No: end rejected; Yes: check inventory |
| 5 | Warehouse | Manually check stock; XOR: available? No: end declined; Yes: fulfill |
| 6 | Warehouse | Pick and pack; dispatch and record shipment |
| 7 | Accounts Receivable | Manually create and send invoice |
| 8 | Accounts Receivable | Wait/check bank receipt; XOR: received? No (overdue): follow up and recheck |
| 9 | Accounts Receivable | Match payment to invoice; XOR: matched? No: investigate mismatch and retry |
| 10 | Accounts Receivable | Post receipt and close order; end |

## Bottlenecks and improvement proposals
| Bottleneck | Likely root cause | Proposed intervention | KPI |
|---|---|---|---|
| Duplicate order entry | Email and spreadsheet handoffs | Digital intake and field validation | Order entry minutes; first-pass accuracy |
| Credit approval queue | Manual checks and approvals | Rule-based checks with human exception review | Credit approval turnaround |
| Stock checks and errors | Disconnected inventory data | Real-time availability and reservation | Inventory-related order failure rate |
| Delayed invoice issuance | Manual shipment handoff | Dispatch-triggered invoice | Dispatch-to-invoice time |
| Overdue collection follow-up | Manual reminders | Due-date notifications and escalation | Overdue balance; follow-up compliance |
| Cash allocation backlog | Manual reconciliation | Bank feed and matching rules | Auto-match rate; receipt-to-posting time |

## TO-BE process
![TO-BE BPMN-style preview](TO_BE_Preview.svg)

| Step | Owner | BPMN activity |
|---|---|---|
| 1 | Sales | Message start: receive customer order |
| 2 | Sales | Digital order capture and validation (service task) |
| 3 | Sales | XOR: valid? No: human correction and retry; Yes: credit assessment |
| 4 | Credit Control | Apply credit rules and review exceptions; XOR: approved? No: reject; Yes: reserve inventory |
| 5 | Warehouse | Check and reserve ERP stock; XOR: available? No: decline; Yes: fulfill |
| 6 | Warehouse | Pick and pack; scan dispatch and update ERP |
| 7 | Accounts Receivable | Auto-generate and send invoice after dispatch |
| 8 | Accounts Receivable | Await receipt or due-date signal; XOR: received? No (overdue): automatic reminder and exception routing, then recheck |
| 9 | Accounts Receivable | Auto-match bank receipt; XOR: matched? No: human exception resolution and retry |
| 10 | Accounts Receivable | Automatically post verified receipt, close transaction; end |

Business controls: role-based approval, audit logs, idempotent order and invoice IDs, stock reservation, credit override approval, reconciliation tolerances and human review for unmatched payments. The descriptive BPMN files are not executable integrations. Detailed timer and bank-message events would be refined during implementation. Stock shortages are assumed to lead to order decline; backorders are out of scope.

## Time and cost model
Assumed average staff touch time per completed order (including typical allocated exception work):

| Activity | AS-IS minutes | TO-BE minutes | Saved minutes |
|---|---:|---:|---:|
| Order capture and validation | 15 | 3 | 12 |
| Credit assessment | 20 | 5 | 15 |
| Inventory check / reservation | 20 | 5 | 15 |
| Pick, pack and dispatch | 25 | 25 | 0 |
| Invoice generation | 20 | 3 | 17 |
| Payment monitoring / reminders | 10 | 5 | 5 |
| Payment reconciliation | 15 | 3 | 12 |
| Receipt posting and closure | 15 | 5 | 10 |
| **Total** | **140** | **54** | **86** |

Touch time reduction = 86 / 140 = 61.43%. At 500 completed orders per month and an assumed loaded labor rate of INR 400/hour, monthly capacity released = 500 x 86 / 60 = 716.67 hours. Gross labor-equivalent benefit = INR 286,666.67/month. With INR 75,000/month recurring automation cost and INR 600,000 one-time investment, net recurring benefit = INR 211,666.67/month; annual net recurring benefit = INR 2,540,000; first-year net benefit = INR 1,940,000; simple payback = 2.83 months after go-live. These figures assume immediate steady-state adoption and fully monetized capacity, exclude taxes and financing, and are not guaranteed cash savings. Redeployed staff time should be reported separately from cash savings.

Elapsed cycle model (calendar days): order-to-invoice 3 -> 1; invoice-to-payment 30 -> 30 (unchanged terms, on-time payment assumed); payment-to-close 1 -> 0.25. Total 34 -> 31.25 days, reduction 2.75 days (8.09%). No improvement in customer payment behavior is assumed; faster invoicing may move the due date earlier under invoice-based terms.

## KPI and implementation plan
| KPI | Baseline assumption | Proposed target |
|---|---:|---:|
| Staff touch time per completed order | 140 min | 54 min |
| Order-to-invoice elapsed time | 3 days | 1 day |
| Receipt-to-close elapsed time | 1 day | 0.25 day |
| Overall elapsed cycle | 34 days | 31.25 days |
| Auto-match rate | Not measured | At least 80% of eligible receipts |
| First-pass order validation | Not measured | At least 95% |

1. Discovery: interview stakeholders, observe handoffs, capture timestamps and exception frequencies.
2. Design: approve future-state BPMN, integration requirements, financial controls and business rules.
3. Pilot: use one order channel and warehouse; test valid orders, invalid orders, rejected credit, stock shortages, overdue payments, mismatches and duplicate messages.
4. Rollout: train users, deploy integrations, monitor exceptions and compare measured KPIs against baseline.

## Acceptance criteria
- Valid order creates one order ID, with required fields validated; invalid orders enter an exception queue.
- Failed credit approval cannot release fulfillment unless a separately authorized override is recorded.
- Inventory must be reserved before picking; unavailable stock cannot trigger dispatch.
- Confirmed shipment produces one invoice, with prices and quantities matching the approved order.
- Unmatched or ambiguous receipts require human review; only verified allocations close orders.
- Due-date reminders stop for settled invoices; audit logs preserve user, time and changes.

## Files and usage
Open `AS_IS_Order_to_Cash.bpmn` and `TO_BE_Order_to_Cash.bpmn` in a BPMN 2.0 modeler such as [Camunda Modeler](https://camunda.com/download/modeler/). Both XML files include BPMN diagram coordinates and are intended for editing and documentation, not deployment. SVG previews are simplified visual companions. `Savings_Model.csv` contains the assumed activity durations. XML well-formedness, references, reachability and diagram element coverage were checked; actual import into Camunda was not tested in this environment.

Reference: [Camunda BPMN symbols](https://camunda.com/bpmn/reference/) and [BPMN primer](https://docs.camunda.io/docs/8.8/components/modeler/bpmn/bpmn-primer/).
