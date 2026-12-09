---
description: >-
  The Maintenance area: its own menu and home page, the Operations |
  Maintenance switcher, who lands where, and the maintenance permissions.
modules: [maintenance]
---

# Maintenance area

When your operator has the [Maintenance Tracker](maintenance-tracker.md), everything for looking after your aircraft lives in its own **Maintenance area**. It uses the same login and the same pages as before. Only the menu around them changes.

{% hint style="info" %}
The Maintenance area appears only when the Maintenance Tracker is on for your operator. Without it, the menu is unchanged and **Fleet Hours** stays where it was.
{% endhint %}

***

## Switch between Operations and Maintenance

If you use both sides of AeroQuote (for example quotes and bookings as well as maintenance), the top of the menu shows a switcher:

**Operations | Maintenance**

* Click **Maintenance** to open the Maintenance area. You go back to the last maintenance page you had open, or to the **Maintenance home** page the first time.
* Click **Operations** to go back to the last operations page you had open, or to the Home dashboard.

The switcher remembers your last page on each side until you sign out.

## Maintenance home

**Maintenance home** lists the maintenance sections you can open, such as **Overview**, **Run Out Report**, **Aircraft**, **Defects**, **Tech Log**, **MEL / CDL**, **Hours & Log Book**, **Daily Logs**, **Trend**, **Schedule templates**, **Record History** and **Fleet Hours**. You only see the sections your role allows.

Links in emails, PDFs and the Crew app still open the same pages as before.

## Who lands where after signing in

| User | After signing in |
| ---- | ---------------- |
| Uses operations and maintenance | Home dashboard, with the switcher at the top of the menu |
| Maintenance only (for example a Maintenance Viewer, Engineer or Manager with no quotes, bookings or contacts access) | **Maintenance home** |
| Maintenance Auditor | Maintenance **Overview**, as before |
| Crew and staff without maintenance access | Unchanged. They do not see the switcher |

## Maintenance permissions

These permissions are set on roles in **Settings → Permissions**. Each one is separate, so you can give technicians, certifying engineers and supervisors only what they need.

| Permission | What it allows |
| ---------- | -------------- |
| Maintenance - View | Open the maintenance pages read-only |
| Maintenance - View Records | Record History and exports |
| Maintenance - Sign Off | Certify work: sign off items, defects and releases |
| Maintenance - Manage | Maintenance set-up and corrections |
| Maintenance - Record Own Time | Clock on and off jobs and enter your own time. Does not allow certifying or approving |
| Maintenance - Work Job Cards | Record findings and action taken, and mark work done (not certified) |
| Maintenance - Approve Time | Approve or reject other people's time. Nobody can approve their own time |
| Maintenance - Manage Work Orders | Customers, work orders, job cards, templates and labour rates |

{% hint style="warning" %}
**Record Own Time**, **Work Job Cards**, **Approve Time** and **Manage Work Orders** are for the maintenance shop, which is not switched on yet. They are not given to any role automatically. Until the shop is on, someone with only these permissions sees the Maintenance home page and a note that shop tools will appear there.
{% endhint %}

People with **Sign Off** can also record their own time and work job cards. People with **Manage** can do everything in the table except approve their own time.

Crew use maintenance features in the AeroQuote Crew app. **Daily Log - Use** turns on the daily log, and **Aircraft - Maintenance Totals** lets crew record hours. Crew can raise defects on aircraft they are rostered on. None of these open the Maintenance area on the web.

## Maintenance shop settings

When the maintenance shop is switched on for your company, a **Shop settings** link appears in the Maintenance area menu and on the Maintenance home page. Only people with **Maintenance - Manage** can change these settings. Everyone else who can open the Maintenance area can view them.

| Setting | What it does |
| ------- | ------------ |
| Work order prefix | Letters, numbers and dashes, up to 10 characters (for example `WO`). It is saved in capitals and starts each work order number |
| Next work order number | The number the next work order will use |
| Clock on/off | Lets technicians clock on and off jobs |
| Stale clock warning (hours) | How long someone can stay clocked on before they are flagged for review |

