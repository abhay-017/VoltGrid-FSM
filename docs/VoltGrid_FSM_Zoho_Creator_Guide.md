# VoltGrid FSM in Zoho Creator: Step-by-Step Guide

This guide takes you from an empty Zoho Creator account to a finished, tested app.
Do the steps **in order**. Each step builds on the one before.

> **Tip:** Zoho changes menu names now and then. If a button is not exactly where this guide says, look for a similar word nearby (for example, "Workflow" vs "Workflows"). The idea stays the same.

---

## Before you start: 3 important rules

1. **Field names matter.** Every field in Zoho has a *Field Name* (also called the "link name"), like `Company_Name`. The Deluge code in this guide uses these exact names. When you add a field, click it, and in the right-hand panel check that the **Field Name** matches the name in this guide. If it doesn't, change it.
2. **Build forms in order.** A Lookup field can only point to a form that already exists. So: Customers → Installed Assets → Technicians → Spare Parts → Service Tickets → Invoices.
3. **Save after every script.** After pasting code, click **Save**. If Zoho shows a red error, read the line number. Usually it is a field name that doesn't match.

---

# PHASE 1: Create the app and the master forms

## Step 1: Create the application

1. Log in at **creator.zoho.com** (or .in if your account is in India).
2. Click **Create Application** (or **+ Create** → **Application**).
3. Choose **Create from Scratch**.
4. Name it **VoltGrid FSM**. Click **Create**.
5. You are now in the **Edit / Design mode** of the app. This is where you build things.

## Step 2: Build the Customers form

1. Click **Create** (or **+**) → **Form** → **From Scratch**. Name it **Customers**.
2. Drag these fields from the left panel onto the form:

| Field label | Field type | Field Name (link name) | Settings |
|---|---|---|---|
| Company Name | Single Line | `Company_Name` | Mark **Mandatory** and **No duplicate values** |
| Zone | Drop Down | `Zone` | Choices: NCR, Dehradun, Chandigarh, Jaipur. Mandatory |
| Tier | Drop Down | `Tier` | Choices: Platinum, Gold, Standard. Mandatory |
| Billing Email | Email | `Billing_Email` | |
| Credit Limit | Currency | `Credit_Limit` | Currency: INR (₹) |

3. Click **Done** / **Save**.

## Step 3: Build the Installed Assets form

1. Create a new form called **Installed Assets**. (The Field Name of the form should become `Installed_Assets`.)
2. Add:

| Field label | Field type | Field Name | Settings |
|---|---|---|---|
| Serial Number | Single Line | `Serial_Number` | Mandatory + **No duplicate values** |
| Asset Type | Drop Down | `Asset_Type` | Choices: Solar Inverter, Industrial UPS, EV Charger |
| Customer | Lookup | `Customer` | Lookup form: **Customers**, display field: **Company Name** |
| Installation Date | Date | `Installation_Date` | |
| Warranty Expiry Date | Date | `Warranty_Expiry_Date` | Mandatory |
| AMC Status | Radio | `AMC_Status` | Choices: Active, Expired |

> The "No duplicate values" setting on Serial Number is your **Unique** rule. Teachers check this.

## Step 4: Build the Technicians form

Create a form called **Technicians**:

| Field label | Field type | Field Name | Settings |
|---|---|---|---|
| Employee ID | Single Line | `Employee_ID` | Mandatory + No duplicate values |
| Technician Name | Single Line | `Technician_Name` | Mandatory |
| Email | Email | `Email` | Mandatory + No duplicate values (used for login security later) |
| Assigned Zone | Drop Down | `Assigned_Zone` | NCR, Dehradun, Chandigarh, Jaipur |
| Skills | Multi Select | `Skills` | Solar Inverter, Industrial UPS, EV Charger |
| Current Status | Drop Down | `Current_Status` | Available, On-Job, On-Leave |
| Hourly Cost Rate | Currency | `Hourly_Cost_Rate` | |

> **Important:** Use the exact words **Solar Inverter, Industrial UPS, EV Charger** for Skills. They must match the Asset Type words exactly, because the code compares them.

