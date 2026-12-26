---
description: Configure negotiated fuel pricing for accurate cost estimates.
---

# ⛽ Fuel Discounts

The Fuel Discounts tab lets you set up your negotiated fuel pricing. AeroQuote uses these discounts when calculating flight costs, ensuring your quotes reflect your actual fuel expenses.

---

## Accessing Fuel Discounts

1. Go to **Settings** from the sidebar
2. Click the **Fuel Discounts** tab

---

## Types of Fuel Discounts

AeroQuote supports two types of fuel discounts:

### 1. Brand Discounts

Discounts negotiated with specific fuel brands (e.g., Air BP, Avfuel, Shell).

- Applies at any airport where that brand operates
- Set as a percentage or fixed amount per gallon/liter

### 2. Airport Discounts

Discounts at specific airports, regardless of fuel brand.

- Useful for home-base or frequently used airports
- Overrides brand discounts if both apply

---

## Adding a Brand Discount

1. Click **Add Brand Discount**
2. Select the fuel brand from the dropdown
3. Enter the discount:
   - **Percentage** — e.g., 5% off posted prices
   - **Fixed Amount** — e.g., $0.20 off per gallon
4. Click **Save**

---

## Adding an Airport Discount

1. Click **Add Airport Discount**
2. Search for and select the airport
3. Enter the discount amount
4. Click **Save**

---

## How Discounts Apply

When AeroQuote calculates fuel costs:

1. Looks up the posted fuel price at the airport
2. Checks for an **airport-specific discount** first
3. If none, checks for a **brand discount** at that airport
4. Applies the best available discount

{% hint style="info" %}
Airport discounts take priority over brand discounts. This lets you set specific deals at your most-used airports.
{% endhint %}

---

## Managing Discounts

### Editing a Discount

1. Find the discount in the list
2. Click **Edit**
3. Update the values
4. Click **Save**

### Removing a Discount

1. Find the discount
2. Click **Delete**
3. Confirm removal

---

## Tips

{% hint style="success" %}
**Review quarterly** — Fuel contracts often change. Update your discounts when you renew agreements or negotiate new deals.
{% endhint %}

- Add brand discounts for your major fuel card programs
- Add airport discounts at your home base and regular destinations
- Check that discounts are applying correctly by reviewing quote cost breakdowns

Fuel stops on email-request drafts use **Base fuel price**, **Fallback airport**, and **Airport fuel** overrides on **Settings → Account Settings** when fuel and payload profiles are on. See [Choosing a fuel stop for an email request](../requests/email-requests-fuel-stops.md).
