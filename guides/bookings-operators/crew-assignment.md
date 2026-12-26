---
description: Assign pilots and crew to flights.
modules: [bookings]
---

# 👨‍✈️ Crew Assignment

The Crew section lets you assign pilots, co-pilots, and cabin crew to each flight in a booking. Keep track of who's flying what.

***

## Accessing Crew Assignment

1. Go to **Flights** from the sidebar
2. Click on a booking
3. Navigate to the crew assignment area (often within Itinerary or a dedicated Crew tab)

***

## Prerequisites

Before assigning crew, you need staff members set up:

{% content-ref url="../staff/" %}
[staff](../staff/)
{% endcontent-ref %}

Staff members marked as crew-eligible will appear in the crew selection.

***

## Assigning Crew to a Flight

### Step 1: Select the Flight Leg

Choose which flight leg you're assigning crew to.

### Step 2: Add Crew Members

| Role                        | Description                       |
| --------------------------- | --------------------------------- |
| **Pilot in Command (PIC)**  | Captain / primary pilot           |
| **Second in Command (SIC)** | Co-pilot / first officer          |
| **Cabin Crew**              | Flight attendants (if applicable) |

### Step 3: Select from Staff

Choose crew members from your staff list. The dropdown shows:

* Staff member name
* Their role/position
* Current availability (if scheduling is used)

### Step 4: Save

Confirm the crew assignment.

***

## Roster cautions

Staff Rostering is available when enabled for your operator. Contact AeroQuote support to enable it. When it is on, the **Crew** tab and the crew search show roster cautions next to the person. Amber is a warning, for approved leave or a published off or leave day that overlaps the flight. Blue is information, when someone included on the roster has no published duty covering that flight.

Roster cautions are advisory. You can still add the person and save the booking. They are independent of [Flight Time Limits](../ftl/README.md). See [Staff Rostering](../staff-rostering/README.md#crew-assignment-cautions).

***

## Multi-Leg Assignments

For trips with multiple legs, you can:

* **Same crew throughout** — Assign once, applies to all legs
* **Different crew per leg** — Mix and match for complex trips
* **Crew changes** — Handle crew swaps at intermediate stops

***

## Ground Crew

Ground crew are staff who support flights on the ground — handling baggage, coordinating ground services, or meeting aircraft — but are not part of the flight crew roster in the same way as pilots.

### Assigning Ground Crew

Ground crew are assigned on the booking **Crew** tab (and related flight assignment controls). They appear with a ground crew designation separately from air crew.

{% hint style="info" %}
Ground crew passenger check-in requires the v2 mobile app (April 2026+). Operators using the earlier version of the app should upgrade to enable this.
{% endhint %}

### Send itinerary to ground crew

**Send to Crew** includes **ground crew** as well as air crew. If only ground crew is assigned (common for some broker workflows), you can still open the crew itinerary preview and send the email, as long as they have an email address on file. See [Sending Confirmations](sending-confirmations.md).

***

## Crew Notifications

Assigned crew members receive:

* Access to the crew booking itinerary via **Send to Crew** (air and ground crew with email)
* Access to view booking details and download the flight manifest
* **Push notifications** via the mobile app for departure and arrival alerts (where applicable)

{% hint style="info" %}
Crew must have the AeroQuote mobile app installed to receive push notifications. Notifications are sent automatically when departures and arrivals are detected by flight tracking or confirmed by crew.
{% endhint %}

***

## Mobile App for Crew

Assigned crew can use the AeroQuote mobile app (iOS and Android) to:

* View upcoming flights with a countdown to departure
* Check in passengers manually or by scanning QR boarding passes
* Confirm departures and arrivals with timestamps
* Update ETAs from the field
* Record flight status even offline — data syncs when connectivity returns

All actions from the mobile app sync to the Flights Dashboard and your team in real time.

***

## Viewing Crew Across Bookings

To see a crew member's schedule:

1. Go to **Staff**
2. Select the crew member
3. View their assigned flights

Or use the **Fleet Timeline** on the Dashboard to see crew allocations visually.

***

## Changing Crew

If you need to swap crew:

1. Open the booking
2. Go to crew assignment
3. Remove the current crew member
4. Assign the replacement
5. Save changes

{% hint style="info" %}
Crew changes are tracked in the [Amendments](amendments.md) history.
{% endhint %}

***

## Tips

{% hint style="success" %}
**Assign early** — Confirm crew as soon as possible so they can plan accordingly.
{% endhint %}

* Check crew availability before assigning
* Consider duty time limits and rest requirements
* Note any aircraft type ratings needed
* Communicate changes promptly to affected crew

***

## Next Steps

* [Staff Management](../staff/) — Add crew members to your staff list
* [Booking Status](booking-status.md) — Track flight progress
* [Amendments](amendments.md) — View change history
