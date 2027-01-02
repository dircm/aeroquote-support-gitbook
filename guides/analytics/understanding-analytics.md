---
description: >-
  Use the Analytics hub: Overview, Quotes, Flights, Scheduled flights and
  Tours, Email requests when enabled, and the Report library.
---

# Understanding Analytics

Use **Analytics** to review how quoting, flights, scheduled flying, and tours are performing, and to open the specialist reports your role can already see.

The hub is at `/operators/analytics`. It shows each tab according to your modules and permissions.

***

## Open Analytics

1. Click **Analytics** in the sidebar, or
2. On **Home**, click **View Analytics** under the 30-day cards

**View Analytics** and the sidebar item appear when you can open at least one tab. With no available tab, Analytics stays hidden and a direct visit is refused.

The page opens on the first tab you can use, in this order: **Overview**, **Quotes**, **Flights**, **Scheduled flights & Tours**, **Email requests**, **Report library**. **Email requests** is skipped unless that tab is available for your account.

***

## Who can open each tab

The hub shows each tab from the signed-in user's modules and permissions:

| Tab | You can open it when |
| --- | --- |
| **Overview** | Quotes are on and you have **quotes.view**, or the Flights module is on and you have **bookings.view-all** |
| **Quotes** | Quotes are on for the account and you have **quotes.view** |
| **Flights** | The Flights module is on and you have **bookings.view-all** |
| **Scheduled flights & Tours** | You can view Scheduled Flights, or you can view Tour Packages |
| **Email requests** | Email-to-quote is enabled for your account, and you have **quotes.create** |
| **Report library** | At least one specialist report in the library is available to you |

The **Email requests** tab only appears when email-to-quote is enabled for your account.

The page lists the tabs you can open. Opening a tab by its address without access is refused.

***

## Overview

**Overview** covers the **last 30 days**.

| Card | What it shows | Who sees it |
| --- | --- | --- |
| **Quotes Created** | Quotes created in the last 30 days. Click the card to open Quotes | Quote access |
| **Quote Acceptances** | Quote acceptances recorded in the last 30 days | Quote access |
| **Bookings Created** | Flights created in the last 30 days. Click the card to open Flights | Flight access (**bookings.view-all**) |

Each card shows the count, a sparkline, and a change against the previous 30 days when that comparison can be calculated.

***

## Quotes

**Quotes** repeats the quote and quote-email cards for the **last 30 days**:

| Card | What it shows |
| --- | --- |
| **Quotes Created** | Quotes created in the period |
| **Quote Acceptances** | Quote acceptances in the period |
| **Quote Emails Sent** | Customer quote emails sent |
| **Email Opens** | Quote emails that recorded an inbox open |
| **Link Clicks** | Quote emails where the customer opened the quote link |

**Email Opens** and **Link Clicks** come from [Email Tracking](../settings/emails/email-tracking.md). Opens can under-count when the recipient’s email app blocks images.

***

## Flights

**Flights** keeps the booking and flight widgets.

The header shows:

| Control | Options |
| --- | --- |
| **Aircraft** | **All Aircraft**, or one registration |
| **Period** | Last 7 days, Last 30 days, Last 90 days, Last 6 months, Last 12 months |

The default period is **Last 30 days**.

### Booking stats

The top row shows:

* **Total Bookings**, with a comparison to the previous period when that figure is available
* **Completion Rate**
* **Cancellation Rate**
* **Flight Hours** and the number of flight legs
* **Total Passengers**, with the average per booking

### Flight Performance

The **Flight Performance** row compares scheduled and actual times for legs that have departed:

* **On-Time Departure** — share of departed legs within 15 minutes of the scheduled time
* **Avg Departure Delay**
* **Avg Block Time**, with taxi-out and taxi-in, when block times are recorded

### Charts and tables

| Widget | What it shows |
| --- | --- |
| **Booking Status Breakdown** | Confirmed, In Progress, Completed, Cancelled, and Expired counts in the period |
| **Top Routes** | Up to 10 routes by flight-leg count, with average duration and completed legs |
| **Bookings Over Time** | Created, Completed, and Cancelled. Daily for 90 days or less; weekly for 6 or 12 months |
| **Fleet Utilisation (Flight Hours)** | Flight hours and flight legs per aircraft |
| **Flight Duration Accuracy** | Legs grouped by how far actual duration sat from planned duration, plus the 20 legs with the largest variance |

Hover a chart for exact values where the chart supports it.

### Aircraft profit by month

When capital costs are on for the account and you can view aircraft fixed costs, **Flights** also shows **Aircraft profit by month**. Use the arrows to change month. The table starts on the previous month. Figures are ex-GST. A **Monthly report** link appears when you can open that report.

Analytics is a reporting view. To work a flight, open **Flights** from the sidebar.

{% hint style="info" %}
Flight tracking and recorded times improve the on-time and duration figures. See [Flight Tracking](../bookings-operators/flight-tracking/README.md).
{% endhint %}

***

## Scheduled flights & Tours

This tab covers the **last 30 days**. You see a card for each product you can view.

* **Scheduled flights** — ticket count and paid ticket count, with **Sales** and **Reporting**
* **Tours** — booking count and paid booking count, with **Tour sales**

***

## Email requests

This tab only appears when email-to-quote is enabled for your account, and you have **quotes.create**.

**Email requests** shows read-only figures for inbound quote requests. Use the period selector in the header (the same 7 / 30 / 90 day, 6 month, and 12 month options as Flights). The default is 30 days.

The heading reads **Email requests · last N days**. **Open Email requests →** takes you to the Email requests queue.

Tiles:

| Tile | What it shows |
| --- | --- |
| **Received (N days)** | Requests received in the selected period |
| **Needs review** | Drafts waiting for review |
| **Reviewed** | Drafts marked reviewed |
| **Needs attention** | Requests that need attention or failed |
| **Email → draft (median)** | Median minutes from receipt to a ready draft |
| **Draft → reviewed (median)** | Median minutes from draft creation to review |

**Requests by week** charts Received, Reviewed, and Sent. **Replies** lists quote replies sent, auto-sent replies at the confidence minimum, holding replies, skipped replies with no requester email, and pasted text or PDF requests.

***

## Report library

**Report library** lists specialist reports you can already open. Each card keeps that report’s own access rules.

| Report | What it covers |
| --- | --- |
| **Scheduled Flights reporting** | Capacity, revenue, reliability and punctuality |
| **Scheduled Flights sales** | Top routes and recent ticket sales |
| **Tour sales** | Tour bookings, passengers and revenue |
| **Flight logs** | FlightAware recorded flights |
| **Monthly report** | Internal monthly business report |
| **Fixed costs** | Aircraft capital and fixed costs |
| **Run Out Report** | Remaining hours, days and cycles |
| **Fleet Hours** | Time in service, landings and cycles |
| **Trend** | Aircraft trend readings and alerts |
| **Flight and duty summary** | Crew flight and duty time compliance |

You only see the cards that apply to your modules and permissions.

***

## Related guides

* [Dashboard](../dashboard/README.md) — Home 30-day cards and **View Analytics**
* [Email Tracking](../settings/emails/email-tracking.md) — quote email opens and link clicks
* [Modules](../settings/modules.md) — Flights and other paid modules
* [Flight Tracking](../bookings-operators/flight-tracking/README.md) — recorded times used on the Flights tab
