# VoltGrid FSM: Field Service Management on Zoho Creator

A Field Service Management (FSM) app built in **Zoho Creator** for VoltGrid, a fictional company that installs and services Solar Inverters, Industrial UPS units and EV Chargers in four zones: NCR, Dehradun, Chandigarh and Jaipur.

The business rules are written in **Deluge**, Zoho's scripting language. The app covers the whole service flow: a customer reports a fault, a dispatcher assigns a qualified technician, the technician closes the job with proof of work, stock is deducted, and an invoice is created based on the customer's contract.

## Repository layout

| Folder | What is in it |
|---|---|
| `zoho-app/VoltGrid_FSM.ds` | Full export of the Zoho Creator app (forms, reports, workflows, schedule, dashboard page). Import it with **Zoho Creator → Create App → Import (.ds)**. |
| `deluge/` | Each Deluge script on its own, copied from the export, so it is easy to read. |
| `data/` | Sample master data (CSV) loaded into the app: customers, installed assets, technicians, spare parts. |
| `docs/` | Step-by-step build guide, plus the sample proof-of-work photo used in testing. |

## Forms

1. **Customers**: company, zone, tier (Platinum / Gold / Standard), billing email, credit limit
2. **Installed Assets**: serial number, asset type, customer, warranty expiry date, AMC status
3. **Technicians**: zone, skills, current status, hourly cost rate
4. **Spare Parts Inventory**: SKU, compatible asset type, stock on hand, reorder level, cost and selling price
5. **Service Tickets**: the main job record, with a Parts Used subform, proof-of-work photo and customer signature
6. **Invoices**: created automatically when a ticket is closed

## The 6 challenges and where each one is solved

| # | Challenge | How it works | Script |
|---|---|---|---|
| 1 | **SLA calculation and escalation** | Platinum + Critical → 4 h, Gold + Critical → 8 h, everything else → 24 h. A scheduled check marks tickets that are within 1 hour of their deadline (or past it) as *SLA At Risk* and emails the zone manager. | `06_sla_and_repeat_failure.dg`, `09_hourly_sla_check.dg` |
| 2 | **Filtered dispatch** | The technician list shows only technicians who are in the customer's zone, have the skill for that asset type, and are Available. This is checked again on submit. | `03_filter_technicians.dg`, `04_ticket_validation.dg` |
| 3 | **Inventory validation, auto-deduction and reorder alert** | Submitting more parts than are in stock is blocked. On closing, the stock is deducted, and if it falls below the reorder level the part is flagged and the warehouse is emailed. | `04_ticket_validation.dg`, `07_close_ticket_stock_and_invoice.dg` |
| 4 | **Contract billing** | **Warranty**: everything free. **AMC**: 20% off parts, labour and callout waived. **Out-of-Contract**: full parts price + ₹800/hour labour + ₹1,500 callout. | `07_close_ticket_stock_and_invoice.dg` |
| 5 | **Closure gatekeeping** | A ticket cannot be closed without labour hours, a proof-of-work photo and the customer's signature. Once closed, it cannot be edited. | `04_ticket_validation.dg`, `05_lock_closed_tickets.dg` |
| 6 | **Repeat-failure flag** | A new ticket on a machine that had a ticket closed in the last 15 days is flagged *Repeat Failure*. The earlier ticket is marked *Fix Failed Later*, and the operations head is emailed. | `06_sla_and_repeat_failure.dg` |

## Dashboard

The **Command Center** page shows:
- SLA risk split
- First-time-fix split
- Parts margin by contract type
- Technician workload
- Tickets by status
- A live Low Stock Parts table

## Test results (from the recorded demo)

| Test | Result |
|---|---|
| Pink City (Platinum), Critical ticket | Deadline = reported time + 4 h |
| Dispatch for Pink City + EV Charger | Only Devendra Singh offered |
| 5 × IGBT module with 3 in stock | Blocked: "In stock: 3, you entered: 5" |
| Close without labour hours | Blocked |
| Edit a closed ticket | Blocked: "already Closed and cannot be changed" |
| AMC: 1 × IGBT @ ₹8,500 | Invoice ₹6,800 (20% off, labour waived) |
| Warranty: 1 fan, 1 h | Invoice ₹0 |
| Out-of-Contract: relay ₹3,000, 2 h | Invoice ₹6,100 (3,000 + 1,600 + 1,500) |
| New ticket on a recently repaired inverter | Repeat Failure = true |

## Known limitations

- The app time zone is UTC.
- Zoho Creator schedules cannot run hourly, so the SLA escalation runs **daily**.
- Escalation emails go to the app admin. In a real deployment, replace them with each zone manager's address.
- The Dispatcher, Technician and Finance roles are described in the guide, but they are not set up in this export.
- The export also contains Zoho's sample *Self Service Form* and *Tracker Dashboard*, which came with the app template.
