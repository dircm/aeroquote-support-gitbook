---
description: >-
  Find, build, edit, price, send, and accept quotes in the AeroQuote Admin
  app, including airport search, route maps, and tax labels.
---

# Quotes in AeroQuote Admin

Open **Quotes** in the bottom bar. You need permission to view all quotes (`quotes.view-all`). Creating a quote needs `quotes.create`. Editing, sending, accepting, and replying to questions need `quotes.edit`.

For the same work on the web, see [Quotes](../quotes/README.md) and [Creating a Quote from scratch](../quotes/creating-a-quote.md).

## Quote list

The list opens on **Active**. Switch to **Archived** or **All**.

Each card shows the quote status, code, contact, route, departure (or **TBC**), aircraft, option count, and how recently it changed. An amber dot means the customer has an unanswered question.

Search by code, contact, or email. Tap the filter icon to narrow by:

* **Status**
* **Departs from** and **Departs to** (`YYYY-MM-DD`)
* **Aircraft**
* **Contact** — search by name or email, then tap **Find**

Tap **Apply** to use the filters, or **Clear** to remove them.

When Email Requests are enabled and you can create quotes, an **Email requests** row sits above the list. See [Flights and Email Requests in AeroQuote Admin](flights-and-email-requests.md).

## Create a quote

Tap **+** (**New quote**) if you can create quotes. The builder has four steps:

1. **Quote details** — contact, passengers, and notes. Contact is optional. You can search an existing contact or type a new name.
2. **Charter flights** — departure and arrival airports, date and time, and passengers on each flight. Turn on **Date TBC** when the customer wants a price and has no travel date yet. **Include home base ferry** adds positioning flights. Use **Add flight** or **Add return flight**.
3. **Aircraft** — search the fleet and select one or more aircraft. Each selected aircraft becomes an option. Estimates and cautions appear for the aircraft you add. Aircraft images show on the list when a photo is on file.
4. **Quote summary** — review the route map, contact, flights, and aircraft options, then tap **Create quote**.

### Airport search

On **Departure airport** and **Arrival airport**, type at least 3 characters. Shorter searches show **Type at least 3 characters** and do not look up airports. Tap a result to select it. Use **Change** to pick a different airport.

### Leaving an unsaved draft

The builder does not save a draft. If you leave **New quote** before tapping **Create quote**, the app asks **Discard this quote?** Your entries are discarded if you confirm. Tap **Keep editing** to stay in the builder.

## Quote detail

Tap a quote to open it. The header shows the code, status, route, and departure. A route map shows the itinerary when airport coordinates are available. Charter legs are drawn in the primary colour; positioning legs are thinner and grey.

On a phone, use **Details**, **Options**, **Questions**, and **Send**. On a tablet, details and questions sit beside options and send.

### Route maps and aircraft images

The same route map appears on **Quote summary** in the builder and on quote detail. Each option card shows the aircraft thumbnail, registration, and name.

### Edit a quote

With edit permission you can:

* **Edit details** — notes, valid-until date, and terms
* **Add option**, **Edit**, **Reprice**, or **Delete** an option
* **Add flight**, **Edit flight**, or **Delete flight** on an option
* **Select** or **Unselect** an option for the customer

## Prices and tax labels

When an option has tax added on top of the fare, the card shows both figures, for example **inc GST** and **ex GST**. If more than one exclusive tax applies, the labels are **inc tax** and **ex tax**. Inclusive tax, or no tax, shows a single customer price.

Tap **Set price** to change the customer price:

1. Enter the amount. When tax is exclusive, the field is labelled **Customer price (ex GST)** or **Customer price (ex tax)**.
2. The sheet shows a live **inc** total as you type, plus a short note such as **Includes 10% GST added on top**.
3. Tap **Save price**.

If the aircraft has a minimum customer price, AeroQuote applies that minimum and shows a notice after save.

Tax rates themselves are set on the web. See [Tax Setup](../settings/tax-setup.md).

## Quote PDF

When you send a quote, turn on **Attach PDF** in the send preview to include the quote PDF with the email. This version of Admin does not include a separate PDF viewer or share sheet. Preview or download the customer PDF from the quote on the web when you need the file yourself. See [View or print the full quote itinerary](../quotes/view-or-print-quote-itinerary.md).

## Send a quote

1. Open the quote and go to **Send**
2. Tap **Review and send**
3. Check **From**, **To**, **Cc**, **Subject**, and **Message**
4. Turn **Attach PDF** on or off
5. Tap **Review and send**, then confirm **Send this quote?**

Contacts with no email address are listed as skipped. Sending cannot be undone from the app.

## Accept a quote

Tap **Mark accepted**. If the quote has more than one option, select at least one option and tap **Accept selected**. Mandatory options stay selected.

## Generate a Flight

After a quote can become a flight, tap **Generate a Flight**. The sheet is titled **Create a Flight from this Quote**.

1. Choose the options to include when more than one option is available
2. Optionally set **Flight start**
3. Review any warnings
4. Tap **Create Flight**

If a flight already exists, open it from the sheet. You need permission to create flights (`bookings.create`). See [Create a Flight from a Quote](../bookings-operators/create-a-booking-from-a-quote.md) for the web flow.

## Customer questions

Open **Questions**. Each thread shows the question, whether it is answered, and the comments. Type a reply and tap **Send reply**. A notification for a quote question opens this tab directly.