## Step 5: Build the Spare Parts Inventory form

Create a form called **Spare Parts Inventory** (Field Name `Spare_Parts_Inventory`):

| Field label | Field type | Field Name | Settings |
|---|---|---|---|
| Part SKU | Single Line | `Part_SKU` | Mandatory + No duplicate values |
| Part Name | Single Line | `Part_Name` | |
| Compatible Asset Type | Drop Down | `Compatible_Asset_Type` | Solar Inverter, Industrial UPS, EV Charger |
| Stock on Hand | Number | `Stock_on_Hand` | |
| Reorder Level | Number | `Reorder_Level` | |
| Unit Cost Price | Currency | `Unit_Cost_Price` | |
| Unit Selling Price | Currency | `Unit_Selling_Price` | |
| Below Reorder | **Formula** | `Below_Reorder` | Formula: `if(Stock_on_Hand < Reorder_Level, "Yes", "No")` |

> **Why the Formula field?** Zoho report filters cannot compare two fields (Stock vs Reorder Level). This field does the comparison for us, so later we can simply filter "Below Reorder = Yes".

## Step 6: Import your CSV data

Now load your 4 CSV files. Go to **Live mode** (click **Access this application** or the "Live" / play button at the top).

For each form, in this order:
1. **Customers** → `1_Customers.csv`
2. **Installed Assets** → `2_Installed_Assets.csv`
3. **Technicians** → `3_Technicians.csv`
4. **Spare Parts Inventory** → `4_Spare_Parts_Inventory.csv`

How to import:
1. Open the form's report (for example **All Customers**).
2. Click the **⋯ (More)** menu → **Import Data**.
3. Choose the CSV file.
4. On the mapping screen, match each CSV column to the right field (for example CSV "Name" → `Technician Name`).
5. For the **Customer** lookup in Installed Assets: the CSV contains the company name. Zoho matches it to the Customer record because the lookup displays Company Name.
6. Click **Import**. Check the report to see the rows.

Check after import: Spare Parts should show **Below Reorder = Yes** for SP-INV-02, SP-UPS-01 and SP-EV-02 (their stock is already below the reorder level).

---

# PHASE 2: The main working forms

## Step 7: Build the Service Tickets form

Go back to **Edit mode**. Create a form called **Service Tickets** (Field Name `Service_Tickets`). Add:

| Field label | Field type | Field Name | Settings |
|---|---|---|---|
| Ticket ID | Auto Number | `Ticket_ID` | Prefix: `TKT-`, start: 1001 |
| Customer | Lookup | `Customer` | Lookup to **Customers** (Company Name). Mandatory |
| Installed Asset | Lookup | `Installed_Asset` | Lookup to **Installed Assets** (Serial Number). Mandatory |
| Issue Priority | Drop Down | `Issue_Priority` | Critical, High, Normal. Mandatory |
| Reported Timestamp | Date-Time | `Reported_Timestamp` | |
| SLA Deadline | Date-Time | `SLA_Deadline` | |
| Assigned Technician | Lookup | `Assigned_Technician` | Lookup to **Technicians** (Technician Name) |
| Job Status | Drop Down | `Job_Status` | Open, Assigned, In-Progress, Pending Parts, Closed |
| Labor Hours | Decimal | `Labor_Hours` | |
| Proof of Work Photo | Image | `Proof_of_Work_Photo` | |
| Customer Digital Signature | Signature | `Customer_Digital_Signature` | |
| Repeat Failure | Decision Box | `Repeat_Failure` | Default: unchecked |
| Fix Failed Later | Decision Box | `Fix_Failed` | Default: unchecked (helper for FTFR) |
| SLA At Risk | Decision Box | `SLA_At_Risk` | Default: unchecked (helper for red flag) |
| Closed Timestamp | Date-Time | `Closed_Timestamp` | (helper for SLA %) |

## Step 8: Add the Parts Used subform

1. Still in Service Tickets, drag a **Subform** field onto the form.
2. Choose **Blank Subform** (a new subform). Label: **Parts Used**, Field Name `Parts_Used`.
3. Inside the subform, add:

