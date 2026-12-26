---
description: Control what your team members can access in AeroQuote.
---

# 🔐 Permissions

The Permissions page lets you manage user accounts and control what each team member can see and do in AeroQuote.

---

## Accessing Permissions

1. Go to **Settings** from the sidebar
2. Click **Permissions** (or navigate to Settings → Permissions)

---

## User List

The Permissions page shows all users with access to your AeroQuote account:

| Column | Description |
|--------|-------------|
| **Name** | User's full name |
| **Email** | Login email address |
| **Role** | Their permission level |
| **Status** | Active or inactive |
| **Last Login** | When they last accessed AeroQuote |

---

## Adding a New User

1. Click **Add User**
2. Enter the user's details:
   - **Name** — Full name
   - **Email** — Their login email (must be unique)
   - **Role** — Select their permission level
3. Click **Save**

The user receives an email invitation to set up their password.

---

## User Roles

AeroQuote uses role-based permissions:

| Role | Access Level |
|------|--------------|
| **Owner** | Full access to everything including billing |
| **Admin** | Full access except billing and account deletion |
| **Manager** | Create and manage quotes, bookings, and contacts |
| **User** | View and work with assigned items |
| **Read-only** | View only, no editing capabilities |

{% hint style="info" %}
Role names and permissions may vary based on your subscription plan. Contact support for custom role configurations.
{% endhint %}

The staff form only lets users grant or remove roles they are allowed to grant. Per-user module access is set on the same form. See [Module access for each staff member](staff-module-access.md).

---

## Page access

These pages now check the same permission the sidebar already uses:

| Page | Who can open it |
| --- | --- |
| **Aircraft** list | **Aircraft - View** (`aircraft.view`) |
| **Contacts** | **Contacts - View** (`contacts.view`) |
| **Flight Logs** | **Bookings - View**, **Bookings - View All**, or **Aircraft - View** |

A user without the matching permission is refused, including on a direct link.

---

## FTL - Manage

The **FTL - Manage** permission (`ftl.manage`) controls who can manage Fleet and Crew Limits: profiles, crew assignments, duty corrections, and reports. FTL has no separate view permission.

See [Flight Time Limits](../ftl/README.md).

---

## Staff rostering

When Staff rostering is enabled for your operator, these permissions apply. Each level is independent: **Rostering - Manage** and **Rostering - View** are granted separately.

| Permission | What it allows |
| --- | --- |
| **Rostering - View** | View the full published roster |
| **Rostering - Manage** | Edit roster drafts and publish or unpublish the roster |
| **Rostering - Approve leave** | Approve or decline leave requests |
| **Rostering - Settings** | Manage roster codes, leave types, staff groups, and roster settings |

Available when enabled for your operator. Contact AeroQuote support to enable it.

---

## Message Center

When Message Center is enabled for your operator, these permissions apply:

| Permission | What it allows |
| --- | --- |
| **Message Center - Ops** | Use Message Center operations: conversations, crew messaging, and related inbox work |
| **Message Center - Broadcast** | Send Message Center broadcasts to staff |

Available when enabled for your operator. Contact AeroQuote support to enable it.

---

## Editing User Permissions

1. Find the user in the list
2. Click **Edit**
3. Update their role or details
4. Click **Save**

---

## Deactivating a User

When someone leaves your organization:

1. Find their account
2. Click **Deactivate** (or toggle Status to Inactive)
3. Confirm the change

{% hint style="warning" %}
Deactivated users cannot log in but their activity history is preserved. Use this instead of deleting to maintain audit trails.
{% endhint %}

---

## Reactivating a User

To restore access:

1. Find the deactivated user
2. Click **Activate** (or toggle Status to Active)
3. They can log in again with their existing credentials

---

## Best Practices

{% hint style="success" %}
**Principle of least privilege** — Give users only the access they need to do their job.
{% endhint %}

- Review permissions quarterly
- Deactivate users immediately when they leave
- Use Admin role sparingly
- Keep at least two Owner accounts for redundancy

