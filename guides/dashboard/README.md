---
description: Your central hub for managing quotes, bookings, and fleet activity.
---

# 📊 Dashboard

The Dashboard is the first thing you see when you log into AeroQuote. It provides an at-a-glance view of your entire operation.

## Overview

The Dashboard includes:

- **Quick Stats** — 30-day quote, booking, and quote-email cards
- **View Analytics** — Opens the Analytics hub when you can use at least one of its tabs
- **AI Co-Worker** — Ask questions, look up your data, and create quotes from chat
- **Calendar View** — See scheduled quotes and bookings by date
- **Fleet Timeline** — View aircraft availability and scheduling

---

## Quick Stats

At the top of the Dashboard, up to six metric cards summarise the **last 30 days**. Each card shows the count, a sparkline, and a change against the previous 30 days when that comparison can be calculated.

| Metric | What it shows | Who sees it |
|--------|---------------|-------------|
| **Quotes Created** | Quotes created in the last 30 days | **quotes.view** |
| **Quote Acceptances** | Quote acceptances recorded in the last 30 days | **quotes.view** |
| **Bookings Created** | Flights created in the last 30 days | Flights module on, and **bookings.view** |
| **Quote Emails Sent** | Customer quote emails sent | **quotes.view** |
| **Email Opens** | Quote emails that recorded an inbox open | **quotes.view** |
| **Link Clicks** | Quote emails where the customer opened the quote link | **quotes.view** |

**Quotes Created** opens the Quotes list. **Bookings Created** opens the Flights list.

**Email Opens** and **Link Clicks** come from [Email Tracking](../settings/emails/email-tracking.md) on customer quote emails. Opens can under-report when the recipient’s email app blocks images.

When you can open Analytics, **View Analytics** sits under the cards. See [Understanding Analytics](../analytics/understanding-analytics.md).

---

## AI Co-Worker

The AI Co-Worker chat bubble sits in the bottom-right of every page — including the Dashboard. Ask it how anything works, look up your quotes and bookings, or have it create and send quotes for you (with your confirmation). You can hide the floating bubble from the Co-Worker header (eye-off icon); help remains available from the lifebuoy in the top bar.

See the [AI Co-Worker Guide](ai-assistant.md) for full details.

---

## Calendar View

The Calendar shows all your quotes and bookings visually by date.

### Color Coding

| Color | Status |
|-------|--------|
| **Blue** | Quote in progress |
| **Green** | Quote accepted |
| **Purple** | Confirmed booking |

### Calendar Controls

- **Previous/Next Month** — Navigate between months
- **Today** — Jump to current date
- **View Options:**
  - **Month** — Full month grid view
  - **Week** — 7-day view with more detail
  - **Day** — Single day with hourly breakdown
  - **List** — Text list of events

### Clicking Events

Click any quote or booking on the calendar to open it directly.

{% hint style="info" %}
**📹 Video Coming Soon**

**Runsheet for Tom:**
1. Open Dashboard at aeroquote.test/operator/dashboard
2. Show the calendar with some quotes/bookings visible
3. Click through Month → Week → Day → List views
4. Click on a quote to show it opens the quote page
5. Navigate to previous/next month
6. **Duration:** ~90 seconds
{% endhint %}

---

## Fleet Timeline

The Fleet Timeline shows aircraft availability across time, making it easy to spot scheduling conflicts or find available aircraft.

### Switching Views

Toggle between **Calendar** and **Fleet Timeline** using the buttons above the main view.

### Timeline Features

- Each row represents one aircraft in your fleet
- Colored blocks show when aircraft are scheduled
- Gaps indicate availability
- Hover over blocks for quick details

{% hint style="info" %}
**📹 Video Coming Soon**

**Runsheet for Tom:**
1. From Dashboard, click "Fleet Timeline" button
2. Show the timeline view with aircraft rows
3. Hover over a scheduled block to show tooltip
4. Point out available gaps
5. Switch back to Calendar view
6. **Duration:** ~60 seconds
{% endhint %}

---

## Tips & Best Practices

{% hint style="success" %}
**Start your day here** — The Dashboard gives you everything you need to prioritize your work. Check it first thing each morning.
{% endhint %}

- Use the **List** view when you need to quickly scan upcoming items
- Switch to **Fleet Timeline** when planning new flights to check aircraft availability
- Keep an eye on the **Active Quotes** count — follow up on quotes before they expire

---

## Next Steps

- [AI Co-Worker Guide](ai-assistant.md) — Your assistant on every page
- [Understanding Analytics](../analytics/understanding-analytics.md) — Quotes, flights, and reports
- [Creating a Request](../requests/creating-a-request-operators.md) — Start a new quote request
- [Quote Details](../quotes/README.md) — Understanding the quote workflow