| Field label | Field type | Field Name | Settings |
|---|---|---|---|
| Part | Lookup | `Part` | Lookup to **Spare Parts Inventory** (show Part Name or Part SKU) |
| Quantity Used | Number | `Quantity_Used` | |
| Unit Selling Price | Currency | `Unit_Selling_Price` | |

4. Save the form.

## Step 9: Build the Invoices form

Create a form called **Invoices**:

| Field label | Field type | Field Name |
|---|---|---|
| Invoice Number | Auto Number (prefix `INV-`) | `Invoice_Number` |
| Service Ticket | Lookup → Service Tickets (Ticket ID) | `Service_Ticket` |
| Customer | Lookup → Customers | `Customer` |
| Contract Applied | Single Line | `Contract_Applied` |
| Parts Total | Currency | `Parts_Total` |
| Parts Cost | Currency | `Parts_Cost` |
| Parts Margin | Currency | `Parts_Margin` |
| Labor Total | Currency | `Labor_Total` |
| Callout Fee | Currency | `Callout_Fee` |
| Discount | Currency | `Discount` |
| Final Payable Amount | Currency | `Final_Payable_Amount` |

> Parts Cost and Parts Margin are extra fields. We need them for the "Parts Gross Margin" number on the dashboard.

---

# PHASE 3: Business logic (Workflows + Deluge code)

**How to create a form workflow (you will do this many times):**
1. In Edit mode, click **Workflow** (top bar) → **Form Workflows** → **+ Create Workflow**.
2. Pick the **Form** (e.g. Service Tickets).
3. Pick **Record event** (Created / Edited / Created or Edited) and **Form event** (Load of the form / Validations on form submission / Successful form submission / User input of a field).
4. Give it a name → **Create Workflow**.
5. Click **Add New Action** → **Deluge Script**. Paste the code. Click **Save**.

## Step 10: On Load: set default values and hide helper fields

- Form: **Service Tickets** | Record event: **Created or Edited** | Form event: **Load of the form**
- Name: `Ticket On Load`

```deluge
if(input.Reported_Timestamp == null)
{
	input.Reported_Timestamp = zoho.currenttime;
}
if(input.Job_Status == null)
{
	input.Job_Status = "Open";
}
// Users must not type these. The system fills them.
disable SLA_Deadline;
disable Reported_Timestamp;
disable Repeat_Failure;
hide Fix_Failed;
hide SLA_At_Risk;
hide Closed_Timestamp;
```

## Step 11: Filter Installed Asset by Customer (cascading lookup)

- Form: **Service Tickets** | Record event: **Created or Edited** | Form event: **User input of a field** → field **Customer**
- Name: `Filter Assets by Customer`

```deluge
clear Installed_Asset;
clear Assigned_Technician;
if(input.Customer != null)
{
	assetIds = Installed_Assets[Customer == input.Customer].ID.getAll();
	Installed_Asset:ui.add(assetIds);
}
```

Now, when you pick "Apex Multi-Specialty Hospital", only its two UPS machines show up.

## Step 12: Smart technician filter (Challenge 2)

- Form: **Service Tickets** | Record event: **Created or Edited** | Form event: **User input of a field** → field **Installed Asset**
- Name: `Filter Technicians`

```deluge
clear Assigned_Technician;
if(input.Customer != null && input.Installed_Asset != null)
{
	cust = Customers[ID == input.Customer];
	asset = Installed_Assets[ID == input.Installed_Asset];
	techList = Technicians[Assigned_Zone == cust.Zone && Current_Status == "Available"];
	for each t in techList
	{
		if(t.Skills.contains(asset.Asset_Type))
		{
			Assigned_Technician:ui.add(t.ID);
		}
	}
}
```

The list now shows only technicians who are **in the same zone + have the right skill + are Available**.

## Step 13: On Load filter for edit mode

When a ticket is opened again for editing, the lists should still be filtered. Add these lines to the bottom of the **Ticket On Load** script from Step 10:

```deluge
if(input.Customer != null)
{
	clear Installed_Asset;
	Installed_Asset:ui.add(Installed_Assets[Customer == input.Customer].ID.getAll());
	if(input.Installed_Asset != null)
	{
		Installed_Asset:ui.add(input.Installed_Asset);
	}
}
```

