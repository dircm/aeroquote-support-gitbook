---
description: >-
  Late-December web and operations releases, plus quote document downloads,
  aircraft book outs, automatic flight cost updates, customer emails, and the
  Maintenance guides.
---

# December 2026

## Late December: quoting, access, and the web refresh

These web and operations updates are live:

* **Email requests** reads charter requests from email, pasted text, or a PDF and holds draft quotes for review. Available when enabled for your operator. Contact AeroQuote support to enable it. See [Email requests](../guides/requests/email-requests.md).
* **Fuel stops** on those drafts let a reviewer choose a ranked stop, with a map and manual search, when a sector cannot be flown as planned. See [Choosing a fuel stop for an email request](../guides/requests/email-requests-fuel-stops.md).
* **Per-user module access** on the staff form uses **Inherit**, **Allow**, and **Hide**. The operator-level module switch stays the upper limit. See [Module access for each staff member](../guides/settings/staff-module-access.md).
* **Staff rostering** and **Message Center** are available when enabled for your operator. Contact AeroQuote support to enable them.
* The web app has a visual refresh across quoting and operations screens.
* Quote and flight lists show ICAO route chains. Flights Dashboard cards show airport names on separate **Dep** and **Arr** lines, falling back to the municipality or the code. See [Quotes](../guides/quotes/README.md), [Flights](../guides/bookings-operators/README.md) and [Flights Dashboard](../guides/bookings-operators/bookings-dashboard.md).

## Customers can download your quote documents

The documents you select in the **Documents** step of a quote now appear as a **Documents** section on the online quote your customer opens. Each has a **Download** button, so they don't need the email attachments. The quote's own PDF downloads in the style you picked.

* Anyone with the quote link can download. No customer login is needed.
* Remove a document from **Selected Documents** and it disappears from the online quote straight away.
* Downloads stop when the quote expires. An accepted quote keeps its documents.
* Each download is recorded in **Quote Events**. You don't get a notification.

See [Using Documents in a Quote](../guides/documents/using-documents-in-a-quote.md#customers-can-download-the-selected-documents).

## Book an aircraft out

Take an aircraft out of availability for a grounding, inspection, cross hire or time parked. Click **Book out** on the aircraft's row in the Aircraft list, or use the **Book outs** section on the aircraft's page. It needs the **Aircraft - Book Out** permission, and it works whether or not you use flight time limits.

The quote, enquiry and flight builders now show a green, amber or red status dot next to each aircraft, and warn you when a quote or flight overlaps a book out. Warnings never stop you choosing an aircraft.

See [Book an aircraft out](../guides/aircraft/book-out.md).

## Flight cost and price now update automatically

When you add, edit or delete a leg or general item on a charter flight, insert a stop, or change its aircraft, the flight's cost and price now update to match. A message shows the old and new figures. The original figures are kept, so you can click **Revert to original** or **Create amendment**.

See [Automatic cost and price updates](../guides/bookings-operators/automatic-cost-and-price-updates.md).

## Customer Emails

**Settings → Customer Emails** is now the home for your automatic customer emails. You can set departure reminders for charter flights, scheduled flights and tours, and a new thank-you follow-up after the trip with an optional review button and book-again button. Nothing is sent until you turn an email on.

See [Customer Emails](../guides/settings/emails/customer-emails.md).

## Maintenance guides

The Maintenance Tracker now has its own guides for the work your maintenance staff do on the web:

- **Maintenance → Overview** lists defects, overdue deferrals, aircraft that are not released, releases and acceptances to review, flights waiting for hours confirmation, and sectors waiting for a meter reading.
- Sign off a program item with the signer's name and ARN, a confirmation tick, and **Your AeroQuote password**. You can record **Cost of this work (ex-GST)** when your account tracks maintenance cost. Voiding a sign-off uses the same password. Five wrong passwords lock signing for 5 minutes.
- On the web, raise a defect as a **PIREP** or a **MAREP**, then **Acknowledge**, **Defer**, **Rectify** or **Close**. In the Crew app the button is **Report defect**. Defer against your **MEL / CDL**. Category intervals are A as specified, B 3 days, C 10 days and D 120 days.
- **Record release** on **Tech Log** records a release in AeroQuote. It is not a certificate of release to service.
- Confirm flight hours on the web, in Flight Logs. There is no confirm-hours screen in the Crew app. If you change the figures, pick a reason. Hours still unconfirmed after three days are listed in a daily email whose subject starts with **Hours not confirmed:**.
- Publish a schedule template (password and a confirmation tick), then apply it to an aircraft. Last-done is never filled in for you.
- **Record History** exports the audit trail and a transfer-pack ZIP for a sale or handover.
- **Maintenance Viewer**, **Maintenance Engineer** and **Maintenance Manager** are the default roles. A **Maintenance Auditor** is read-only, with an **Auditor access expiry**. Aircraft edit on its own does not open the due list, defects, the tech log or record history.

The tracker is still switched on per operator by AeroQuote. Contact [support@aeroquote.com](mailto:support@aeroquote.com).

See [Maintenance (MRO)](../guides/maintenance/README.md) and [Permissions](../guides/settings/permissions.md).
