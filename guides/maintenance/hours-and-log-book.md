---
description: >-
  Confirm flight hours on the web, set up the hours meter, reconcile the
  log book and export it.
modules: [maintenance]
---

# Hours and the log book

**Maintenance → Hours & Log Book** puts the flight record, flight tracking, crew entries and the hours ledger side by side for one aircraft.

{% hint style="info" %}
Hours are confirmed on the web only. There is no **Confirm hours** screen in the Crew app.

An **On Block** time that crew record in the Crew app for their booking leg is confirmed automatically. The office does not confirm that flight again.
{% endhint %}

Only **confirmed** hours count towards the aircraft totals and the [Run Out Report](run-out-report.md).

***

## What is still pending

Hours from flight tracking (FlightAware or Flightradar24), and hours from flights you add on Flight Logs, stay pending until someone with aircraft edit permission confirms them on the web.

* **Maintenance → Overview** shows an amber link, **N flights pending hours confirmation — review in Flight Logs**, when there are flights waiting
* Flight Logs shows the same count, and an **Hours pending confirmation** badge on each flight
* A sector that still needs a meter reading shows on the overview as **N sectors awaiting meter reading**

Flights with on-block times before the aircraft's baseline are already covered by the baseline. They do not appear as pending.

If tracking later changes the times on a confirmed Flight Logs entry that is not on a booking, the flight goes back to pending and its hours come out of the totals until it is confirmed again.

***

## Confirm hours

1. Open the flight from the overview link, or from Flight Logs
2. Check the times, **Landings** and **Cycles** under **Confirm hours**
3. Click **Confirm hours**

You can tick several pending flights that are not on a booking and click **Confirm N selected**. A flight that is on a booking is confirmed on its own.

Confirming does not change the flight times. It records you as the reviewer and posts the hours.

Aircraft **TTIS** is credited from **Departure** to **Arrival**, in tenths of an hour, and only once both times exist. If either time is missing, the credit is held. If a credit was already posted and a time is later cleared, that credit is reversed until both times exist again. See [Aircraft time in tenths](../aircraft/maintenance-limits.md#aircraft-time-in-tenths).

The hours ledger is append-only. A later change writes a reversal of the previous credit and, when the new times are complete, a new capture. Earlier rows stay as they were.

### When you change the figures

A reason is required only when you edit the values before confirming. Leave the figures as they are, and you can confirm without picking a reason.

If you do change them, choose one of:

| Reason |
| ------ |
| **Checked against tech log** |
| **Matches hours meter** |
| **Pilot entry confirmed, no change** |
| **Late entry from paper log** |
| **Time in service adjusted** |
| **Other** |

**Other** needs a note.

***

## If hours stay unconfirmed

If a sector's hours are still unconfirmed three days after block-on, AeroQuote sends one digest email per operator each day. The subject starts with **Hours not confirmed:**. The notification category is **Maintenance**.

**Hours & Log Book** lists these under **Open 3-day alerts**. Confirm the hours from Flight Logs. The alert clears on the next sweep after the hours are confirmed.

***

## The hours meter

The aircraft hours meter is separate from [component meters](run-out-report.md#component-meters).

Meter types are **Hobbs**, **Air switch**, **Tacho**, **TTIS meter** and **Other**.

**Set up hours meter** is on the aircraft's **Maintenance** tab and needs **Maintenance - Manage**. Choose **Meter type**, enter the **Meter reading** in tenths, an offset if TTIS is not the same figure as the meter, **As at** and a **Reason**, then **Save hours meter**. Until the meter is set up, the aircraft keeps using confirmed flight times, even though the type defaults to Hobbs. After you save, the page confirms **Hours meter set up.**

**Record hours meter** is on the web. Open it from **Tech Log** (**Record hours meter** on a sector) or from **Hours & Log Book** (**Record reading**). Recording a reading from the office needs aircraft edit or **Maintenance - Sign Off**.

* Enter the meter in tenths, for example 8423.6
* A Hobbs start and end pair is optional. When you enter a start, it follows the previous reading's end
* One reading can cover more than one sector on the same booking
* Landings and cycles are entered with the reading. Cycles start equal to the landings figure

Readings are append-only. To fix one, click **Correct this reading**, enter the new meter, landings and cycles, and a **Reason (required)**, then **Save correction**. Correcting a reading needs **Maintenance - Manage**.

On **Hours & Log Book**, each sector shows **Record**, **Tracking**, **Crew**, **Ledger** and **Meter**, and whether the hours are **Confirmed**. **Awaiting meter reading** and **Meter vs tracking** are counted at the top of the page.

***

## Export the log book

Set **From** and **To**, then export:

| Button | File |
| ------ | ---- |
| **Log book report (PDF)** | The log book for the period |
| **Log book report (CSV)** | The same report as a spreadsheet |
| **Reconciliation CSV** | The side-by-side reconciliation |
| **Access log (CSV)** | Who opened the maintenance records |

Exports are a signed-in action. They are not a public link.

The full change history, including confirmed hours, is on [Record history](record-history.md).

***

See also [Flight Logs](../bookings-operators/flight-tracking/flight-logs.md), [Tech Log](tech-log.md) and [Maintenance Limits](../aircraft/maintenance-limits.md).
