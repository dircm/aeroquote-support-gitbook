---
description: >-
  AeroQuote Admin is the mobile app for admins, managers, and charter sales
  and operations staff. It is a separate app from AeroQuote Crew.
---

# 📱 AeroQuote Admin App

AeroQuote Admin is a separate app from [AeroQuote Crew](../mobile-app/README.md). Crew is built for pilots and crew in the field. Admin is built for **admins, managers, and charter sales and operations staff** who need quotes, flights, and alerts on a phone or tablet.

The app needs an internet connection for every screen. Crew can keep working offline; Admin always talks to the server. If the device is offline, you will see **No internet connection** and a **Retry** button. Nothing is queued for later.

## Who can sign in

Sign in with the same email and password as the AeroQuote web application. There is no separate Admin registration.

Your account needs permission to **view all quotes** or **view all flights** (`quotes.view-all` or `bookings.view-all`). If neither permission is present, the app shows **This app is for admins and managers** and asks you to sign in with an account that can view all quotes or all flights.

{% hint style="info" %}
Quotes, flights, and other actions still follow the permissions on your role. Viewing the app does not grant create, edit, or send rights. See [Permissions](../settings/permissions.md).
{% endhint %}

## Always online

Admin loads live data from AeroQuote. Pull down on a list, or tap the refresh icon, to reload. If a later refresh fails, the last good data stays on screen with **Couldn't refresh** and **Retry**.

Times are shown in your device's local time zone.

## Switching operators

If your account can access more than one operator, an operator bar appears under the title. Tap it, then choose the operator you want to work in.

* Your **Home** operator is labelled **Home**
* When you are viewing another operator, the bar reads **Viewing** plus that operator's name
* Quotes, flights, the dashboard, and email requests all follow the operator you have selected

The **Notifications** inbox lists alerts for every operator you can access. See [AeroQuote Admin notifications](notifications.md).

## Navigation

Use the bottom bar:

| Tab | What it opens |
| --- | --- |
| **Home** | The Dashboard |
| **Quotes** | Quote list, quote builder, and quote detail |
| **Flights** | Flight list and flight detail (view only in this version) |
| **Messages** | Message Center, when it is enabled for the operator |
| **Notifications** | In-app notification inbox |

Tap the account icon in the top-right to open **Account**, where you can open **Notification preferences** or **Log out**.

## Dashboard

After you sign in, **Home** opens the **Dashboard**. Count tiles at the top jump to a section:

* **Enroute** — flights currently in the air, plus a **Ground time** list for aircraft between legs
* **Upcoming** — flights due to depart, grouped by day. **See all** opens the Flights list on **Upcoming**
* **Quotes in progress** — quotes still being worked. Tap a quote card to open that quote. **See all** opens the Quotes list

The Dashboard also lists **Recent** flights completed in the last 2 hours, **Recently accepted** quotes from the last 7 days, and **Recently rejected** quotes from the last 7 days.

When Email Requests are enabled for the operator and you can create quotes, an **Email requests** card appears under the count tiles. See [Flights and Email Requests in AeroQuote Admin](flights-and-email-requests.md).

### Tablet layout

On a tablet, or any window wide enough, the Dashboard shows flights on the left and quotes on the right. Quote detail and flight detail also split into two columns. On a phone, the same information is stacked in one column.

## Guides

* [Quotes in AeroQuote Admin](quotes.md) — list, filter, build, edit, price, send, accept, and generate a flight
* [Flights and Email Requests in AeroQuote Admin](flights-and-email-requests.md) — view flights, message crew, and review inbound quote emails
* [AeroQuote Admin notifications](notifications.md) — inbox, push alerts, category toggles, and quiet hours
