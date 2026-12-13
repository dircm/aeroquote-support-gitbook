---
description: >-
  Book an aircraft out of availability for maintenance, a cross hire or other
  downtime, and see the warnings it gives when you quote or book.
---

# Book an aircraft out

**Book out** takes an aircraft out of availability for a period: a grounding, an inspection, a cross hire, or time parked. While an aircraft is booked out, the quote, enquiry and flight builders warn you if you try to use it in that window.

You do not need flight time limits or the maintenance add-on to use it. It needs the **Aircraft - Book Out** permission (see [Permissions](../settings/permissions.md)).

***

## Who can book an aircraft out

The **Aircraft - Book Out** permission is on the **Account Administrator**, **Manager** and **Chief Pilot** roles by default. Any other role that could already edit aircraft was given it when this feature was released. Crew and the Maintenance Auditor role do not have it. Without the permission you do not see the **Book out** buttons.

***

## Book an aircraft out

You can start from three places:

* **Aircraft list** — click **Book out** on the aircraft's row.
* **The aircraft's page** — open the aircraft, find the **Book outs** section and click **Book out**.
* **Resource timeline** — if your account uses flight time limits, click the aircraft's book-out button or an empty day on the timeline.

In the **Book out aircraft** window:

1. Choose the **Type**: **Maintenance grounding**, **Cross hire**, **Inspection**, **Parked** or **Other**.
2. Set **Start date**, **Start time**, **End date** and **End time**. The end date cannot be before the start date.
3. Check the **Timezone**. It starts as your account timezone.
4. Enter a **Reason (short)**, for example *100hr inspection, hangar door repair*. Add **Notes (optional)** if you need them.
5. Click **Book out**.

The page confirms **Aircraft booked out.**

If the window overlaps a flight already on the schedule, the form does not save. It shows *Aircraft has an existing booking during this window.* Tick **Override conflict check — book this aircraft out even if existing bookings overlap** only after you have cancelled or reassigned those flights, then click **Book out** again.

{% hint style="info" %}
You can book out your own charter aircraft, including a maintenance-only aircraft that you manage. Group administrators can only book out aircraft in the fleet they manage.
{% endhint %}

***

## Change or cancel a book out

The **Book outs** section on the aircraft's page lists current and upcoming book outs, each with its type, reason and dates. If there are none it says **No current or upcoming book outs.**

* **Edit** opens **Edit book out**. Change the type, dates, timezone, reason or notes and click **Save changes**. The page confirms **Book out updated.**
* **Cancel** asks you to confirm. The aircraft is available again in that window. You can also click **Cancel book out** inside the **Edit book out** window. The page confirms **Book out cancelled.**

***

## What you see when you quote or book

Book outs do not stop you choosing an aircraft. They warn you.

* **Aircraft status dots.** In the **Add Aircraft** window of the quote, enquiry and flight builders, and in the aircraft dropdowns on legs and options, each aircraft has a coloured dot. Red means a problem such as an overlapping book out, an overlapping flight, or a scheduled departure the aircraft is assigned to. Amber means something to look at, such as an accepted quote on hold or a missing charter rate. Green means it was checked and is clear. Hover over a red or amber dot to read the reasons.
* **Availability cautions.** When the dates of your quote, enquiry or flight overlap one of your own book outs, the aircraft shows an availability caution such as *VH-ABC is booked out 12 Jan → 14 Jan — Inspection (100hr)*. See [Availability and Operational Cautions](../quotes/creating-a-quote.md#availability-and-operational-cautions).
* **Calendar.** Book outs also appear as grey events on the dashboard calendar. Click one to open the aircraft and edit it.

Quotes that have not been accepted are not treated as holds. Once you have decided to go ahead, the choice and the airworthiness decision stay with you.

***

## Also see

* [Permissions](../settings/permissions.md)
* [Maintenance: Book out](../maintenance/book-out.md) if your account has the Maintenance add-on
* [Flight Time Limits](../ftl/README.md)
