---
description: Invite a staff member so they can choose their own password, and manage pending staff invites.
---

# Invite staff

Staff invites give someone a login to your AeroQuote account. They choose their own password from the invite email, and accepting the invite confirms their email address.

***

## Invite a staff member

1. From the sidebar, open **Staff**
2. Click **Invite staff member**
3. Enter their name and email, and choose their roles. You can only give roles whose permissions you have yourself
4. Optionally set **Modules** to **Inherit**, **Allow**, or **Hide**. Those choices are stored on the invite and applied when they accept
5. Click **Send invite**

They'll get an email to choose their own password. The invite lasts 7 days.

New staff are always invited this way. You don't create a password for them.

***

## Pending invites

The **Pending invites** table on the Staff page lists invites that are open or have expired.

* **Resend** emails a fresh link. The old link stops working at once
* **Revoke** stops the link. The staff record stays

Each staff row can show a badge:

| Badge | Meaning |
|-------|---------|
| **Invite pending** | The invite has been sent and not accepted yet |
| **Invite expired** | The invite ran out before they accepted it. Resend it |
| **Not set up** | They have never chosen a password, so they can't sign in |

For someone marked **Not set up**, click **Send invite** on their row. They get a "Finish setting up your login" email. Their roles don't change.

{% hint style="info" %}
You can't change the email of someone with a pending invite. Revoke the invite first, change the email, then send a new one. Deleting a staff member also cancels their open invite.
{% endhint %}

***

## Limits

You can have up to **25** pending staff invites on a paid plan, or **6** during a trial. See [Pending invite limits](README.md#pending-invite-limits).

***

See also [Staff](../staff/README.md), [Permissions](../settings/permissions.md), [Module access for each staff member](../settings/staff-module-access.md) and [Blocked emails](blocked-emails.md).
