---
description: >-
  View flights in AeroQuote Admin, message crew when Message Center is on,
  and review Email Requests when that feature is enabled.
---

# Flights and Email Requests in AeroQuote Admin

**Flights** in Admin is view-only in this version. You can browse and open flights. Crew assignment, passenger edits, and status changes stay on the web or in [AeroQuote Crew](../mobile-app/README.md).

You need permission to view all flights (`bookings.view-all`) to open the Flights list and flight detail.

## Flights

Open **Flights** in the bottom bar. The list opens on **Upcoming**. Switch to **Past** or **All**.

Search by code, contact, or aircraft. Tap the filter icon to narrow by:

* **Aircraft** registration
* **Status** — Confirmed, In progress, Ground time, Completed, Cancelled, or Expired
* **From** and **To** dates (`YYYY-MM-DD`)
* **Type** — Charter, and Scheduled or Tour when those modules are on

Tap **Apply** or **Clear**.

### Flight detail

Tap a flight to open **Flight Details**. You can review:

* Route and each leg, including departing, departed, block off, block on, arrived, and ETA times
* Customer, linked quote, price, passengers, cargo, and crew
* Documents and notes, when they are present
* Questions and status history

On a tablet, flight information and legs sit in two columns. Tap a leg to open that leg.

### Message crew

When Message Center is enabled for the operator and your account can message operations, flight detail shows **Message crew**. One tap opens a message to the crew on that flight.

The button is hidden when Message Center is off, or when your account does not have permission to message crew.

## Email Requests

Email Requests appear when the feature is enabled for the operator **and** your account can create quotes (`quotes.create`).

Open them from the **Email requests** card on **Home**, or from the **Email requests** row at the top of **Quotes**.

The list has **Needs review**, **Needs attention**, **Sent**, and **All**. Search by sender, subject, or route.

### Review a request

Tap a request to open it. You can:

* Read the sender, subject, detected language, and the original email
* Review the parsed trip details and any AI draft replies
* Open the linked quote when one exists
* See blockers and warnings on a draft

On each draft you can:

| Action | What it does |
| --- | --- |
| **Edit reply** | Change the reply text, then **Save reply** |
| **Language** | Change the reply language |
| **Rebuild from quote** | Replace the reply text using the latest linked quote |
| **Mark reviewed** | Record that you have reviewed the draft. When automatic sending is on, the button reads **Mark reviewed & queue** and queues the reply email |
| **Discard** | Remove the draft from review |

{% hint style="warning" %}
There is no manual **Send** button in this version. Review the draft, then mark it reviewed. If the operator is in review-only mode, marking reviewed does not send an email. If automatic sending is active, marking reviewed queues the reply to the requester.
{% endhint %}

A banner at the top of the request tells you which sending mode is active.