> If `ui.add` gives an error on your version of Zoho, try the built-in way instead: click the lookup field → **Properties** → **Filter lookup records** → set criteria. Some versions let you pick another form field as the value.

## Step 14: Validation: stock check, technician check, closing rules (Challenges 2, 3, 5)

This runs **every time someone clicks Submit**. If a rule is broken, the save is blocked.

- Form: **Service Tickets** | Record event: **Created or Edited** | Form event: **Validations on form submission**
- Name: `Ticket Validation`

```deluge
// ---------- A. Technician must be qualified (server-side safety) ----------
if(input.Job_Status != "Open" && input.Assigned_Technician == null)
{
	alert "Please assign a technician before changing the status from Open.";
	cancel submit;
}
if(input.Assigned_Technician != null)
{
	tech = Technicians[ID == input.Assigned_Technician];
	cust = Customers[ID == input.Customer];
	asset = Installed_Assets[ID == input.Installed_Asset];
	if(tech.Assigned_Zone != cust.Zone)
	{
		alert "This technician works in " + tech.Assigned_Zone + ", but the customer is in " + cust.Zone + ".";
		cancel submit;
	}
	if(!tech.Skills.contains(asset.Asset_Type))
	{
		alert "This technician is not skilled for " + asset.Asset_Type + ".";
		cancel submit;
	}
}
// ---------- B. Parts stock check (no negative inventory) ----------
asset = Installed_Assets[ID == input.Installed_Asset];
qtyByPart = Map();
for each row in input.Parts_Used
{
	if(row.Part != null)
	{
		if(row.Quantity_Used == null || row.Quantity_Used <= 0)
		{
			alert "Quantity Used must be more than 0 for every part.";
			cancel submit;
		}
		part = Spare_Parts_Inventory[ID == row.Part];
		if(part.Compatible_Asset_Type != asset.Asset_Type)
		{
			alert part.Part_Name + " does not fit a " + asset.Asset_Type + ".";
			cancel submit;
		}
		// add up the same part used in more than one row
		key = row.Part.toString();
		already = ifnull(qtyByPart.get(key),0);
		total = already + row.Quantity_Used;
		qtyByPart.put(key,total);
		if(total > part.Stock_on_Hand)
		{
			alert "Not enough stock for " + part.Part_Name + ". In stock: " + part.Stock_on_Hand + ", you entered: " + total + ".";
			cancel submit;
		}
	}
}
// ---------- C. Closing rules (anti-fraud) ----------
if(input.Job_Status == "Closed")
{
	if(input.Labor_Hours == null || input.Labor_Hours <= 0)
	{
		alert "Cannot close: Labor Hours must be more than 0.";
		cancel submit;
	}
	if(input.Proof_of_Work_Photo == null || input.Proof_of_Work_Photo == "")
	{
		alert "Cannot close: please upload a Proof-of-Work Photo.";
		cancel submit;
	}
	if(input.Customer_Digital_Signature == null || input.Customer_Digital_Signature == "")
	{
		alert "Cannot close: please capture the Customer's Digital Signature.";
		cancel submit;
	}
}
```

## Step 15: Lock closed tickets

Without this, someone could edit a closed ticket and stock would be deducted twice, or two invoices would be made.

- Form: **Service Tickets** | Record event: **Edited** | Form event: **Validations on form submission**
- Name: `Lock Closed Tickets`

```deluge
oldRecord = Service_Tickets[ID == input.ID];
if(oldRecord.Job_Status == "Closed")
{
	alert "This ticket is already Closed and cannot be changed.";
	cancel submit;
}
```

## Step 16: SLA deadline + repeat-failure check (Challenges 1 and 6)

- Form: **Service Tickets** | Record event: **Created** | Form event: **Successful form submission**
- Name: `SLA and Repeat Failure`

> Replace `ops.head@yourmail.com` with a real email you can check (your own email is fine for testing).

