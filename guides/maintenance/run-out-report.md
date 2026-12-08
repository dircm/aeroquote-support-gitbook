---
description: >-
  The Run Out Report: horizons, forecasts, program items, components,
  component meters and life-limit rows.
modules: [maintenance]
---

# Run Out Report

**Maintenance → Run Out Report** is the live due list. Open it from the menu, or from an aircraft. Use the aircraft selector for one aircraft or **All aircraft**.

Adding and changing items, components and meters on this page needs **Maintenance - Manage**.

***

## Filter the list

| Control | Choices |
| ------- | ------- |
| **Horizon** | **All items**; **Due in the next 30 days**; **Due in the next 60 days**; **Due in the next 90 days**; **Overdue + next 30 days**; **Overdue + next 60 days**; **Overdue + next 90 days** |
| **Owner** | **All owners**, or one owner. The filter appears when aircraft have an owner label |

**Export CSV** and **Export PDF** use the horizon, owner and aircraft you have selected.

When the horizon is anything other than **All items**, rows with no forecast date sit in a separate **No forecast date** table so they are not dropped.

| Column | Meaning |
| ------ | ------- |
| **Status** | Green, amber, red or grey for the item as a whole (the worst of its limits) |
| **Aircraft** | Registration |
| **Owner** | Owner label |
| **Item** | Title, reference and any component it applies to |
| **Hours remaining** | Hours to the next due point, in tenths |
| **Days remaining** | Days to the calendar due date |
| **Cycles remaining** | Cycles to the next due point |
| **Limits (whichever first)** | Each limit, with its own colour. The limit driving the forecast is in bold. Tolerance is shown, and “using tolerance” appears when an item is past due but still inside its + tolerance |
| **Forecast due** | The date the item is expected to fall due |
| View | Opens the item |

### Status colours

| Status | Meaning |
| ------ | ------- |
| Green | Not yet within the amber threshold |
| Amber | Within the amber threshold, or past due but still inside the + tolerance |
| Red | Past due plus tolerance |
| Grey | Waiting on a meter or a last-done value. Grey rows are not forecast |

The default amber thresholds are 10 hours, 10 cycles, 10 landings and 30 days. A limit can set its own threshold.

### How the forecast is worked out

Forecasts use real usage.

* Calendar limits use their due date.
* Hours, cycles and landings: what remains is divided by the aircraft's average daily use, from confirmed flights over a recent window (90 days by default).
* If the baseline is newer than that window, the average uses the days since the baseline, and never fewer than 30 days.
* If an aircraft has no recent confirmed flying, usage-based limits are not given a forecast date.
* With one aircraft selected, utilisation (hours per day and landings per day) is shown beside the selector.

Life-limit rows are included in the same report. A life limit is a hard limit, with no tolerance, on a component or on the airframe, and it is due at whichever of its limits comes first. Engine and propeller TBO items are counted on time since overhaul (TSO). Retiring a life limit keeps the record. It is not signed off the way a program item is.

The labels on the life-limit form vary with the item. Use the fields on the row you are editing, and enter a reason when the page asks for one.

***

## Add a program item

1. Select the aircraft. The form asks you to choose an aircraft first
2. Under **Add program item**, enter the **Title** (for example “100 hourly inspection”) and an optional **Reference**
3. Choose whether it applies to the aircraft or to an installed component, and whether it is anchored to a component meter
4. Leave **Recurring** ticked for a repeating item. Untick it for a one-off
5. Add one or more limits: **Hours**, **Cycles**, **Landings**, **Days** or **Months**. For each, enter **Every**, optional **+ tol** and **− tol**, and **Last done at**
6. Click **Add another limit** for a second limit (for example 100 hours or 12 months, whichever comes first). Each limit type can be used once on the item
7. Click **Add item**

The item is due at whichever limit comes first.

For hours, cycles and landings, **Last done at** is the aircraft or component figure when the work was last done. For days and months, it is the date. Leave it blank to start counting from now. Intervals must be greater than zero. Cycles and landings intervals are whole numbers.

To change an item later, open it and click **Edit item**. A reason is required. See [Signing off](sign-off.md).

***

## Components

Components track time since new and time since overhaul: **TSN**, **CSN**, **TSO** and **CSO**.

1. Select the aircraft and open **Add component**
2. Choose the type: **Engine**, **Propeller** or **Component**
3. Enter the name, part number, serial number and position (for example #1 / LH)
4. Enter current **TSN** hours and **CSN**, and **TSO** / **CSO** if the component has been overhauled
5. Choose where it is installed: **Parent: the aircraft**, or on another installed component
6. Enter a reason and click **Add component**

While a component is installed, its times move with the aircraft. Component cycles follow the aircraft's engine cycles, shared across the engine count.

| Action | What it does |
| ------ | ------------ |
| **Remove** | Closes the installation and stops the counters. Child components stay with their parent |
| **Install** | Fits the component to an aircraft or a parent. Install history is kept |
| **Overhauled** | Resets **TSO** and **CSO** to zero as at today |

Each of those actions needs a reason (**Reason for install, remove or overhaul**). The change is written to the audit trail. If you update the aircraft baseline or adjust totals for a reason other than a flight, installed component snapshots are re-anchored so their times stay in line with the new aircraft totals.

***

## Component meters

**Component meters** are heater, APU, engine, propeller and other meters on the aircraft.

| Kind | How it moves |
| ---- | ------------ |
| **Heater** and **APU** | Always **Independent (readings only)**. They move only when someone enters a reading |
| **Engine**, **Propeller** and **Other** | Either **Follows the airframe meter** (hours, cycles or landings, from a baseline) or **Independent (readings only)** |

A program item can be anchored to a meter. Until that meter has a baseline, or a last-done value against it, the item stays grey and is not forecast.

Readings are append-only.

1. Click **Add component meter**
2. Enter a name, kind, unit (**Hours**, **Cycles** or **Landings**), accrual, optional position, and an optional linked component
3. Enter a baseline value and date if you have them, and a reason
4. Click **Add meter**

On a meter that already exists:

* **Enter baseline** or **Record reading** adds a reading. A reading cannot go backwards unless you tick **Correction (allow a value lower than the current one)**
* **Replace / reset** retires the meter and starts a replacement. The old meter is marked replaced

The reason is kept in the audit log.

The aircraft's own hours meter (Hobbs, air switch, tacho, TTIS or other) is separate. See [Hours and the log book](hours-and-log-book.md).

***

See also [Signing off](sign-off.md), [Schedule templates](schedule-templates.md) and [Maintenance Limits](../aircraft/maintenance-limits.md).
