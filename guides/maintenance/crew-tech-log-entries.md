---
description: >-
  Crew tech log entries in the Crew app: start an entry, record sectors and
  uplifts, submit and sign, and review the entry in Maintenance.
modules: [maintenance]
---

# Crew tech log entries

A **tech log entry** is one aircraft's operational record, from **Start entry** until it is submitted. A **trend reading** is a separate set of engine and operational readings. A **flight summary** is the final review of all legs of one completed booking.

This page is the crew tech log entry. It is a different record from the per-leg maintenance [Tech Log](tech-log.md). The Tech Log is the page on one booking leg: remarks, uplifts, **Accept aircraft** on that leg, and **Record release**. A tech log entry can stay open across midnight and can cover more than one sector.

{% hint style="info" %}
Available when enabled for your operator. Contact AeroQuote support to enable it.

There is no switch for this on **Settings → Modules**.
{% endhint %}

The paper maintenance release stays the legal record for aircraft acceptance, the daily inspection, defect endorsements and daily time in service. AeroQuote does not replace that paper.

***

## Open an entry

Crew open a tech log entry from the **Aircraft** tab, a booking leg, or **More → Daily Flight Log**. The aircraft card and the booking leg say **Open tech log entry**.

While no entry is open, the aircraft day shows **Start entry**. While one is open, it shows **Current tech log entry**.

1. Open the aircraft
2. Tap **Start entry**
3. Enter **Start hours** if you have them. **Start landings** and **Start engine cycles** are optional
4. Tap **Start entry**

The entry stays current until it is submitted, including when the flying crosses midnight. After submit, **Start entry** is offered again.

***

## Accept the aircraft

**Accept aircraft** is the pilot's acknowledgement that they reviewed aircraft status, open defects and MEL items. It is not a release to service.

When your operator requires acceptance before the first sector, the app asks you to accept before that sector is added. Starting the entry is not blocked.

1. Open **Accept aircraft**
2. Review the items on the screen
3. Tap **Accept aircraft** and add your signature

Acceptance on a tech log entry is once for that entry.

***

## Record sectors, hours, cycles, landings and uplifts

On the open entry, add the booked legs that belong on it, or tap **Add flight without a booking** when the flight is not on a booking.

For each sector, record the times, landings and cycles. Crew type a local clock time. The entry stores that time as a UTC instant and shows the UTC time on review.

Hours, cycles and landings stay on the entry through close-out. Record fuel and oil uplifts on the entry or on the sector, with quantity, unit, and the docket details you have.

An entry can stay open across midnight. A landing after midnight stays with the sector that took off.

### Flying day lines

Review groups the sectors into **Flying day** lines. Each line shows the local take-off date and the UTC instant of that take-off, with the block time, flight time and landings for that day.

A sector that crosses local midnight counts on the local date it took off. The line is an aid for copying figures onto the paper maintenance release. It is not the paper record.

***

## Defects

Raise a defect from the entry with **Raise defect**, or from the aircraft card with **Report defect**. See [Defects and MEL / CDL](defects-and-mel.md).

{% hint style="warning" %}
Defects must also be endorsed on the paper maintenance release.
{% endhint %}

A defect entered in the app is an operational copy. The paper endorsement is still required.

***

## Submit and sign

1. Open **Review**
2. Check the sectors, uplifts, totals and any validation items
3. Tap **Submit**

Submit closes the entry, even if it is not signed yet. Signing can follow and does not block the next entry.

After submit, tap **Sign** and add the signature. **Signed log** opens the PDF when the entry is submitted, signed or amended. Opening that PDF needs a connection. A file already on the device can open with no signal. With no cached file, the app says the PDF will be available once you are back online.

***

## Offline handover

The usual handover is: the first pilot submits the open entry, and the next pilot starts a new one.

Offline, the next pilot can start before the first close-out has reached the server. The new entry can still be edited. It cannot be submitted while the screen shows:

**Waiting for the previous tech log entry to be closed**

When the previous entry closes, the waiting entry opens. Both entries stay on the device.

If the previous entry has not reached the server, the app keeps both entries and says: **The previous tech log entry has not reached the server. Both entries are kept.**

***

## Office review

Open **Maintenance → Tech log entries**.

The list shows start and end times in UTC. Filter by date, aircraft, crew and status. **Needs attention** and **Non-booked review** are on the same page.

Open a row to see sectors, uplifts, linked trend readings, audit history and the PDF.

### Close, discard and amend

An abandoned open entry can be closed or discarded by the office. Both need a reason. The Crew app does not offer those buttons.

* **Close as submitted** submits the entry as it stands
* **Discard entry** takes it off the flying record, so a booked leg on it can be logged again

The crew then see **Closed by the office** or **Discarded by the office**, with the name, time and reason.

**Amend** on a submitted or signed entry stores the previous snapshot, who changed it, when, and why. **Download PDF** exports the entry.

***

See also [Tech Log](tech-log.md), [Trend readings](trend-readings.md), [Flight summary after a completed flight](../bookings-operators/flight-summary.md), [Defects and MEL / CDL](defects-and-mel.md) and [Maintenance in the Crew app](../mobile-app/maintenance.md).
