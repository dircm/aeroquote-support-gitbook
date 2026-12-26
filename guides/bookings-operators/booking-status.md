---
description: Track flight progress through status updates and automatic flight tracking.
modules: [bookings]
---

# 📊 Flight Status

The Status tab tracks each flight through its lifecycle — from block off to block on. Status updates can come from crew via the mobile app, or automatically from FlightRadar24 integration.

***

## Accessing Status

1. Go to **Flights** from the sidebar
2. Click on a flight
3. Select the **Status** tab

***

## Flight Status Timeline

Each flight leg tracks four key events in sequence:

| Event         | Description                                         |
| ------------- | --------------------------------------------------- |
| **Block Off** | Aircraft leaves the gate or parking position        |
| **Departed**  | Aircraft takes off                                  |
| **Arrived**   | Aircraft lands                                      |
| **Block On**  | Aircraft reaches the gate or parking at destination |

Each event records:

* **Timestamp** — When it occurred
* **Source** — How it was recorded (see Sources below)

***

## Flight Status Values

Each flight leg has a status that updates as events are recorded:

| Status          | Meaning                                 |
| --------------- | --------------------------------------- |
| **Boarding**    | Passengers are boarding the aircraft    |
| **In Progress** | Aircraft has departed and is airborne   |
| **Completed**   | Aircraft has arrived at its destination |
| **Cancelled**   | Flight has been cancelled               |

***

## Status Sources

Every status event is tagged with its source, so you always know how it was recorded:

| Source            | Description                                                                                                                 |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **FlightRadar24** | Automatically detected by flight tracking                                                                                   |
| **App (Manual)**  | Crew confirmed via the mobile app                                                                                           |
| **App (GPS)**     | Detected by GPS on the crew's device                                                                                        |
| **Inferred**      | Schedule-based fill on stalled rotations (only when FR24 or crew evidence exists on the booking) — shown as **(estimated)** |
| **Auto run**      | Timetable-driven scheduled departures — shown as **(estimated)**                                                            |

{% hint style="info" %}
**Crew input always takes priority.** If a crew member confirms a departure or arrival time via the mobile app, that time takes precedence over any automatic tracking data.
{% endhint %}

***

## Automatic Flight Tracking

When Flight Tracking is enabled in **Settings → Integrations**, AeroQuote automatically detects flight events using FlightRadar24:

### Departure Detection

* Detects ground movement (block off) when the aircraft begins taxiing
* Records departure when the aircraft becomes airborne
* Monitoring begins 5 minutes before the scheduled departure

### In-Flight Tracking

* Live position updates with altitude, speed, and heading
* ETA updates as the flight progresses
* Position trail visible on the Flights Dashboard map

### Arrival Detection

* Detects arrival when the aircraft lands at the destination airport
* Records the full flight track for your records after landing

{% hint style="success" %}
**No crew input needed.** Flight tracking works automatically using the aircraft registration or flight number — your crew can focus on the flight while AeroQuote handles the status updates.
{% endhint %}

***

## Manual Status Updates

Crew can also update flight status manually via the mobile app:

1. Open the booking in the AeroQuote mobile app
2. Tap the flight leg
3. Tap to confirm departure or arrival
4. Timestamp is recorded immediately

Manual updates from the app are also available for ETA changes when conditions change in flight.

***

## Status on the Dashboard

The **Flights Dashboard** provides a real-time operations view:

* **Live flight map** — Aircraft positions with registration labels and position trails
* **Booking cards** — Altitude, speed, ETA, and check-in progress for active flights
* **Activity feed** — Status changes stream in as they happen with their source
* **Summary cards** — Count of in-progress, upcoming, and ground time bookings

The dashboard auto-refreshes and is designed for wall-mounted displays or ops room screens.

***

## Status History

Every status change is recorded with:

* What changed
* When it changed
* The source (FlightRadar24, crew app, etc.)
* The timestamp of the event

View the full audit trail in the [Amendments](amendments.md) section.

After a completed booking that is not scheduled, the **Status** tab also shows the **Flight summary** card: **Awaiting crew confirm** or **Confirmed and locked**, Hobbs, the four times, and **Reopen summary** for office staff with edit permission. See [Flight summary after a completed flight](flight-summary.md).

***

## Tips

{% hint style="success" %}
**Enable Flight Tracking** — Automatic status updates via FlightRadar24 mean less manual work and more accurate records. Enable it in Settings → Integrations.
{% endhint %}

* Assign aircraft registrations or flight numbers on bookings so flight tracking can identify your flights
* Crew can override any automatic tracking data from the mobile app
* The completion email is sent after the flight summary is confirmed, and resent if the summary is reopened and confirmed again — see [Flight summary after a completed flight](flight-summary.md) and [Sending Confirmations](sending-confirmations.md#automatic-booking-completion-email)

***

## Next Steps

* [Flight Tracking](flight-tracking/) — Full guide: configuration, FR24 detection, multi-leg inference, completion vs expiry
* [Flights Dashboard](bookings-dashboard.md) — Live ops map
* [Amendments](amendments.md) — View full change history
* [Flight summary after a completed flight](flight-summary.md) — Review, confirm and reopen the summary
* [Sending Confirmations](sending-confirmations.md) — Customer communications and completion emails
