---
description: >-
  Invite a Maintenance Auditor with an access expiry, and what that
  read-only login can open.
modules: [maintenance]
---

# Auditor access

A **Maintenance Auditor** is a standing invited login for someone who needs to read maintenance records and cannot change them. Access has an expiry date.

***

## Invite an auditor

An account administrator invites them with the usual staff form.

1. Add the person and assign the **Maintenance Auditor** role
2. Set **Auditor access expiry**. The date is required
3. Save. The expiry is shown on the staff list under **Auditor access**

Access stays valid through that date. From the day after, it is refused, including a session that is still open.

The role is read-only. It has **Maintenance - View Records** and aircraft view. It does not include sign-off, maintenance set-up, or **Fleet Hours**.

The **Maintenance Auditor** role inherits Maintenance only, through the expiry date. **Allow** or **Hide** on the staff form **Modules** list still applies. See [Module access for each staff member](../settings/staff-module-access.md).

***

## What the auditor sees

The auditor can read maintenance records for every aircraft in the operator. Fleet-list scoping does not apply to them.

They can open the read-only Maintenance pages that follow from **Maintenance - View Records**: **Overview**, **Run Out Report**, **Defects**, **Tech Log**, **MEL / CDL**, **Hours & Log Book** and **Record History**. They can export **Record History**. Each export is written to the audit trail.

They cannot sign off, defer or rectify a defect, edit an item, update a baseline, book an aircraft out, or record a release. Buttons that change records are not available to them. **Schedule templates** is not on their menu.

They do not see **Fleet Hours**.

A group view, where one login covers more than one operator, is separate. A group administrator who is not an auditor sees an **Operator** column on **Maintenance → Aircraft**, and edits stay with each aircraft's own operator. See [Maintenance aircraft](aircraft.md).

***

See also [Record history and the transfer pack](record-history.md), [Permissions](../settings/permissions.md) and [Module access for each staff member](../settings/staff-module-access.md).
