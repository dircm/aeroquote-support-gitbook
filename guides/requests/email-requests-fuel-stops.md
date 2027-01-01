---
description: >-
  Choose a fuel stop on an email-request draft when a sector cannot be flown
  as planned, then confirm so the draft is split, repriced, and the reply is
  rebuilt.
---

# Choosing a fuel stop for an email request

When fuel and payload profiles are on, AeroQuote can flag a sector on an email-request draft that needs a fuel stop. You choose the stop on the draft. Confirming splits and reprices the draft and rebuilds the reply. Nothing is sent.

{% hint style="info" %}
Available when enabled for your operator. Contact AeroQuote support to enable it.

Fuel stops also need fuel and payload profiles. Turn on **Use fuel and payload profiles when quoting** under **Settings → Account Settings**.
{% endhint %}

See [Email requests](email-requests.md) for the review queue.

***

## Airport fuel settings

On **Settings → Account Settings**, with fuel and payload profiles on:

### Base fuel price

Enter **Base Avgas price** and **Base Jet A-1 price** in AUD per litre. A price entered here is what you pay at base. It is used before posted airfield prices when AeroQuote compares a fuel stop with base.

Leave both blank to use the aircraft's home-base posted price, then the **Fallback airport**.

### Fallback airport

**Fallback airport** is the airport used when no base price and no home-base posted price are available. Until you choose another airport, the fallback is Darwin (YPDN).

### Airport fuel

**Airport fuel** lets you confirm Avgas and Jet A-1 for strips you use, enter a price when the posted price is missing or wrong, and set **Stop priority**:

| Priority | Effect on suggestions |
| --- | --- |
| **Preferred** | Ranked ahead of normal stops |
| **Normal** | Default |
| **Avoid** | Ranked after normal stops |

Save with **Save airport fuel**.

***

## Fuel availability

For each airport and grade, AeroQuote uses this order:

1. Your **Airport fuel** override (Yes or No). Unknown falls through
2. A supplier record for that grade
3. ERSA, when neither of those decides the grade

ERSA "no fuel" and the wrong grade are left out. ERSA fuel whose grade is unconfirmed is not suggested. ERSA "by arrangement" can be suggested and keeps that label.

***

## Fuel carry-forward

On a rotation, leftover fuel from one leg is carried into the next. The fuel-stop picker shows **Carry-forward fuel** for each sector: starting fuel, remaining fuel, any uplift, and whether remaining fuel is below the minimum landing fuel.

A later sector can need a stop because earlier legs used the tanks down, even when that sector would have been fine on its own.

***

## Choose a fuel stop

When a sector needs a stop, the draft shows **Fuel stop needed** and **Choose fuel stop**.

1. Click **Choose fuel stop**
2. Review **Suggested fuel stops**. Each suggestion shows the airport, priority, detour, extra cost when known, and fuel status
3. Use the **Route map**. Preferred stops are green, normal stops blue, and avoid stops amber. Hover or select a stop to preview the split
4. If the list is empty, search for an airport, including a small or custom strip
5. Select the stop

If the strip's fuel is unconfirmed or the wrong grade, add a note before you confirm.

### Customer fuel surcharge

**Customer fuel surcharge** is optional and unticked by default. Tick it to add the difference between the stop price and the base price, times the uplift, to the customer price. When the fuel price is unknown, the box stays disabled.

### Confirm

Click **Add fuel stop**. If the reply was edited by hand, the button reads **Overwrite reply and add stop**.

Confirming:

* splits the flagged sector
* reprices the draft
* rebuilds the stored reply

Nothing is sent.

{% hint style="info" %}
Drafts that were planned before fuel and payload profiles were on may need **Re-run** before **Fuel stop needed** and ranked suggestions appear.
{% endhint %}

***

## Mark reviewed

**Mark reviewed** stays unavailable until a required fuel stop is chosen. The draft says **Mark reviewed is unavailable until a fuel stop is chosen.**

After the stop is confirmed, you can mark the draft reviewed as usual.

***

## Related guides

* [Email requests](email-requests.md)
* [Fuel Discounts](../settings/fuel-discounts.md)
* [Add a stop between two airports](../quotes/add-a-stop-between-two-airports.md)
