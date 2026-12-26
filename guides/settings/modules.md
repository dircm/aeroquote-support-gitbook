---
description: Enable, disable, and manage AeroQuote module subscriptions.
---

# 🧩 Modules

The Modules tab lets you customize which features are active in your AeroQuote account. Some modules are included free with your plan, while others are available as paid add-ons.

---

## Accessing Modules

1. Go to **Settings** from the sidebar
2. Click the **Modules** tab

---

## Available Modules

| Module | Type | Description |
|--------|------|-------------|
| **Bookings Module** | Paid | The sidebar and flight list call this **Flights**. The card on this page is still labelled Bookings Module. |
| **Request for Quote (RFQ)** | Free | Enable broker-style RFQ workflows to source aircraft from external operators |

---

## Free vs Paid Modules

Modules are labelled with a **Free** or **Paid** badge on the module card.

- **Free modules** can be toggled on or off instantly with no billing impact
- **Paid modules** show pricing on the card and require a subscription confirmation before enabling

---

## Subscribing to a Paid Module

1. Find the module you want to enable (the card is labelled **Bookings Module**)
2. Click **Enable**
3. A confirmation modal will appear showing the pricing and your billing period
4. Click **Subscribe** to add the module to your subscription
5. The module becomes immediately available

Your Stripe subscription is updated automatically. The module cost will appear on your next invoice.

---

## Unsubscribing from a Paid Module

1. Find the module you want to disable
2. Click **Disable**
3. A confirmation modal will warn you about losing access
4. Click **Unsubscribe** to remove the module from your subscription

{% hint style="warning" %}
Unsubscribing removes access to flights, flight tracking, and analytics features. Your existing flight data is preserved and will be accessible if you re-subscribe later.
{% endhint %}

---

## Enabling / Disabling Free Modules

1. Find the module you want to toggle
2. Click **Enable** or **Disable**
3. The change takes effect immediately across your account

{% hint style="info" %}
Disabling a free module hides it from the interface but doesn't delete any data. Re-enable anytime to access your data again.
{% endhint %}

---

## Grace Period

If you had access during the free evaluation period, the dashboard banner says **Bookings & Flight Tracking will soon be a paid upgrade.**

- The banner shows the end date, and the price when it is available
- It links to **Settings › Modules**
- Once you subscribe, the banner disappears
- If you don't subscribe before the grace period ends, the module will be disabled

---

## Aircraft Maintenance and Maintenance Tracker

These features are switched on per operator by AeroQuote, rather than from a paid subscribe button on this page.

- **Aircraft Maintenance** keeps running totals (TTIS, landings and engine cycles) and dated baselines. Once AeroQuote has enabled it for your account, an **Aircraft Maintenance** card (labelled **Free**) appears here so you can disable or re-enable it. See [Maintenance Limits](../aircraft/maintenance-limits.md).
- **Maintenance Tracker** is switched on per operator by AeroQuote, and it is off until then. There is no self-serve toggle for it on this page. It is separate from **Aircraft Maintenance**. Contact [support@aeroquote.com](mailto:support@aeroquote.com) to switch it on. When it is on, the **Maintenance** menu covers the run out report, defects, the tech log, hours and the log book, schedule templates and record history. See [Maintenance (MRO)](../maintenance/README.md).

Operators without these features do not see the maintenance screens in the web app. In the Crew app, **TTIS**, **landings** and **cycles** pills come from Aircraft Maintenance. They still show when that feature is on and the tracker is off, including **No maintenance baseline set** when there is no baseline. The tracker adds **Due Items** and, with both features on, **Maintenance totals**. With both off, the aircraft card has no maintenance content. The profile avatar and the **Aircraft** tab stay available. See [Maintenance in the Crew app](../mobile-app/maintenance.md).

---

## Features AeroQuote enables per operator

Some optional features are switched on per operator by AeroQuote. Available when enabled for your operator. Contact AeroQuote support to enable it.

| Feature | Where it appears |
| --- | --- |
| **Email requests** | Sidebar **Email requests**, **New from text / PDF** on Quotes, and the **Email requests** tab on Analytics. See [Email requests](../requests/email-requests.md) |
| **Fuel stops on email requests** | Drafts on Email requests, when fuel and payload profiles are also on. See [Choosing a fuel stop for an email request](../requests/email-requests-fuel-stops.md) |
| **Staff rostering** | Roster, leave, and roster settings, when enabled for your operator |
| **Message Center** | Operations messaging and staff broadcasts, when enabled for your operator |
| **Maintenance Tracker** | **Maintenance** menu. See [Maintenance (MRO)](../maintenance/README.md) |

Per-user **Allow** or **Hide** on the staff form stays within the modules the operator already has. See [Module access for each staff member](staff-module-access.md).

---

## Who Can Manage Modules

Module subscription changes require the **billing.manage** permission, which is assigned to the **Account Administrator** role by default. Users without this permission can still see the Modules page but cannot subscribe or unsubscribe from paid modules.

---

## Tips

{% hint style="success" %}
**Start minimal** — Enable only what you need. You can always turn on more modules later as your needs grow.
{% endhint %}

- Fewer active modules = cleaner interface for your team
- The grace period banner only appears for users with billing access
- If you think a module was disabled in error, contact [support@aeroquote.com](mailto:support@aeroquote.com)