```deluge
// ---------- SLA deadline ----------
cust = Customers[ID == input.Customer];
slaHours = 24;
if(input.Issue_Priority == "Critical")
{
	if(cust.Tier == "Platinum")
	{
		slaHours = 4;
	}
	else if(cust.Tier == "Gold")
	{
		slaHours = 8;
	}
}
input.SLA_Deadline = input.Reported_Timestamp.addHour(slaHours);
// ---------- Repeat failure (same machine closed in last 15 days) ----------
cutoff = zoho.currenttime.subDay(15);
oldTickets = Service_Tickets[Installed_Asset == input.Installed_Asset && Job_Status == "Closed" && Closed_Timestamp >= cutoff];
if(oldTickets.count() > 0)
{
	input.Repeat_Failure = true;
	// mark the old ticket(s) as "fix did not last" (used for FTFR %)
	for each old in oldTickets
	{
		old.Fix_Failed = true;
	}
	asset = Installed_Assets[ID == input.Installed_Asset];
	sendmail
	[
		from :zoho.adminuserid
		to :"ops.head@yourmail.com"
		subject :"Repeat Failure: " + asset.Serial_Number
		message :"A new ticket " + input.Ticket_ID + " was raised for machine " + asset.Serial_Number + " (" + cust.Company_Name + "), which was repaired and closed in the last 15 days. Please review."
	]
}
```

## Step 17: On closing: stock deduction, reorder alert, auto invoice (Challenges 3 and 4)

- Form: **Service Tickets** | Record event: **Created or Edited** | Form event: **Successful form submission**
- **Condition:** click "Set criteria" (or "Specific records") → `Job Status` **is** `Closed`
- Name: `Close Ticket - Stock and Invoice`

> Replace `warehouse@yourmail.com` with a real email.

```deluge
input.Closed_Timestamp = zoho.currenttime;
asset = Installed_Assets[ID == input.Installed_Asset];
ticketDate = input.Reported_Timestamp.toDate();
// ---------- 1. Work out which contract applies ----------
if(ticketDate <= asset.Warranty_Expiry_Date)
{
	contract = "Warranty";
}
else if(asset.AMC_Status == "Active")
{
	contract = "AMC";
}
else
{
	contract = "Out-of-Contract";
}
// ---------- 2. Parts: deduct stock + add up prices ----------
partsFullPrice = 0.0;
partsCost = 0.0;
for each row in input.Parts_Used
{
	if(row.Part != null)
	{
		part = Spare_Parts_Inventory[ID == row.Part];
		partsFullPrice = partsFullPrice + (row.Quantity_Used * part.Unit_Selling_Price);
		partsCost = partsCost + (row.Quantity_Used * part.Unit_Cost_Price);
		// deduct stock
		part.Stock_on_Hand = part.Stock_on_Hand - row.Quantity_Used;
		// reorder alert
		if(part.Stock_on_Hand < part.Reorder_Level)
		{
			sendmail
			[
				from :zoho.adminuserid
				to :"warehouse@yourmail.com"
				subject :"Reorder Alert: " + part.Part_SKU
				message :part.Part_Name + " (" + part.Part_SKU + ") is low. Stock on hand: " + part.Stock_on_Hand + ". Reorder level: " + part.Reorder_Level + "."
			]
		}
	}
}
// ---------- 3. Pricing rules ----------
hours = ifnull(input.Labor_Hours,0);
if(contract == "Warranty")
{
	partsTotal = 0.0;
	laborTotal = 0.0;
	callout = 0.0;
	discount = partsFullPrice + (hours * 800) + 1500;
}
else if(contract == "AMC")
{
	partsTotal = partsFullPrice * 0.8;
	laborTotal = 0.0;
	callout = 0.0;
	discount = partsFullPrice * 0.2 + (hours * 800) + 1500;
}
else
{
	partsTotal = partsFullPrice;
	laborTotal = hours * 800;
	callout = 1500.0;
	discount = 0.0;
}
finalAmount = partsTotal + laborTotal + callout;
// ---------- 4. Create the invoice ----------
newInvoice = insert into Invoices
[
	Added_User = zoho.loginuser
	Service_Ticket = input.ID
	Customer = input.Customer
	Contract_Applied = contract
	Parts_Total = partsTotal
	Parts_Cost = partsCost
	Parts_Margin = partsTotal - partsCost
	Labor_Total = laborTotal
	Callout_Fee = callout
	Discount = discount
	Final_Payable_Amount = finalAmount
];
```

