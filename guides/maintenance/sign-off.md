---
description: >-
  How to sign off a program item, what the signature records, and how to
  void a sign-off that was entered in error.
modules: [maintenance]
---

# Signing off

Sign-off is done on the web, from the program item. It needs the **Maintenance - Sign Off** permission.

{% hint style="warning" %}
**Record sign-off** stores who told AeroQuote the work was done, and when. It is not a certificate of release to service, and it is not an electronic maintenance certification. The name and ARN you enter are the person who certified the work. Your AeroQuote login is the person who typed the record.
{% endhint %}

***

## Sign off an item

1. Open **Maintenance → Run Out Report** and click **View** on the item
2. Click **Sign off**
3. Enter the **Completed date** (today or earlier)
4. Check **Aircraft hours at completion**. It is filled with the current figure. Change it to the hours at the time the work was done. **Cycles at completion** and **Landings at completion** appear when the item has those limits
5. Enter **Signed off by (name)**. **ARN** is filled from your profile. Check it and change it if this sign-off is for someone else. **Licence type** is optional (for example LAME or B1)
6. Tick **I confirm this name and ARN are correct for this sign-off.** The name and ARN are stored on that sign-off. They do not change if the profile is updated later
7. Enter **Your AeroQuote password**
8. Add **Work order / reference** and **Notes** if you have them
9. Click **Record sign-off**

When your account tracks maintenance cost, the form also shows **Cost of this work (ex-GST)**. That amount is used for tracked maintenance on the aircraft profit and loss. It is not part of the signed record.

AeroQuote stores a tamper-evident signature (who, when, the method, and a fingerprint of what was signed). It does not store your password. In **Sign-off history** a new row shows **Signed with password**.

Five wrong passwords lock signing for 5 minutes. The form then says to try again in a few minutes. The lock covers every signature on the web that asks for **Your AeroQuote password**, including defects, releases and voids.

### How next due moves

* Every limit on the item rolls forward from the completion values you entered
* If the work was done inside the tolerance window (from due minus the minus tolerance, through due plus the plus tolerance), the next due is counted from the scheduled due point. Using tolerance does not shift the schedule
* If it was done outside that window, the next due is counted from the actual completion
* A one-off item becomes inactive once it is signed off

***

## Edit an item

**Edit item** is shown when you can edit that aircraft (aircraft edit permission). You also need to be able to open Maintenance.

1. On the item, click **Edit item**
2. Change the description, reference, notes, **Recurring**, **Active**, the component meter or the limits
3. Enter **Reason for this change**
4. Click **Save and recalculate**

Next due is recalculated from the last-done values. Sign-off history is kept. Untick **Active** to take the item off the Run Out Report without deleting it. An item needs at least one limit.

Adding a new item from the Run Out Report is separate, and needs **Maintenance - Manage**. See [Run Out Report](run-out-report.md).

***

## Void a sign-off

A sign-off cannot be deleted. If it was recorded in error, void it.

1. On the item, find the row in **Sign-off history**
2. Click **Void sign-off** (shown when you can edit the aircraft)
3. Enter **Reason (required)** and **Your AeroQuote password**
4. Click **Void and recalculate**

The row stays in the history, marked **Voided**, with the reason and who voided it. The item's due state goes back to what it was before that sign-off. The void is written to the audit trail.

***

## Item history

**Maintenance audit history** on the item page is an append-only list of item and sign-off changes. Each row has the action, the time, the person, and **Before** and **After** values. Rows cannot be edited or deleted.

For the whole aircraft, or the whole operator, use [Record history](record-history.md).

***

See also [Defects and MEL / CDL](defects-and-mel.md) for the same password on defect actions, and [Permissions](../settings/permissions.md).
