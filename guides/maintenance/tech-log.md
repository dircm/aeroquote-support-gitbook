---
description: >-
  Tech log pages, uplifts and acceptances from the Crew app, and how to
  record a release on the web.
modules: [maintenance]
---

# Tech Log

**Maintenance → Tech Log** shows tech log pages, uplifts and acceptances that crew record in the AeroQuote Crew app. Sector times, landings and cycles come from the flight leg.

This page is the per-leg maintenance Tech Log. It is a different record from a [crew tech log entry](crew-tech-log-entries.md), which runs from **Start entry** until the pilot submits it. Trend readings are a separate record again. See [Trend readings](trend-readings.md).

Choose the aircraft, then a period: **7 days**, **30 days**, **90 days** or **12 months**.

{% hint style="warning" %}
The status on this page is a summary of what is recorded in AeroQuote. **Record release** is not a certificate of release to service.

The list of releases is labelled **Releases recorded (not a CASA certificate of release to service)**.
{% endhint %}

***

## Read a page

Each row is a sector:

| Column | What it shows |
| ------ | ------------- |
| **Flight** | Route, departure, flight number, and **Record hours meter** when a meter reading is still needed |
| **Block off / on** | Block times |
| **Block / flight** | Block time and flight time, or the meter start and end when a reading covers the sector |
| **Ldg / cyc** | Landings and cycles |
| **Uplifts** | What crew entered under **Add uplift**: **Fluid** (fuel, oil, hydraulic or other), **Quantity**, **Unit** (L, USG, IG, kg, lb or qt), and **Grade**, **Position**, **Supplier** and **Docket no.** when they filled those in |
| **Remarks** | Remarks from the tech log page |
| **Acceptance** | Who accepted the aircraft, and whether that acceptance is **to review** or already reviewed |

**Defects** and **Record history** on this page open those records for the same aircraft.

***

## What the office reviews

Crew acceptances and some release records can arrive needing a look, for example when the aircraft status changed before the app synced, or the app was working from stale data.

**Maintenance → Overview** shows:

* **not released** when the selected picture of the aircraft is not released
* **N release records to review**
* **N acceptances to review**

On the tech log those lists are **Release records to review** and **Acceptances to review**.

1. Click **Mark reviewed**
2. Enter a **Review note**
3. Click **Save review**

The row then shows who reviewed it.

With one aircraft selected, the overview also shows a release banner for that aircraft and a link through to the tech log. People who can sign off see **Tech log · Record release** on that banner.

***

## Record a release

**Record release** on the web needs **Maintenance - Sign Off**. Crew can also open **Record release** from the tech log in the Crew app. See [Maintenance in the Crew app](../mobile-app/maintenance.md#tech-log).

1. Open **Maintenance → Tech Log** for the aircraft
2. Click **Record release**
3. If the aircraft is not released, enter an **Override reason**. The record is flagged for review
4. Add **Remarks** if you need them
5. Enter **Your AeroQuote password**
6. Click **Sign and record release**

Five wrong passwords lock signing for 5 minutes, the same lock as a program-item sign-off.

The release is a signed record of what was entered in AeroQuote. It does not replace the certificate of release to service your procedures require.

***

{% hint style="warning" %}
Defects must also be endorsed on the paper maintenance release.
{% endhint %}

See also [Crew tech log entries](crew-tech-log-entries.md), [Trend readings](trend-readings.md), [Hours and the log book](hours-and-log-book.md), [Defects and MEL / CDL](defects-and-mel.md), [Signing off](sign-off.md) and [Maintenance in the Crew app](../mobile-app/maintenance.md).
