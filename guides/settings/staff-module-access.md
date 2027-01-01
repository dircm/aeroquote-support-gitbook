---
description: >-
  Set Inherit, Allow, or Hide for each module on a staff member, within the
  modules your operator already has switched on.
---

# Module access for each staff member

The staff form has a **Modules** section so you can set, for one person, whether each module follows their roles or is shown or hidden.

See [Permissions](permissions.md) for roles, and [Invite staff](../invites/invite-staff.md) for sending a login invite.

***

## Open the Modules section

1. From the sidebar, open **Staff**
2. Click **Invite staff member**, or **Edit** on an existing person
3. Scroll to **Modules**

Only modules this operator has enabled are listed.

***

## Inherit, Allow, and Hide

For each module, choose one:

| Choice | What it does |
| --- | --- |
| **Inherit** | Follows the selected roles |
| **Allow** | Shows the module for this person, even if their roles would not |
| **Hide** | Hides the module for this person |

**Inherit** follows the selected roles. **Allow** and **Hide** override that for this person.

You can only **Allow** modules you have yourself.

***

## Operator switch is the upper limit

The operator-level module switch is the upper limit. An operator-disabled module stays off for every user. **Allow** on the staff form works only for a module the operator already has.

Some features are switched on per operator by AeroQuote. Available when enabled for your operator. Contact AeroQuote support to enable it. See [Modules](modules.md).

***

## Roles you can grant

The staff form only lets users grant or remove roles they are allowed to grant. You can only give roles whose permissions you have yourself.

***

## Existing users

Existing users keep their access. Adding the **Modules** section does not change a person's current roles or module visibility until someone edits that person and saves.

***

## Where the same rules apply

Sidebar visibility, direct links, **Settings → Notifications**, and recipient pickers follow the same rules. A hidden module is left out of the sidebar, blocked on a direct link, and omitted from notification rows and recipient pickers for that person.

***

## Staff invites

Staff invites carry module choices through acceptance. **Inherit**, **Allow**, and **Hide** chosen on the invite form are stored on the invite and applied when the person accepts.

***

## Maintenance Auditor

The **Maintenance Auditor** role inherits Maintenance only, through its expiry date. **Allow** or **Hide** on the **Modules** list still applies. Access is refused from the day after the expiry, including a session that is still open.

See [Auditor access](../maintenance/auditor-access.md).

***

## Related guides

* [Permissions](permissions.md)
* [Staff](../staff/README.md)
* [Invite staff](../invites/invite-staff.md)
* [Modules](modules.md)
* [Admin Emails](emails/admin-emails.md)