> **What "Discount" means here:** it shows how much money the customer saved because of their warranty or AMC (the "Warranty Adjustment"). Final Payable = Parts Total + Labor Total + Callout Fee.

## Step 18: Hourly SLA escalation (Challenge 1, part 2)

1. **Workflow** → **Schedules** → **+ Create Workflow** (or "Custom Schedule").
2. Name: `Hourly SLA Check`. Start date-time: now. **Frequency: Hourly** (every 1 hour).
3. Add a **Deluge Script** action:

> Put real emails for each zone manager. For testing, use your own email for all four.

```deluge
zoneManagers = Map();
zoneManagers.put("NCR","ncr.manager@yourmail.com");
zoneManagers.put("Dehradun","ddn.manager@yourmail.com");
zoneManagers.put("Chandigarh","chd.manager@yourmail.com");
zoneManagers.put("Jaipur","jpr.manager@yourmail.com");
oneHourLater = zoho.currenttime.addHour(1);
riskyTickets = Service_Tickets[Job_Status != "Closed" && SLA_Deadline <= oneHourLater && SLA_At_Risk == false];
for each t in riskyTickets
{
	t.SLA_At_Risk = true;
	cust = Customers[ID == t.Customer];
	managerEmail = zoneManagers.get(cust.Zone);
	sendmail
	[
		from :zoho.adminuserid
		to :managerEmail
		subject :"SLA Alert: Ticket " + t.Ticket_ID + " (" + cust.Company_Name + ")"
		message :"Ticket " + t.Ticket_ID + " is within 1 hour of its SLA deadline (" + t.SLA_Deadline + "), or has already passed it. Current status: " + t.Job_Status + "."
	]
}
```

