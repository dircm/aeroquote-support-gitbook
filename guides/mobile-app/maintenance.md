---
modules: [maintenance]
---

# Maintenance in the Crew app

The Crew app shows maintenance on the **Aircraft** tab and on a flight leg. Two operator settings are separate.

* **Aircraft Maintenance** keeps the running totals.
* The **Maintenance Tracker** adds due items, defects and the tech log.

AeroQuote switches each one on. There is no switch in the app.

{% hint style="warning" %}
A sign-off in AeroQuote records who told AeroQuote the work was done. It is not a certificate of release to service. Sign-off and void are done on the web, not in the app.
{% endhint %}

## The aircraft card

Open **Aircraft** and tap an aircraft.

### When Aircraft Maintenance is on

The card shows pills for the running totals. The tracker does not have to be on.

* **TTIS**, for example 12.4h
* **landings**
* **cycles**, or **engine cyc** when the aircraft has more than one engine
* On a meter aircraft, **Last reading …**
* **No maintenance baseline set** when no baseline has been entered

### When the Maintenance Tracker is on

The card also shows:

* a status chip
* **Tech log sync: …**
* an **N open defects** badge
* **Due Items** or **Due Items (N)**, with a coloured dot for the worst item (red, amber or green). The button does not say **OK**, **Due soon** or **Overdue**. Those words are on the rows inside **Due Items**
* **Hours reconciliation**
* **Report defect**
* **MEL / CDL**
* **Open tech log entry**, when crew tech log entries are enabled for your operator
* **Trend readings**, when trend readings are enabled for your operator

Pull down on the aircraft list, or tap **Refresh**, to reload the aircraft cards.

**Maintenance totals** is on the card only when Aircraft Maintenance and the Maintenance Tracker are both on.

With both settings off, the card has no maintenance content.

### Which aircraft you see

Crew who do not have aircraft edit, **Maintenance - View**, **Maintenance - View Records** or **Maintenance - Manage** see the aircraft they have been assigned.

Everyone else sees the operator's whole fleet.

## Due Items

**Due Items** needs an internet connection. Offline, the button stays visible and shows **Offline**. The due list is not loaded until the device is back online. The screen says **Due items need an internet connection. They will load automatically when you're back online.**

Tap **Due Items**. The screen title is **Due Items · VH-ABC**, using that aircraft's registration.

Each row shows the description, the component when the item has one, what remains (for example **12.4 h**, **8 ldg** or **6 days**), and a status of **Overdue**, **Due soon** or **OK**.

If there is nothing due, the screen says **No due items for this aircraft.**

Tap a row to open **Maintenance item**. It shows **Limits**, **Forecast** and **Last sign-off**. Evidence photos appear only when the server allows them.

The screen says **Sign-off and void stay on the web.** There is no sign-off or void in the app.

## Maintenance totals

**Maintenance totals** needs both Aircraft Maintenance and the Maintenance Tracker.

The server allows the update when you have **Aircraft - Maintenance Totals** or **Maintenance - Manage**. Without that, the app shows **You don't have permission to update maintenance totals**.

1. Tap **Maintenance totals**
2. Tap **Update**
3. Leave **Decimal hours** selected, or switch to **hh:mm**. **hh:mm** is rounded to the nearest tenth. The review step shows the value that will be saved
4. Enter **Landings**, **Engine cycles**, **As at** and a **Reason**
5. Tap **Review**, then **Confirm**

The update needs a connection. It is not queued. Offline, the app shows **Connect to the internet to update totals.**

| Message | Meaning |
| ------- | ------- |
| **Maintenance totals updated.** | The baseline was saved |
| **These totals were already saved.** | The same figures were already on the aircraft |
| **Totals changed since you opened this** | Someone else changed the totals. Review them and try again |

## Tech log

**Tech log** is on a flight leg card inside the booking. It needs the Maintenance Tracker. The server decides whether you can edit the page or accept the aircraft.

This per-leg Tech Log is a different record from a [crew tech log entry](../maintenance/crew-tech-log-entries.md). When tech log entries are enabled, the same leg also shows **Open tech log entry**.

### Acceptance

1. Open **Acceptance**
2. Tap **Accept aircraft**
3. Tick **I have reviewed the items above**
4. Add your signature

### Flight and the hours meter

Tap **Flight**, then **Edit on flight**, to change the flight details the tech log holds.

On a meter aircraft, enter **Hours meter (end of flight)** and tap **Save hours**.

### Remarks and uplifts

Open **Remarks & uplifts**.

1. Enter **Remarks** if you need them
2. Tap **Add uplift**
3. Choose **Fluid**: fuel, oil, hydraulic or other
4. Enter **Quantity**. It must be greater than zero
5. Choose **Unit**: L, USG, IG, kg, lb or qt
6. **Grade**, **Position** and **Supplier** are optional. **Docket no.** is there when you have a docket number
7. Tap **Save tech log**

Changing or removing an uplift asks **Why is this changing?**

### Record release

**Record release** opens its own sheet from the tech log. It records the release in AeroQuote. It is not a certificate of release to service.

### Offline sync and conflicts

A tech log page, an acceptance, a meter reading and a release can be saved with no connection. They wait on the phone until it can send them.

The sync line is one of **Tech log sync: N waiting to send**, **N need attention** or **All tech log changes sent**.

Tap **Sync now** to send what is waiting.

If the server copy and your copy disagree, choose **Use server copy** or **Re-apply my changes**.

## Report defect

**Report defect** is on the aircraft card when the tracker is on, and on the defect list.

1. Tap **Report defect**
2. Enter **ATA chapter** if you use one
3. Set **When was it found?** This is required. The choices are preflight, inflight, postflight and ground
4. Set the found date
5. Enter **Description**
6. Set **Affects airworthiness** if that is your view. The screen says **Your view as the reporter. This is not a release decision.**
7. **Suggested MEL item (optional)** can be left blank
8. Tap **Add photo** for a camera or library photo. You can add up to 10. Each photo is compressed under 3 MB
9. **Sign this defect** is optional
10. Tap **Submit**

Started from a flight leg, the report says **Linked to this leg**.

The screen says **This is your report. The maintenance controller confirms, defers or closes it on the web.**

{% hint style="warning" %}
Defects must also be endorsed on the paper maintenance release.
{% endhint %}

With no connection, the defect and its photos wait to send. The detail can show **Pending sync**.

## On Block and confirmed hours

On the flight screen, the **On Block** row records engine shutdown at the gate.

1. Tap **On Block**
2. Tap **Record On Block**. Once a time is set, the button is **Edit On Block**
3. The sheet is labelled **Engine shutdown at gate**
4. Tap **Confirm On Block**

From the app, those hours are confirmed immediately. There is no **Confirm hours** screen in the app. Hours that were not confirmed this way are confirmed on the web, in Flight Logs.

## What stays on the web

Do these on the web, not in the app:

| Task | Where |
| ---- | ----- |
| Sign off a program item, and void a sign-off | **Maintenance → Run Out Report** |
| Confirm hours that are still pending | Flight Logs |
| Defer, rectify or close a defect | **Maintenance → Defects** |

See [Maintenance (MRO)](../maintenance/README.md) for the web steps, [Crew tech log entries](../maintenance/crew-tech-log-entries.md), [Trend readings](../maintenance/trend-readings.md) and [Flight Status](flight-status.md) for the other flight times.
