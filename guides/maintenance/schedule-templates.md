---
description: >-
  Build a maintenance schedule template, publish a frozen version, and
  apply it to an aircraft without filling last-done automatically.
modules: [maintenance]
---

# Schedule templates

**Maintenance → Schedule templates** is where you keep your own maintenance schedule, per aircraft type or model. You build it from your approved schedule, publish a version, then apply that version to an aircraft to create program items.

{% hint style="info" %}
A template is a working copy. Your approved system of maintenance remains the controlled document. AeroQuote does not import a schedule from another system.
{% endhint %}

**Maintenance - View** can open and read templates. Creating, editing, publishing and applying a template needs **Maintenance - Manage**. A **Maintenance Engineer** can read a template and cannot publish or apply it.

***

## Create a template

1. Click **Maintenance → Schedule templates**
2. Click **New template**
3. Enter **Name**, and optionally **Aircraft type**, **Model** and **Description**
4. Click **Create and open draft v1**

On the draft, set **Document number**, **Issue / revision**, **Authorised by**, **Issue date**, **Effective date** and **Notes**, then **Save details**.

**Add section** groups tasks (a reference such as ATA 05, and a title). **Add item** adds a task:

| Field | Use |
| ----- | --- |
| **Task number** and **Task** | The reference and the task title |
| **Section** | Which group it sits in, or **No section** |
| **Applicable to** | For example all aircraft, or a serial range |
| **Performed in** | The check it belongs to, for example a 100 hour check |
| **Recurring** | Leave ticked unless the task is once only |
| **Schedule note** | Wording that is copied onto the aircraft item, for example “After 10 years in service then each 5 years” |
| Limits | **Type**, **Interval**, **Tolerance +**, **Tolerance −** and **Amber at**. The task is due at whichever limit comes first |

A task counts on the **Airframe**, or on a meter (**Heater**, **APU**, **Engine**, **Propeller** or **Other**). **One item (pick the meter)** makes a single program item. **One item per meter (e.g. each engine)** makes one item for each matching meter on the aircraft.

***

## Flags before you publish

A flagged row must be edited, accepted with a reason, or excluded with a reason before the version can be published. **Accept** keeps the row. **Exclude** leaves it out of the template. **Reopen** clears that decision. Editing the row so its flags change opens it again.

The system sets two flags from the row itself:

| Flag | Meaning |
| ---- | ------- |
| **Interval to be entered per aircraft** | The interval is not on the template. You enter it when you apply the template |
| **Task number used more than once** | The same task number appears on more than one row |

You can also flag a row yourself:

| Flag | Meaning |
| ---- | ------- |
| **Tied to engine overhaul period** | The interval follows an engine TBO |
| **First at X, then every Y** | The first interval and the repeat interval differ |
| **Several statements in one row** | The source line contains more than one task |
| **Event based (no calculated due)** | There is no date or hours due to calculate |
| **Conditional interval** | The interval depends on a condition |
| **Applicability unclear** | It is not clear which aircraft the row covers |
| **Relative to another inspection** | The due point is measured from another task |
| **Check against the source document** | The wording should be checked against the approved schedule |

The draft shows how many flagged rows still need a decision. **Publish** stays unavailable until that count is zero.

***

## Publish

Publishing freezes the version. Aircraft items already created from an earlier version are not changed. The new published version is the one future applies use.

1. On the draft, click **Publish**
2. Tick **I confirm this template matches our approved schedule**
3. Re-enter your password
4. Click **Publish**

A published version cannot be edited. Click **New draft version** to start the next revision from it. **Archive template** hides the template and asks for a reason. **Restore template** brings it back.

***

## Apply to an aircraft

Last-done is never filled in for you.

1. On a template that has a published version, click **Apply to aircraft**
2. Choose the aircraft. The page previews the items that version would create
3. Untick any row you do not want. Rows marked **Already applied** are skipped
4. Where a meter is required, choose it. If the aircraft has no meter of that kind, the item is still created and stays grey until a meter is anchored
5. Enter **Last done** only where you know it. Leave it blank and the limit shows **Held until entered**. The item stays grey and out of the forecast until last-done or the meter baseline is in place
6. Add a reason if you want one recorded, then click **Create program items**

**Needs baseline** lists items that are still grey. Open the item to anchor its meter or enter last done. See [Run Out Report](run-out-report.md).

***

See also [Signing off](sign-off.md) and [Run Out Report](run-out-report.md).
