---
description: >-
  Raise a defect, defer it against the MEL or CDL, rectify it and close it.
  Each signed action uses your AeroQuote password.
modules: [maintenance]
---

# Defects and MEL / CDL

**Maintenance → Defects** is the defect list for one aircraft. **Maintenance → MEL / CDL** is the library those deferrals use.

Crew report a defect in the Crew app with **Report defect**. The app does not call that a PIREP. On the web, that report is stored as a **PIREP**. Maintenance raises a **MAREP** on the web, or enters a PIREP on behalf of crew. Defer, rectify and close are signed with your password, on the web. See [Report defect](../mobile-app/maintenance.md#report-defect).

{% hint style="warning" %}
Defects must also be endorsed on the paper maintenance release.
{% endhint %}

A defect entered in the app, including one raised from a [crew tech log entry](crew-tech-log-entries.md), is an operational copy. The paper endorsement is still required.

***

## Raise a defect

1. Open **Maintenance → Defects** and choose the aircraft
2. Click **Raise defect**
3. Choose the **Type**: **MAREP (maintenance)** or **PIREP (crew report, entered for crew)**
4. Enter **ATA chapter** if you use one, the **Phase**, and the **Description**
5. Click **Raise defect**

The defect is numbered on that aircraft. While it is open and not yet acknowledged, the person who raised it can still edit it. After **Acknowledge**, they cannot.

Filters along the top are **Open & deferred**, **Open**, **Deferred**, **Rectified**, **Closed** and **All**. **Open & deferred** is the list that still needs action. An overdue deferral is badged **Overdue**. **Maintenance → Overview** links straight to open defects and overdue deferrals.

Open a row to see when it was found, the phase, the ATA chapter, whether the reporter marked it as affecting airworthiness, and any suggested MEL item.

***

## Acknowledge, defer, rectify, close

These actions need **Maintenance - Sign Off**, except **Acknowledge**, which records that maintenance has seen the defect.

| Action | When you use it | What you enter |
| ------ | --------------- | -------------- |
| **Acknowledge** | The defect is open and not yet acknowledged | Nothing further. The button is on the defect |
| **Defer** | The aircraft can fly with the defect deferred | An **MEL / CDL item**, or **Other reference (free text)** with a **Deferral reference** and an optional **Rectify by** date. Then **Your AeroQuote password** |
| **Rectify** | The work is done | **Rectification action taken**, an optional **Work order / reference**, and **Your AeroQuote password** |
| **Close** | The defect is finished, or it should not stay open | A **Reason**, a note, and **Your AeroQuote password** |

Click **Sign and defer**, **Sign and rectify** or **Sign and close**.

Close reasons are:

| Reason | Typical use |
| ------ | ----------- |
| **Rectification reviewed** | The rectification has been checked and the defect can close |
| **Duplicate** | The same defect was already raised |
| **Raised in error** | The defect should not have been raised |

A deferred or open defect can be closed as a duplicate or as raised in error. A rectified defect is closed as **Rectification reviewed**.

Five wrong passwords lock signing for 5 minutes.

Defects take notes and attachments. See [Attachments](record-history.md#attachments) for the file rules. A link to a file is private and expires after 10 minutes.

A defect is never deleted. Closing it keeps the history, including the signature.

***

## MEL / CDL library

**Maintenance → MEL / CDL** holds the items you defer against. Enter each item as it appears in your approved MEL. Editing or archiving an item does not change a deferral that already uses it. Adding and editing the library needs **Maintenance - Manage**.

1. Choose the aircraft and click **Add item**
2. Set **Applies to**: this registration only, or every aircraft of the type
3. Choose **List**: **MEL** or **CDL**
4. Enter the **Item number**, **Title** and **Category**
5. For a category A item, or a CDL, enter **Repair interval (calendar days)** when the document specifies days. **Other limit as written** is stored as text and is not calculated
6. Enter the **(O) Operational procedure**, the **(M) Maintenance procedure** and **Remarks or exceptions**
7. Enter a reason (for example the MEL revision) and save

Rectification intervals, in calendar days, excluding the day the defect was found and ending at 23:59 in the operator's local time:

| Category | Interval |
| -------- | -------- |
| **A** | As specified on the item |
| **B** | 3 days |
| **C** | 10 days |
| **D** | 120 days |

When you defer against a library item, the defect shows the category, the calculated **Rectify by** time, and the (O) and (M) text as it was at the time of the deferral.

**Edit** changes the library item. **Archive** takes it off the list you can defer against. Archiving asks for a reason. Existing deferrals keep the copy they were signed against.

***

See also [Tech Log](tech-log.md), [Crew tech log entries](crew-tech-log-entries.md), [Signing off](sign-off.md), [Record history](record-history.md) and [Maintenance in the Crew app](../mobile-app/maintenance.md).
