---
description: Share rates and costs across aircraft with Cost Templates.
---

# Cost Templates

A **Cost Template** is a named set of rates and costs that several of your own aircraft can share. Joining a template does not copy anything by itself. You choose when to sync a change to the other linked aircraft.

{% hint style="info" %}
Cost Templates need aircraft edit permission. Account administrators, managers and chief pilots have this by default.
{% endhint %}

***

## Accessing Cost Templates

1. Go to **Aircraft** from the sidebar
2. Click **Cost Templates**

You can also open **Manage Cost Templates** from an aircraft's **Costings** tab.

***

## What a Cost Template carries

When you create a template you choose what it carries:

| Choice | What it includes |
| ------ | ---------------- |
| **All rates & costs** | Every pricing rate, airport charge, and cost category |
| **Specific rates & costs** | Only the items you tick |

Pricing and airport items you can tick include **Charter rate**, **Ferry rate**, **Price margin**, **Use hourly rates**, **Minimum customer price**, **Automatic airport charges**, **Default arrival airport charge** and **Default departure airport charge**.

Cost categories you can tick include **Day**, **Overnight**, **Hour**, **Landing**, **Kilometer**, **Nautical Mile**, **Mile**, **Passenger** and **Ground Time**.

Quick start buttons fill the scope for you:

* **Full aircraft type** — all rates and costs
* **Company crew** — day and overnight costs
* **Airport & landing** — automatic airport charges, default airport charges, and landing costs

An aircraft can belong to any number of Cost Templates. Each cost on an aircraft is set by one template. If two templates carry the same cost with different values, the Costs tab shows a conflict until you choose.

{% hint style="info" %}
Nothing is copied automatically when you create or edit a template. Quotes and bookings are never repriced.
{% endhint %}

***

## Create a Cost Template

1. On **Cost Templates**, click **New Cost Template**
2. Enter a **Template name**
3. Optionally use a **Quick start** button
4. Choose **All rates & costs** or **Specific rates & costs**
5. Optionally turn on **Offer when adding a new aircraft**
6. Click **Create Cost Template**

If you choose **Specific rates & costs**, tick at least one rate or cost. Otherwise save is rejected with **Pick at least one rate or cost, or switch to All rates & costs.**

To change a template later, click **Edit**, then **Save Changes**. Saving a change to what the template carries copies nothing. Those changes apply from the next sync.

***

## Apply a Cost Template to aircraft

### From the Cost Templates page

1. Open the template
2. Choose an aircraft in **Add an aircraft**
3. Click **Add**

Adding an aircraft copies nothing. Differences show in the next sync preview on that aircraft's **Costings** tab.

### From an aircraft's Costings tab

1. Open the aircraft and select the **Costings** tab
2. Under **Cost Templates**, use **Join a Cost Template** and click **Join**, or use **Share costs with another aircraft** and click **Link**
3. In **Link & match costs**, choose a starting point:
   * **Take the Cost Template's costs** — copies the template's rates and cost rows onto this aircraft. Rows only on this aircraft are kept
   * **Keep mine** — the template sees this aircraft's values as pending changes at the next sync
   * **Join only, decide later** — every difference shows in the next sync preview
4. Click **Continue**, or **Decide later**

### When adding a new aircraft

If a template has **Offer when adding a new aircraft** turned on, the Add Aircraft costing step shows **Join** and the template name. The aircraft joins and takes those costs when it is created. Costs you enter yourself on that step are kept.

You can also use **Copy once from a Cost Template (not linked)**. That copies the costs once. The aircraft does not join the template, and nothing syncs later.

***

## Updating costs on linked aircraft

After you change a cost on an aircraft that belongs to a Cost Template, the Costs tab shows **Sync cost changes with other linked aircraft?**

1. Click that button
2. Tick what to copy to each linked aircraft
3. For a conflict, choose **Skip**, **Overwrite**, or **Stop syncing this item**
4. Click **Sync changes**

If more than 10 aircraft would be updated, tick **Yes, sync to all N aircraft** before you sync.

Amber items affect customer prices. Open quotes and booked flights that use these aircraft are not repriced. A later edit to a booking uses the new rates and margin.

If two templates disagree on a cost, choose **Keep**, **Use**, or **Stop syncing it**.

Speed and fuel burn work differently. A later edit to speed or fuel burn applies automatically to the other aircraft in the template. Existing quotes and bookings are not repriced.

***

## Copy once, leave, and delete

* **Copy once from a Cost Template** copies ticked costs onto this aircraft. The aircraft does not join the template
* **Leave this Cost Template** keeps the current costs on every aircraft
* **Remove** on the Cost Templates page takes one aircraft out of that template. It keeps its current costs, and so do the others
* **Delete** removes the template. Every aircraft keeps its current costs. Change history stays, but those syncs can no longer be undone

***

## Change history and undo

On the aircraft **Costings** tab, open **Change history**. Each row shows whether it was a Join, Sync, Copy, Speed and fuel burn update, or Undo.

Click **Undo** to reverse a sync. You can undo for **30 days**. If an aircraft was changed after the sync, those items are skipped unless you tick **Also revert these**.

***

## Limits

* Partner aircraft, maintenance-only aircraft, and deleted aircraft cannot join a Cost Template
* Per-route custom charges, durations, landing charges and capital costs are not carried by a Cost Template
* Users without aircraft edit permission cannot open Cost Templates or sync changes

***

## Next Steps

* [Costings](../costings.md) — Configure pricing models and rates
* [Cost Types](../cost-types.md) — Detailed guide to each cost type
* [Cost Simulator](../cost-simulator.md) — Test how your costs affect quotes