---

## Maintenance roles

Aircraft edit on its own does not open the due list, defects, the tech log, hours or record history. It can open **Maintenance → Aircraft**. Assign a maintenance permission, or one of the roles below, for the rest of the menu.

| Role | What they can do |
| ---- | ---------------- |
| **Maintenance Viewer** | Open Maintenance and read records, including schedule templates. Cannot change them |
| **Maintenance Engineer** | A viewer, plus sign off work, defects and releases, and record hours and baselines |
| **Maintenance Manager** | An engineer, plus maintenance set-up: program items, components, meters, the MEL, and publishing a schedule template |
| **Maintenance Auditor** | Read-only, with an **Auditor access expiry**. See below |

Roles that could already edit aircraft when these roles were added may also have **Maintenance - View** and **Maintenance - Manage**. Check the role if a button is missing.

---

## Maintenance - View

**Maintenance - View** opens the Maintenance section for reading, including **Schedule templates**. It does not allow sign-off or set-up.

See [Maintenance overview](../maintenance/README.md#who-can-do-what).

---

## Maintenance - Manage

**Maintenance - Manage** is maintenance set-up and corrections: program items, components, component meters, the MEL / CDL library, schedule templates (publish and apply), and correcting an hours-meter reading.

**Edit item** and **Void sign-off** on a program item still use aircraft edit permission.

See [Run Out Report](../maintenance/run-out-report.md) and [Schedule templates](../maintenance/schedule-templates.md).

---

## Aircraft - Maintenance Totals

**Aircraft - Maintenance Totals** or **Maintenance - Manage** can set or update a dated maintenance baseline, on the web and in the Crew app. Recording an hours-meter reading uses **Aircraft - Maintenance Totals** (or aircraft edit / **Maintenance - Sign Off** when the office enters it on the web). **Set up hours meter** uses **Maintenance - Manage**.

**Maintenance Engineer** and **Maintenance Manager** include this permission. An account administrator can add or remove it from a role on this page.

See [Update a baseline](../aircraft/maintenance-limits.md#update-a-baseline).

---

## Maintenance - Sign Off

The **Maintenance - Sign Off** permission controls who can record a program-item sign-off, sign a defect action (defer, rectify, close) and **Record release**. It is not granted by aircraft edit permission. **Maintenance Engineer** and **Maintenance Manager** include it.

See [Signing off](../maintenance/sign-off.md).

---

## Maintenance - View Records

The **Maintenance - View Records** permission controls who can open **Record History** and export it as CSV or PDF, including the transfer pack. It is not granted by aircraft edit permission. **Maintenance Viewer**, **Maintenance Engineer**, **Maintenance Manager** and **Maintenance Auditor** include it.

See [Record history](../maintenance/record-history.md).

---

## Aircraft - Book Out

The **Aircraft - Book Out** permission controls who can book an aircraft out of availability, edit that block, or cancel it. It works whether or not flight time limits are switched on.

See [Book an aircraft out](../aircraft/book-out.md).

---

## Customer Emails - Manage

The **Customer Emails - Manage** permission controls who can open **Settings → Customer Emails**, turn the reminder and follow-up emails on or off, edit their wording and save the review link. The **Account Administrator** and **Manager** roles have it by default.

See [Customer Emails](emails/customer-emails.md).

---

## Maintenance Auditor

The **Maintenance Auditor** role is a standing invited login for someone who needs to read maintenance records. It has **Maintenance - View Records** and aircraft view, so the auditor can read and export maintenance records and cannot change them.

When you assign this role, an **Auditor access expiry** date is required. Access remains valid through that date and is refused from the day after, including any session that is still open. The expiry is shown on the staff list under **Auditor access**.

Auditors can open the read-only Maintenance pages (overview, run out report, defects, tech log, MEL / CDL, hours and log book, and record history) for every aircraft in the operator. They do not see **Fleet Hours** or **Schedule templates**. Exports from Record History are written to the audit trail.

See [Auditor access](../maintenance/auditor-access.md).