{% hint style="info" %}
The maintenance shop is not switched on for any company yet. Until it is, the Shop settings page is not available.
{% endhint %}

## Shop customers

When the maintenance shop is on, **Customers** appears in the Maintenance area menu. Each shop customer is linked to one of your companies, so billing and contacts stay in one place:

- **From an existing company**: choose the company and the customer takes its name.
- **New company**: leave Company as "New company" and enter the name. AeroQuote creates the company for you at the same time.

Each company can be a shop customer only once. Editing a shop customer never changes the company record.

On a customer you can tick the **maintenance-only aircraft** they own. When you add a maintenance-only aircraft under **Maintenance → Aircraft**, you can also pick its shop customer, and the aircraft list shows a **Customer** column.

Anyone who can open the maintenance shop can view customers. Adding and editing them needs **Maintenance - Manage Work Orders** or **Maintenance - Manage**. Maintenance Auditors stay read-only.

## Work orders and the job board

When the maintenance shop is on, **Work orders** appears in the Maintenance area menu.

- **Job board**: one column per status (Draft, Open, In progress, Awaiting parts, QA). Filter by customer or aircraft. Switch to **List** to see closed and cancelled work orders too.
- **New work order**: choose the customer, the aircraft (or none for a component or bench job), the type and a title. You can also add the customer's PO or authorisation, planned start and promised dates, and an estimate total.
- **Numbers** come from **Shop settings**: your prefix and the next number, for example `WO-0001`. A number is never used twice.
- **Status**: open a work order and use the **Move to** buttons. Cancelling needs a reason. Every change is recorded in the work order's **Activity** list.

Generic aircraft (no registration) cannot have work orders.

Anyone who can open the maintenance shop can view work orders. Creating them and changing their status needs **Maintenance - Manage Work Orders** or **Maintenance - Manage**.

### Intake and release readings

On a work order for an aircraft, **Aircraft readings** records the aircraft's time in service, landings and cycles when it arrives (**Intake**) and when it leaves (**Release**).

- The form is filled in from the aircraft's **confirmed** totals. If you change any value, enter a reason.
- Each reading shows the difference against the aircraft's current totals.
- If the aircraft has sectors whose hours are not yet confirmed, an amber warning shows them. Readings use confirmed totals only.
- Record the intake before the release. You can correct a reading until the work order is closed or cancelled.

Readings are kept on the work order only. They never change the aircraft's hours, landings or cycles. To update those, use the aircraft's maintenance baseline as usual.

### Job cards

Each work order has **Job cards**, one for each piece of work.

- **Add job card**: choose a manual job card, one of the aircraft's **due items** or an **open defect**. The title and ATA chapter fill in from the due item or defect, and you can change them. You can also set estimated hours and mark the card as needing an independent inspection.
- Use the arrows to put job cards in order.
- Open a job card to record **Findings** and **Action taken**, **Start** it, and **Mark work done**. You can also add **photos and documents** (JPEG, PNG, HEIC or PDF) on work orders for an aircraft.

{% hint style="info" %}
**Mark work done** records who did the work and when. It is **not** a certification, and it does not sign off the due item or rectify the defect. Certification comes with maintenance sign-off later.
{% endhint %}

Recording findings and marking work done needs **Maintenance - Work Job Cards**, **Sign Off** or **Manage**. Adding, editing, ordering, cancelling and reopening job cards needs **Maintenance - Manage Work Orders** or **Manage**. Nothing on a closed or cancelled work order can be changed.

### Job card templates

**Job card templates** in the Maintenance area menu keep the job cards you use often. Each template has a title, ATA chapter, instructions, estimated hours and an independent-inspection flag.

When you add a job card to a work order, choose a **Template**. It fills in anything you leave blank, and anything you type wins. Retire templates you no longer use: they are hidden from the template list but kept on job cards already made from them.

