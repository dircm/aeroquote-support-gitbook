---
description: >-
  How the Maintenance Tracker is switched on, what each Maintenance menu
  page is for, and which role can see or change records.
modules: [maintenance]
---

# Maintenance (MRO)

The Maintenance Tracker is the maintenance record for your fleet: due items, defects, the tech log, hours and the log book. It is separate from [Maintenance Limits](../aircraft/maintenance-limits.md), which keeps each aircraft's running totals (TTIS, landings and engine cycles) and the simpler tracked items on the aircraft **Maintenance** tab.

{% hint style="info" %}
The Maintenance Tracker is switched on per operator by AeroQuote, and it is off until then. There is no switch for it on **Settings → Modules**. Contact [support@aeroquote.com](mailto:support@aeroquote.com) to turn it on.

**Aircraft Maintenance** (the running totals) should also be on. If it is off, the overview shows: *Aircraft hours capture is off for this operator, so flight hours, cycles and landings will not roll into the run out report.*
{% endhint %}

When the tracker is off, the **Maintenance** menu is hidden on the web. In the Crew app, **Due Items** and **Maintenance totals** stay hidden. **TTIS**, **landings** and **cycles** pills come from Aircraft Maintenance, so they still show when that feature is on, including **No maintenance baseline set** when there is no baseline. With both features off, the aircraft card has no maintenance content. The profile avatar and the **Aircraft** tab stay available.

***

## Open Maintenance

The **Maintenance** menu shows only the pages your role can open:

| Page | What you use it for |
| ---- | ------------------- |
| **Overview** | What needs attention today: defects, deferrals, release state, reviews, flights waiting for hours confirmation, and sectors waiting for a meter reading |
| **Run Out Report** | The live due list, program items, components and component meters |
| **Aircraft** | Charter aircraft and maintenance-only aircraft in one list |
| **Defects** | Raise, defer, rectify and close defects |
| **Tech Log** | Tech log pages, uplifts and acceptances from the Crew app, and **Record release** |
| **Tech log entries** | Crew tech log entries: start, submit, office close, discard, amend and PDF. See [Crew tech log entries](crew-tech-log-entries.md) |
| **Trend** | Trend charts, limits and alerts. See [Trend readings](trend-readings.md) |
| **MEL / CDL** | The aircraft's MEL and CDL library |
| **Hours & Log Book** | Reconcile hours and export the log book |
| **Schedule templates** | Build a schedule, publish it, and apply it to aircraft |
| **Record History** | The append-only record of changes, attachments and the transfer pack |
| **Fleet Hours** | Running TTIS, landings and cycles. This is the same fleet view as **Limits → Aircraft Maintenance** |

Choosing an aircraft on one Maintenance page keeps that aircraft when you open the next page in the same browser tab.

**Fleet Hours** appears when Aircraft Maintenance is on and your role can open Maintenance. A **Maintenance Auditor** does not see **Fleet Hours**.

***

## Who can do what

Aircraft edit on its own does not open the due list, defects, the tech log, hours or record history. It can open **Maintenance → Aircraft**, and it can edit maintenance fields on that operator's own aircraft. An account administrator assigns the maintenance permissions at **Settings → Permissions**.

| Permission | What it allows |
| ---------- | -------------- |
| **Maintenance - View** | Open the Maintenance section and read it |
| **Maintenance - View Records** | Open **Record History** and export it |
| **Maintenance - Sign Off** | Sign off program items, defects and releases |
| **Maintenance - Manage** | Set-up and corrections: program items, components, meters, the MEL, templates and hours-meter corrections |
| **Aircraft - Maintenance Totals** | Record a dated maintenance baseline, and record hours-meter readings |
| **Aircraft - Book Out** | Book an aircraft out of availability |

Three roles are set up for this work:

| Role | Can |
| ---- | --- |
| **Maintenance Viewer** | See Maintenance and the records. Cannot change them |
| **Maintenance Engineer** | Everything a viewer can do, plus sign off work, defects and releases, and record hours and baselines |
| **Maintenance Manager** | Everything an engineer can do, plus maintenance set-up |

**Maintenance Auditor** is a separate read-only login with an expiry date. See [Auditor access](auditor-access.md).

Roles that could already edit aircraft when these roles were added may also have **Maintenance - View** and **Maintenance - Manage**. If a button is missing, check the role at **Settings → Permissions**.

**Edit item** and **Void sign-off** on a program item use the aircraft edit permission, as well as being able to open Maintenance. Adding items, components and meters on the **Run Out Report** uses **Maintenance - Manage**.

Confirming flight hours is done on the web, in Flight Logs, and needs aircraft edit permission. It is not included on the maintenance roles above. See [Hours and the log book](hours-and-log-book.md).

{% hint style="warning" %}
Colours, due dates and release banners are advisory. A red item does not stop you assigning an aircraft. Airworthiness decisions stay with the operator and the people who certify the work.

A sign-off in AeroQuote records who told AeroQuote the work was done. It is not a certificate of release to service, and it is not an electronic maintenance certification.
{% endhint %}

***

## In the Crew app

Two switches are separate. Aircraft Maintenance shows the **TTIS**, **landings** and **cycles** pills. The Maintenance Tracker adds **Due Items** (a coloured dot and a count), **Report defect** and the tech log. **Maintenance totals** needs both switches on.

Crew who do not have aircraft edit, **Maintenance - View**, **Maintenance - View Records** or **Maintenance - Manage** see the aircraft they have been assigned. Everyone else sees the operator's whole fleet.

Sign-off, void, confirming hours, and defer, rectify and close stay on the web. A sign-off is not a certificate of release to service.

See [Maintenance in the Crew app](../mobile-app/maintenance.md), [Crew tech log entries](crew-tech-log-entries.md) and [Trend readings](trend-readings.md).

{% hint style="warning" %}
Defects must also be endorsed on the paper maintenance release.
{% endhint %}

***

## What's coming

Work orders, a labour clock, inventory, tool calibration, release documents, accounting links for maintenance work, and importing a schedule from another system are not in the tracker yet.

***

## Guides

* [Maintenance aircraft](aircraft.md) — charter and maintenance-only aircraft
* [Run Out Report](run-out-report.md) — due items, components and meters
* [Signing off](sign-off.md) — sign off an item, or void a sign-off
* [Hours and the log book](hours-and-log-book.md) — confirm hours, the hours meter, exports
* [Tech Log](tech-log.md) — pages from the Crew app, and **Record release**
* [Crew tech log entries](crew-tech-log-entries.md) — one aircraft, from **Start entry** to submit
* [Trend readings](trend-readings.md) — engine and operational readings, charts and alerts
* [Defects and MEL / CDL](defects-and-mel.md) — raise, defer, rectify and close
* [Schedule templates](schedule-templates.md) — publish a schedule and apply it
* [Record history and the transfer pack](record-history.md) — the audit trail, files and handover
* [Auditor access](auditor-access.md) — a read-only login with an expiry
* [Book out](book-out.md) — take an aircraft out of availability

See also [Maintenance Limits](../aircraft/maintenance-limits.md) for baselines, tenths and tracked items, and [Permissions](../settings/permissions.md) for the role names.
