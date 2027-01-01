---
description: How AeroQuote detects block off, departure, in-flight position, arrival, and saved tracks via FlightAware.
modules_all: [bookings, flight_tracking]
---

# Automatic Detection (FlightAware)

When flight tracking is enabled, AeroQuote uses FlightAware alerts for block off, departure, ETA, arrival and on block, and updates the live position about every **two minutes** while a leg is airborne. Detection runs in the background — no crew action required unless you want to confirm a pushed notification.

---

## Timeline of a single leg

```mermaid
flowchart LR
    A[Scheduled] --> B[Block Off]
    B --> C[Departed]
    C --> D[In flight]
    D --> E[Arrived]
    E --> F[Block On]
    F --> G[Track saved]
```

| Event | How it is detected |
| --- | --- |
| **Block off** | Ground movement: speed above taxi threshold, low altitude, at or near departure airport |
| **Departed** | Aircraft becomes airborne; takeoff time comes from the FlightAware alert when available |
| **In-flight position** | Live lat/lng, altitude, speed, heading — stored every ~2 min while leg is in progress |
| **ETA updates** | FlightAware ETA written as the flight progresses |
| **Arrived** | Near destination, or FlightAware reports the landing, or the aircraft disappears from the feed late in the leg |
| **Block on** | Estimated ~10 minutes after arrival if crew do not record it manually (background job) |
| **Track saved** | FlightAware track fetched after arrival — powers itinerary maps |

---

## Departure monitoring window

AeroQuote starts looking for departures from shortly before scheduled time through several hours after — and continues watching **stalled rotation legs** (multi-leg bookings in Ground Time) for up to **two days** after a leg's scheduled departure.

Legs whose departure was **inferred** from the schedule stay in this watch too — if FlightAware later detects the aircraft, the estimated time is replaced with the **real takeoff time** from the flight record.

### Mid-leg coverage recovery

In remote areas ADS-B coverage often **starts mid-route**. When FlightAware first shows an aircraft clearly **between** the leg's departure and arrival airports (but not at the gate), AeroQuote:

1. Stores the live position
2. Estimates the departure time from progress along the route
3. Records **Departed** with source **FlightAware**

This prevents a leg from staying blank when the aircraft departed but was never seen on the ground at the origin.

---

## In-flight polling intensity

| Situation | Polling behaviour |
| --- | --- |
| **Flights Dashboard or Flight Board open** | Full position trail every ~2 minutes |
| **No ops display open** | Lighter polling — ETA milestones and arrival checks only |

Opening the [Flights Dashboard](../../dashboard/bookings-dashboard.md) signals that your team wants live trails on the map.

---

## Arrival when coverage drops

If the aircraft vanishes from FlightAware late in the leg (common approaching remote strips), AeroQuote may record arrival when:

* The feed has no position for several consecutive polls **after** most of the planned duration has elapsed, **and**
* Earlier FlightAware positions exist on that leg

The arrival time defaults to the last known position timestamp.

---

## Notifications

| Event | Mobile notification |
| --- | --- |
| **Departure** | Visible push — crew confirm or adjust |
| **Arrival** | Visible push — crew confirm or adjust |
| **Block off (FlightAware)** | Silent sync — app refreshes |
| **ETA update (FlightAware)** | Silent sync — app refreshes |

Crew-confirmed times from the app **lock** that milestone — later FlightAware updates will not overwrite them.

---

## Saved flight tracks

After FlightAware arrival detection, AeroQuote fetches the complete track (retries if FlightAware has not finished processing). When saved:

* **Track Saved** badge appears on the Status tab
* Itinerary and dashboard maps show the **actual path flown**
* Mobile **track** API serves points to the app map

Straight-line planned routes are replaced on list views once `track_saved` is set.

---

## Estimated positions (scheduled flights)

On **scheduled routes** with **Auto run departures** enabled, AeroQuote can draw a simulated straight-line track between airports when FlightAware has not reported a position in the last few minutes. These points are labelled **(estimated)** on the Flight Board and dashboard.

Charter bookings do not use auto-run simulation; they rely on FlightAware, crew GPS/manual updates, or [inferred milestones](multi-leg-rotations.md) when a rotation stalls.

---

## Manual and GPS sources

Crew can always:

* Confirm block off, departure, arrival, block on manually
* Log GPS positions during flight (useful without ADS-B)
* Set or update ETA and ETD from the app

See [Flight Status (Mobile)](../../mobile-app/flight-status.md).

---

## Next steps

* [Multi-leg Rotations](multi-leg-rotations.md) — Sequencing, Ground Time, inference, expiry
* [Booking Status](../booking-status.md) — Status tab in the booking UI