**Make the record red on the report:**
1. Open the **All Service Tickets** report in Edit mode.
2. Find **Conditional Formatting** (in the report's settings/properties).
3. Add a rule: **SLA At Risk is true** → background colour **red** (or red text). Save.

---

# PHASE 4: Security (RBAC) and mobile view

## Step 19: Make the special reports

In Edit mode, create these reports (**Create** → **Report** → **List Report**):

| Report name | Based on form | Filter |
|---|---|---|
| My Tickets | Service Tickets | `Assigned Technician → Email` **equals** `zoho.loginuserid` (the logged-in user's email) |
| Closed Tickets | Service Tickets | Job Status = Closed |
| Low Stock Parts | Spare Parts Inventory | Below Reorder = Yes |

To set a filter: open the report → **Properties / Settings** → **Filter** → **Set criteria**. For "My Tickets", pick the Assigned Technician's **Email** field and choose the **Login User Email** (zoho.loginuserid) option as the value.

## Step 20: Create the three permission sets

1. Click the **Settings** (gear icon) → **Users and Control** → **Permissions** (also called Profiles / Permission Sets).
2. Click **+ New** for each:

**Dispatcher / Operations Manager**
- Service Tickets, Customers, Installed Assets, Technicians: View, Add, Edit (Delete only if you want).
- All Service Tickets report + SLA dashboard: access.
- Invoices: View only (no Edit).

**Field Technician**
- Only the **My Tickets** report (not All Service Tickets).
- Service Tickets form: **Edit allowed, Add optional, Delete OFF**.
- No access to Customers, Invoices, Spare Parts reports.
- Field permissions on Service Tickets: make **Customer, Installed Asset, Issue Priority, Assigned Technician** read-only for this role.
- (If the Part lookup shows empty for technicians, give them **View** access on the Spare Parts report, with no edit.)

**Finance Manager**
- **Closed Tickets** report: View only.
- Invoices form + report: full access.
- Revenue/Margin chart reports (built in Phase 5): access.

## Step 21: Add users

1. **Settings** → **Users** → **Add User**. Enter the email and pick the permission set.
2. For a technician, use the **same email** you saved in the Technicians form. That is how "My Tickets" knows which tickets to show.
3. If your plan limits users, add one user per role just for testing.

## Step 22: Mobile view for technicians

1. In Edit mode, at the top switch the device preview to **Phone** (mobile icon).
2. Open the **My Tickets** report → **Layout / Quick View**.
3. Show only: **Ticket ID, Customer, Installed Asset, Issue Priority, SLA Deadline, Job Status**.
4. Add record actions (buttons) like **Edit**, so the technician can quickly update status, add parts, upload a photo and get the signature on the phone.
5. Test it in the **Zoho Creator mobile app** if you can.

---

# PHASE 5: Executive dashboard (Creator Page)

## Step 23: Make the chart and the reports first

1. **Workload chart:** **Create** → **Report** → **Chart** (Pivot Chart) on **Service Tickets**.
   - X-axis: **Assigned Technician**
   - Y-axis: **Count of records**
   - Group/stack by: **Job Status** (so you see active vs closed jobs)
   - Type: **Bar**. Name it `Technician Workload`.
2. **Low Stock Parts** report: already made in Step 19.

## Step 24: Create the page

1. **Create** → **Page** → **From Scratch**. Name it **Operations & Finance Command Center**.
2. Drag a **Snippet** → **HTML Snippet** to the top of the page and paste this (it calculates the 3 KPI numbers):

```html
<%{
	closedList = Service_Tickets[Job_Status == "Closed"];
	totalClosed = 0;
	onTime = 0;
	firstFix = 0;
	for each t in closedList
	{
		totalClosed = totalClosed + 1;
		if(t.Closed_Timestamp != null && t.SLA_Deadline != null && t.Closed_Timestamp <= t.SLA_Deadline)
		{
			onTime = onTime + 1;
		}
		if(t.Fix_Failed == false)
		{
			firstFix = firstFix + 1;
		}
	}
	slaPct = 0;
	ftfrPct = 0;
	if(totalClosed > 0)
	{
		slaPct = (onTime * 100.0 / totalClosed).round(1);
		ftfrPct = (firstFix * 100.0 / totalClosed).round(1);
	}
	margin = 0.0;
	for each inv in Invoices[ID != 0]
	{
		margin = margin + ifnull(inv.Parts_Margin,0);
	}
	%>
<div style="display:flex; gap:16px; font-family:Arial, sans-serif;">
  <div style="flex:1; padding:20px; border-radius:10px; background:#e8f5e9;">
    <div style="font-size:14px; color:#555;">SLA Compliance Rate</div>
    <div style="font-size:34px; font-weight:bold;"><%=slaPct%>%</div>
    <div style="font-size:12px; color:#777;"><%=onTime%> of <%=totalClosed%> closed on time</div>
  </div>
  <div style="flex:1; padding:20px; border-radius:10px; background:#e3f2fd;">
    <div style="font-size:14px; color:#555;">First-Time Fix Rate</div>
    <div style="font-size:34px; font-weight:bold;"><%=ftfrPct%>%</div>
    <div style="font-size:12px; color:#777;">No repeat failure within 15 days</div>
  </div>
  <div style="flex:1; padding:20px; border-radius:10px; background:#fff3e0;">
    <div style="font-size:14px; color:#555;">Parts Gross Margin</div>
    <div style="font-size:34px; font-weight:bold;">₹<%=margin%></div>
    <div style="font-size:12px; color:#777;">Billed parts minus cost</div>
  </div>
</div>
<%}%>
```

3. Below it, drag in a **Report** component → choose **Technician Workload** (the bar chart).
4. Below that, drag in another **Report** component → choose **Low Stock Parts**. Give it the title **Inventory Alert Panel**.
5. Optional: add the **All Service Tickets** report (with the red SLA-at-risk rows) for the dispatcher.
6. Save. Give Dispatcher and Finance permission to this page in Step 20.

---

# PHASE 6: Testing (do every test and take screenshots)

Your data already includes good test cases. Today's date is used for warranty checks.

| Machine | Customer | Why it's useful |
|---|---|---|
| VG-SOL-3001 | Himalayan Heritage Resort | **Under warranty** (till 2027-11-20) |
| VG-UPS-1002 | Apex Multi-Specialty Hospital | Warranty over, **AMC Active** |
| VG-SOL-3003 | Rajputana Textiles Ltd | Warranty over, AMC Expired → **Out-of-Contract** |
| VG-EV-2004 | Pink City Grand Hotel (Jaipur) | EV Charger, for the dispatch test |

### Test 1: Dispatch filter
1. New ticket → Customer **Pink City Grand Hotel** → Asset **VG-EV-2004**.
2. Open the technician list. ✅ Only **Devendra Singh** (Jaipur, EV, Available) should appear. **Vikram Rawat** (Dehradun, UPS) must NOT appear.
3. Bonus: Customer **Apex Multi-Specialty Hospital** + VG-UPS-1001 → you should see **Rohan Sharma**, but NOT **Priya Nair** (she is On-Job).

### Test 2: Stock block
1. Ticket for VG-UPS-1002. In Parts Used, add **SP-UPS-01 (IGBT Power Module)** with quantity **5** (stock is 3).
2. Submit. ✅ You should see "Not enough stock…" and the ticket is not saved.

### Test 3: Closing rules
1. Open any ticket, set Job Status = **Closed** but leave Labor Hours empty, or leave out the photo or signature.
2. ✅ Saving is blocked with a clear message.

### Test 4: Billing (expected numbers)

| Ticket | Parts used | Labor hrs | Expected invoice |
|---|---|---|---|
| Himalayan, VG-SOL-3001 (Warranty) | 1 × SP-INV-01 (₹6,500) | 2 | Parts 0, Labor 0, Callout 0, **Final ₹0** |
| Apex, VG-UPS-1002 (AMC) | 1 × SP-UPS-02 (₹3,000) | 3 | Parts ₹2,400, Labor 0, Callout 0, **Final ₹2,400** |
| Rajputana, VG-SOL-3003 (Out-of-Contract) | 1 × SP-INV-03 (₹1,100) | 2 | Parts ₹1,100, Labor ₹1,600, Callout ₹1,500, **Final ₹4,200** |

For each: assign the technician → add parts → add hours, photo and signature → set **Closed** → Submit.
✅ Check the **Invoices** report for the 3 invoices.
✅ Check stock went down: SP-INV-01 12→11, SP-UPS-02 10→9, SP-INV-03 18→17.
✅ Try a part that is already low (e.g. SP-INV-02: stock 4, reorder 5) on a closed ticket → you should get the **Reorder Alert** email.

### Test 5: Repeat failure
1. Create a **new** ticket for **VG-SOL-3003** (you closed it in Test 4).
2. ✅ After saving, **Repeat Failure** is ticked and the Operations Head gets an email.
3. ✅ The dashboard FTFR % goes down.

### Test 6: SLA calculation (extra marks)
- Apex (Platinum) + Critical → SLA = reported time **+ 4 hours**
- Chandigarh Tech Park (Gold) + Critical → **+ 8 hours**
- Rajputana (Standard) + Critical → **+ 24 hours**
- Any customer + Normal → **+ 24 hours**

To test the hourly escalation quickly: create a Platinum + Critical ticket, then open **Workflow → Schedules → Hourly SLA Check** and click **Execute now / Run** (if your version has it). Or wait for the next hour. The row should turn red and the zone manager email should arrive.

---

## Common problems and fixes

| Problem | Fix |
|---|---|
| Script error "Variable X not defined" or "field not found" | A Field Name is different. Click the field in the form builder and copy its exact Field Name. |
| Lookup list is empty | Check the Field Name in the `ui.add` code. Also check the "User input" workflow is on the right field. |
| Emails are not arriving | Check the spam folder. Use your own email. Free plans may limit emails. |
| Import puts the Customer lookup blank | The CSV company name must match exactly (spaces and capitals) the Company Name in Customers. |
| Invoice created twice | Make sure Step 15 (Lock Closed Tickets) is saved and switched ON. |
| Percentages show 0 | You have no Closed tickets yet. Do Test 4 first. |