Anyone who can open the maintenance shop can view templates. Adding, editing and retiring them needs **Maintenance - Manage Work Orders** or **Manage**.

### Clock on and off

**Clock on / off** in the Maintenance area menu records time against work orders. It is designed for a phone or a hangar tablet.

- Choose a **Work order** and, if you like, a **Job card**, then tap **Clock on**. The time comes from AeroQuote, not from your device.
- You can only be clocked on to one job at a time. To move to another job, choose it and tap **Switch job**. This clocks you off the current job and on to the new one. Tapping twice does not open a second clock.
- Tap **Clock off** when you finish. **Today** lists your entries and their times.
- You can only clock on to work orders that are open, in progress, awaiting parts or in QA.

Supervisors with **Maintenance - Approve Time** also see **Who is clocked on**. Clocks left open longer than the **stale clock** hours in Shop settings are highlighted. They are never closed automatically, so ask the person to clock off.

Time recorded here waits for approval. Clocking on and off needs **Maintenance - Record Own Time**, **Sign Off** or **Manage**, and **Clock on and off** must be turned on in Shop settings.

### Timesheets and approving time

**My timesheet** shows your time for the week, including clocked time and time you enter yourself. Use the arrows to move between weeks.

- **Add time**: choose a work order and, if you like, a job card. Leave the job card blank for time on the work order as a whole. Enter the date and either a start and end time or the hours worked. You cannot enter time for a future date, and one entry can be at most 24 hours.
- **Edit** or **Void** your own time until it is approved. Voiding needs a reason. If a supervisor rejects your time, you see their reason; edit the entry and it goes back for approval.
- Approved time cannot be changed. Choose **Correct** and give a reason. The approved entry is voided and the corrected entry goes back for approval.

**Approve time** lists all time waiting for approval, both clocked and entered. You can approve one entry, tick several and choose **Approve selected**, or **Reject** an entry with a reason. Nobody can approve their own time, even with **Maintenance - Manage**. Your own entries are shown but must be approved by someone else. The top of the page shows each person's approved and pending hours for the week, and each work order shows its approved and pending hours.

**Labour rates** holds your hourly rates, such as LAME or Apprentice. Each rate has an **effective from** date. To change a rate, add it again with the same name and a new date. Under **Grades**, choose the rate for each person. When time is approved, the person's rate on the date of the work is saved with it, so later rate changes do not alter approved time.

Approved time is for your shop records. It never changes aircraft hours.

My timesheet needs **Maintenance - Record Own Time**, **Sign Off** or **Manage**. Approve time needs **Maintenance - Approve Time** or **Manage**. Labour rates needs **Maintenance - Manage Work Orders** or **Manage**.

### Work packs and job cards

On a work order, **Issue work pack (PDF)** prints the work pack for the hangar. It includes:

- the work order, customer, customer reference or PO, and dates
- the aircraft registration, type and serial number
- the intake reading
- every job card in order, with findings, a box for the action taken, and boxes to hand-sign and stamp. Job cards that need an independent inspection also get an **Inspected by** row
- the aircraft's due items and its open or deferred defects, with the MEL or CDL item and rectify-by date
- approved hours for each person

On a job card, **Print job card** prints that card on its own.

Each print is an **issue** with a number (issue 1, 2 and so on). AeroQuote keeps exactly what was printed, so **Re-print** on the work order always gives the same document as the original issue, even if the work order has changed since. To print the current state, issue a new work pack. The footer shows the issue number, who issued it and when, and a fingerprint that identifies that exact document.

Issuing a work pack needs **Maintenance - Manage Work Orders** or **Manage**. Printing a job card also works with **Maintenance - Work Job Cards** or **Sign Off**. Anyone who can open the maintenance shop can re-print an earlier issue. Cancelled work orders and job cards cannot be printed. Every issue and re-print is recorded in the history.
