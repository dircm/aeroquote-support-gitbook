---
description: All system-generated emails sent by AeroQuote.
---

# 📬 System Emails

AeroQuote sends emails automatically in response to events, on a schedule, or when triggered by a user action. This section documents every system email, who receives it, what triggers it, and what it contains.

***

## Email Categories

| Category                                      | Description                                                                             |
| --------------------------------------------- | --------------------------------------------------------------------------------------- |
| [**Quote Emails**](quote-emails.md)           | Emails related to quotes — sent to customers, operators, and external operators         |
| [**Booking Emails**](booking-emails.md)       | Emails related to bookings — sent to customers, crew, operators, and external operators |
| [**Customer Emails**](customer-emails.md)     | Optional reminders before departure and a thank-you follow-up after the trip, set up under Settings → Customer Emails |
| [**Admin Emails**](admin-emails.md)           | Account, subscription, and integration emails — sent to operators                       |
| [**Email Tracking**](email-tracking.md)       | Open and link-click tracking for customer quote and booking emails                      |

***

## Trigger Types

Each email is classified by how it is triggered:

| Trigger            | Meaning                                                                                                          |
| ------------------ | ---------------------------------------------------------------------------------------------------------------- |
| **User-initiated** | An operator clicks a button to send the email (e.g. sending a quote or booking confirmation)                     |
| **Automatic**      | The system sends the email in response to an event (e.g. a customer accepts a quote)                             |
| **Scheduled**      | A background job checks for conditions on a regular interval and sends the email when met (e.g. expiry warnings) |

{% hint style="warning" %}
**User-initiated** emails wait for an explicit send. That includes the quote email to a customer, RFQ emails to external operators (**Send All Now** and individual sends), and booking emails to customers, crew, and external operators.

**Automatic** and **Scheduled** emails do not ask again. They go out when the event happens or the schedule is due — for example a customer accepts a quote, an external operator replies to an RFQ, a payment is recorded, or an expiry warning or customer reminder is due. Customer reminders and follow-ups only run after you turn them on under **Settings → Customer Emails**.

A test quote or test RFQ still uses these same rules. Clicking send, including **Send All Now**, emails the live recipients. If the test triggers an event, the automatic email for that event is sent as well.
{% endhint %}

***

## Who Receives Emails

| Recipient             | Examples                                                            |
| --------------------- | ------------------------------------------------------------------- |
| **Customer**          | Primary contact, additional contacts on a quote or booking          |
| **Operator**          | The operator team — typically the operator's main email address     |
| **Crew**              | Staff members assigned to booking flights                           |
| **External Operator** | Third-party operators whose aircraft are used in a quote or booking |
