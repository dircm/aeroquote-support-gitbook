---
description: >-
  Set up the automatic reminder and thank-you emails your customers get before
  and after they fly, and add your review link.
---

# Customer Emails

**Settings → Customer Emails** is where you set up the automatic emails AeroQuote sends to your customers on your behalf:

* **Reminders** before they fly.
* A **follow-up** thank-you after they fly, with an optional review button and a book-again button.

Both are optional. Nothing is sent until you turn an email on and save it. Replies go straight to you.

You need the **Customer Emails - Manage** permission to see the page. The **Account Administrator** and **Manager** roles have it by default. See [Permissions](../permissions.md).

***

## Open the page

1. Click **Settings** in the sidebar.
2. Click **Customer Emails**.

The page has a **Review link** box at the top, then one section for each part of AeroQuote you use:

| Section | Needs | Who gets the emails |
| --- | --- | --- |
| **Charter flights** | Flights (bookings) | The person who booked the charter |
| **Scheduled flights** | Scheduled Flights | Each paid passenger |
| **Tours** | Tours | The person who booked the tour |

If you have none of these, the page says *Customer emails need the Flights, Scheduled Flights or Tours module.*

***

## Review link and results

1. In **Review link**, paste the address of your Google, TripAdvisor or Facebook review page.
2. Click **Save review link**.

Follow-up emails show a review button when this is set. The follow-up footer shows your business name and postal address. If you have not entered a business address, the page tells you to add it in **Settings → Tax**.

Underneath, the page shows the last 30 days: **Reminders sent (30 days)**, **Reminders opened / clicked**, **Follow-ups sent (30 days)**, **Follow-ups opened / clicked**, **Unsubscribed from follow-ups**, and **Reminders skipped (late bookings, 30 days)**.

***

## Reminders

Each section has a reminder block. You can write up to two reminders. Each one has its own switch:

1. Tick **Send this reminder** on **First reminder** or **Second reminder**.
2. Set **Days before departure** and **Hours before departure**.
3. Write the **Subject** and the **Message**. Type `{operator}` for your operator name and `{first_name}` for the customer's first name.
4. Click **Send me a test** to receive a copy yourself.
5. Click **Save reminder emails**.

AeroQuote adds a link at the end of the email: to the booking page for charter flights, to the passenger's ticket for scheduled flights, and to their booking for tours.

If someone books after a reminder's send time, that reminder is skipped, and a customer never gets two reminders at once.

***

## Follow-up email

Each section also has a follow-up block. It sends one thank-you email to the customer after the trip:

* **Charter flights:** to the person who booked, after the last leg of the charter.
* **Scheduled flights:** to each paid passenger. A passenger on a return trip gets it after their last flight. Tickets sold by an agent only email passengers who have their own email address.
* **Tours:** to the person who booked, after the tour. Tours sold by an agent only email participants with their own email address.

To set it up:

1. Tick **Send this email**.
2. Set **Hours after landing**. You can choose from 1 to 336 hours. It starts at 24.
3. Write the **Subject** and the **Message**. You can use `{operator}`, `{first_name}`, `{trip}` and `{date}`. If you don't change them, AeroQuote starts you with *Thanks for flying with {operator}*.
4. To add a review button, tick **Show a review button** and set **Review button text** (it starts as *Leave a review*). The button only shows once your **Review link** is saved.
5. To add a book-again button, enter a **Book-again link** and set **Book-again button text** (it starts as *Book your next flight*). Leave the link empty to hide this button.
6. Click **Send me a test** to receive a copy yourself.
7. Click **Save follow-up email**.

{% hint style="info" %}
* Follow-ups send the number of hours you choose after the flight lands, between 9am and 6pm in your timezone, and never for flights more than 7 days ago.
* Only flights that land after you turn the email on get it, so past customers are not emailed.
* Customers can unsubscribe from follow-ups. They cannot unsubscribe from reminders.
{% endhint %}

***

## Where reminders used to be

Charter reminders used to be on **Settings → Charter Flight defaults** and passenger reminders on the Scheduled Flights branding page. Those pages now link to **Settings → Customer Emails**.

***

## Also see

* [Booking Emails](booking-emails.md)
* [Email Tracking](email-tracking.md)
