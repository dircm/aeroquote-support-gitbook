---
description: >-
  A flight's cost and price update automatically when you change its legs or
  extra items, with the original kept so you can revert or record an amendment.
modules: [bookings]
---

# Automatic cost and price updates

When you change the itinerary of a flight, AeroQuote now updates its **cost** and **price** for you, the same way a quote option's total follows its legs and items. You no longer have to retype the totals on the booking after adding a leg or swapping an aircraft.

This applies to charter flights. It does not apply to scheduled flights or tours, or to cancelled flights.

***

## What updates the cost and price

Go to **Flights**, open a flight and use the **Itinerary** tab. These changes update the cost and price:

* adding, editing or deleting a leg
* adding, editing or deleting a general item
* inserting a stop between two airports (**Insert a stop between:**)
* changing the aircraft on the **Booking Details** tab (**Change Aircraft**). Tick **Recalculate flight costs** in that window if you want sector costs, movement charges and parking recalculated for the new aircraft. That overwrites manual cost adjustments on the affected legs.

How it works out the new figures:

* **Cost** moves by exactly the change in the flight's own legs and general items. Cost lines that were never part of a leg or item, such as a manual edit to the base cost, are kept.
* **Price** moves by that change plus the aircraft's price margin. If the item has no aircraft margin (a general item, for example), the flight's current markup is used.
* A leg on another operator's aircraft in a split-aircraft flight does not change your cost or price, because that figure was agreed when the split was priced.
* Tax is recalculated.

Changes made in the mobile app or through the API do not update the cost and price. Only the web flight pages do.

***

## The notification

After an automatic change a message stays on screen until you click **OK**. It is titled **Booking cost and price updated** and shows the cost and price before and after, what changed, and the original figures. **View booking details** opens the **Booking Details** tab.

***

## Original cost and price

Before the first automatic change, AeroQuote keeps the flight's original cost and price. On the **Booking Details** tab, under **Base cost and price** (**Cost to you** and **Price for customer**), a note reads **Updated automatically from itinerary changes**. It shows the **Original cost**, the **Original price** and a list of the changes.

You need permission to edit bookings to use the two buttons:

* **Revert to original** puts the original cost and price back. The legs and items stay as they are. A message confirms **Original cost and price restored**.
* **Create amendment** records the difference as an amendment and puts the base cost and price back to the original, so the flight's total does not change. A message confirms **Amendment created**.

The same **Create amendment** button, with the original and current price, is at the top of the **Amendments** tab.

You can also tick **Create Amendment** when you save a leg or general item. The automatic change then becomes that one amendment instead of changing the base price, so it is not counted twice.

{% hint style="info" %}
You can still type over **Cost to you** and **Price for customer** on the **Booking Details** tab at any time.
{% endhint %}

***

## Next steps

* [Amendments](amendments.md)
* [Create a Flight from a Quote](create-a-booking-from-a-quote.md)
* [General Items](general-items.md)
