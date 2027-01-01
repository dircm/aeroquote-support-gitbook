---
description: >-
  View, edit, and manage individual cost line items on your quotes and
  estimates.
---

# 🆕 Cost Management

AeroQuote now gives you full visibility and control over every cost that makes up a quote. Each flight, ground time, and option displays an itemised cost breakdown that you can expand, edit, and customise — starting from the estimate stage, before a quote is even created.

***

## What's New

Previously, flight costs were summarised as a single total. With this update:

* Every cost is displayed as its own **line item** (flight costs, landing charges, parking charges, fuel uplifts, per-passenger charges, and more)
* Cost breakdowns are available at the **estimate stage** — before a quote is created
* The **Add Cost Wizard** lets you add landing charges, parking charges, ground time, fuel uplift (with supplier pricing), or custom costs
* **Fuel uplift** costs can be calculated from airport fuel supplier data with live pricing and discount display
* You can **toggle individual costs** on or off without deleting them
* You can **edit amounts** on any cost item
* You can **control customer visibility** — choose exactly which costs appear on customer quotes and PDFs
* **Flight Cost breakdown** — click to expand and see individual sector charge calculations
* You can **remove ferry flights** from estimates
* **Per-passenger charges** are now shown as a separate line item
* **Ground time charges** now appear as a separate row between flights in the itinerary
* Cost breakdowns carry through from **estimates to quotes to bookings** automatically
* **Automatic price updates** — for aircraft using margin-based pricing, the option price recalculates automatically when you change costs

{% embed url="https://vimeo.com/1175398570?share=copy&fl=sv&fe=ci" %}

***

## Estimate-Stage Cost Breakdown

Cost breakdowns are now visible at the estimate stage — on both the **Requests** page and the **Quote Builder** — before a quote is created.

### Viewing Flight Costs on Estimates

When you calculate estimates for a request (for the aircraft you have **added**), each aircraft option shows all charter and ferry flights with an expandable cost breakdown:

<figure><img src="../../.gitbook/assets/costs_intro.png" alt=""><figcaption></figcaption></figure>

1. Go to **Requests** and open a request
2. Add your flight details and let the estimates calculate
3. Under each aircraft, click the flight summary row (e.g. "3 flights — $16,533 total cost") to expand
4. Each flight is listed with its type (Charter or Ferry), route, departure time, and duration
5. Click the cost summary bar <img src="../../.gitbook/assets/Screenshot 2026-03-17 at 5.09.33 pm.png" alt="" data-size="original">on any flight (e.g. "2 costs — $4,343") to expand individual cost items

Each cost item shows:

* A colour-coded **type badge** (Flight Cost, Landing Charge, Parking Charge, Per Passenger Charge, etc.)
* The cost **name** and **amount**
* A **toggle** to include or exclude the cost from the total

Option-level charges (day charges, overnight charges) appear in a separate section below the flights.

### Editing Costs at the Estimate Stage

You can edit, add, toggle, and delete costs before generating a quote:

* **Edit**: Click the pencil icon ![](<../../.gitbook/assets/Screenshot 2026-03-17 at 5.13.34 pm.png>)on any cost item to change its name or amount
* **Add**: Click **Add cost** ![](<../../.gitbook/assets/Screenshot 2026-03-17 at 5.14.40 pm.png>) to create a custom cost item on any flight
* **Toggle**: Click the check/minus icon ![](<../../.gitbook/assets/Screenshot 2026-03-17 at 5.15.44 pm.png>) to include or exclude a cost
* **Delete**: Click the trash icon on custom (non-system) cost items

All changes update the aircraft option's total cost in real time. If the aircraft uses margin-based pricing, the option price is also recalculated automatically and you'll see a notification showing the old and new price. When you generate a quote, your edited costs carry through to the quote's cost items.

{% hint style="info" %}
If you change the charter flights (add, remove, or modify a route), the estimates recalculate from scratch and any cost edits will be reset.
{% endhint %}

### Removing Ferry Flights

On **Requests**, **Quote Builder**, and **flight builder**, **Automatically add repositioning (ferry) flights for Aircraft with a homebase** is **on** by default, so estimates can include homebase positioning. Turn the toggle **off** to skip those ferries entirely. When ferries are present, you can still remove them from an expanded estimate:

1. Expand the flights under an aircraft option
2. Find a ferry flight (marked with an amber **Ferry** badge)
3. Click the **X** button on the right side of the ferry flight row ![](<../../.gitbook/assets/Screenshot 2026-03-17 at 5.17.42 pm.png>)
4. The ferry flight is removed and all totals (cost and ferry time) update immediately

{% hint style="warning" %}
With the auto-add toggle **on**, removed ferry flights can reappear if estimates are recalculated (e.g. when you add or change a charter flight). Turn the toggle **off** if you want charter-only estimates without homebase positioning.
{% endhint %}

### Per-Passenger Charges

If an aircraft has per-passenger sector charges configured, these appear as a separate **Per Passenger Charge** line item on each charter flight — on estimates, the quote **Options** cost list, and the quote **Summary** step — rather than being hidden inside the Flight Costs total.

The amount is shown on the right. The calculation (rate × passengers, and the sector) appears as an explanation under the line.

If the aircraft has **more than one** per-passenger cost (for example a segment fee and a security fee), every explanation is listed under the same **Per Passenger Charge** row. The amount is the total of those fees. Flight Costs is reduced by that total so the sector is not counted twice.

{% hint style="info" %}
Per-passenger charges stay **hidden from the customer** until you turn on the eye icon for that line. See [Customer Visibility](#customer-visibility).
{% endhint %}

***

## Viewing Cost Breakdowns on Quotes

### On a Flight Item

Each flight item in your quote now has an expandable cost section.

1. Open a quote and navigate to the **Options** tab
2. Find a flight item card
3. Click the cost summary bar (e.g. "3 costs — $1,250") to expand

<figure><img src="../../.gitbook/assets/Screenshot 2026-03-17 at 5.19.29 pm.png" alt=""><figcaption></figcaption></figure>

When expanded, you'll see each cost line item:

| Column     | Description                                            |
| ---------- | ------------------------------------------------------ |
| **Name**   | The cost type (e.g. "Flight Costs", "Landing Charges") |
| **Amount** | The cost in your operator currency                     |
| **Toggle** | Include or exclude this cost from the total            |

### Flight Cost Breakdown

The **Flight Costs** line item rolls up an aircraft's sector charges (hourly rates, per-landing fees, distance charges, and similar) into a single total. Per-passenger aircraft costs are **not** inside this total — they have their own line (see [Per-Passenger Charges](#per-passenger-charges)).

To see what makes up Flight Costs:

1. Click the **Flight Costs** row in the cost list
2. The individual charge calculations expand below, showing each charge name, rate, and how it was calculated (e.g. "Charter (A$200.00 per hour \* 2:30) = A$500.00")
3. The item count shows next to the name (e.g. "Flight Costs (3)")

If a **minimum sector charge** is configured on the aircraft and the calculated sector cost is below that floor, the breakdown includes **Minimum charge applied** with the minimum amount. The underlying charge lines still appear so you can see what was calculated before the minimum was used.

{% hint style="info" %}
If you mark **Flight Costs** as visible to the customer, the individual charge breakdown also appears on the customer quote page and in PDF quotes.
{% endhint %}

### On an Option

Option-level costs (day charges, overnight charges, and custom charges) appear in a separate cost section above the flight items within the option.

<figure><img src="../../.gitbook/assets/general option costs.png" alt=""><figcaption></figcaption></figure>

***

## Adding Costs with the Add Cost Wizard

Click **Add Cost** at the bottom of any cost list to open the Add Cost Wizard. The wizard guides you through creating different types of cost items.

<figure><img src="../../.gitbook/assets/Screenshot 2026-03-19 at 11.32.26 am.png" alt=""><figcaption></figcaption></figure>

### Cost Types Available

When adding costs to a **flight item**, you can choose from:

| Type                   | Description                                                               |
| ---------------------- | ------------------------------------------------------------------------- |
| **Landing Charge**     | Landing fees at the arrival airport                                       |
| **Parking Charge**     | Parking or hangarage charges                                              |
| **Ground Time Charge** | Charge for time on the ground between flights                             |
| **Fuel Uplift**        | Fuel uplift at the arrival airport (with supplier lookup or manual entry) |
| **Other Cost**         | A custom cost with any name and amount                                    |

When adding costs to an **option** (General Option Costs), only **Other Cost** is available — flight-specific costs like fuel and landing charges belong on individual flights.

General Option Costs have the same **eye icon** as flight costs. Mark one as visible and it appears in the **Included Costs** section of the customer's quote page and in the quote PDF. See [Customer Visibility](#customer-visibility).

### Adding a Landing, Parking, or Ground Time Charge

1. Click **Add Cost** → select the charge type
2. The name is auto-filled (e.g. "Landing Charges") — you can customise it
3. Enter the amount
4. Click **Save**

### Adding a Fuel Uplift

If the arrival airport has fuel supplier pricing data in the system:

1. Click **Add Cost** → select **Fuel Uplift**
2. The airport is shown automatically
3. Select a **fuel type** from the dropdown — this lists fuel types available from suppliers at that airport
4. **Supplier cards** appear showing each supplier's brand, current price per unit, any discounts, and when the price was last updated
5. Select a supplier, enter the **fuel amount** and **unit** (Litres, Gallons, etc.)
6. Advance to the **Review** step — the calculated cost is shown as `amount × price/unit = total`
7. The cost name is auto-generated (e.g. "Fuel Uplift — Shell @ YSSY") — customise if needed
8. Click **Save**

If no fuel suppliers are found at the airport, or you prefer to enter the cost directly:

1. The wizard shows a **manual entry** toggle (auto-enabled when no suppliers exist)
2. Enter the fuel cost amount and name directly
3. Click **Save**

The fuel cost item is created with the correct **Fuel Uplift** type and all supplier/pricing metadata is stored for audit purposes.

{% hint style="info" %}
Fuel uplift is available for the **arrival airport** of each flight. The fuel amount must be entered manually — automatic fuel burn calculation based on flight duration is planned for a future update.
{% endhint %}

### Adding an Other Cost

1. Click **Add Cost** → select **Other Cost**
2. Enter a **name** (e.g. "Handling Fee", "De-icing") and **amount**
3. Click **Save**

{% hint style="info" %}
Custom costs you add are marked differently from system-generated costs. You can edit or delete custom costs at any time. System-generated costs can be toggled off but not deleted.
{% endhint %}

***

## Editing a Cost Amount

1. Expand the cost breakdown
2. Click the amount field on any cost item
3. Enter the new amount
4. The total recalculates automatically

{% hint style="warning" %}
Editing a system-generated cost (like landing charges) will override the calculated value. If you recalculate the flight, the system value will be restored.
{% endhint %}

{% hint style="info" %}
For margin-based aircraft, the option price will automatically update to reflect the new cost. You'll see a notification with the old and new price.
{% endhint %}

***

## Toggling Costs On or Off

{% embed url="https://screen.studio/share/OE3ifCBW" %}

Each cost item has a toggle to include or exclude it from the total:

1. Expand the cost breakdown
2. Click the toggle next to any cost item
3. The flight and option totals update immediately

This is useful when you want to:

* Temporarily exclude a cost for a special quote
* See the impact of individual costs on the total
* Keep a cost on record without including it in the price

***

## Customer Visibility

You can control which cost items are visible to your customers on their quote page and PDF. By default, all costs are **hidden** from customers — the customer only sees the **total price**.

### Toggling Customer Visibility

The eye toggle works on flight cost items and on **General Option Costs**.

1. Expand the cost breakdown on a flight item, or open the **General Option Costs** list on an option
2. Hover over a cost item to reveal the **eye icon** ![](../../.gitbook/assets/hide.png)
3. Click the eye icon to toggle visibility:
   * **Blue eye** — visible to the customer (icon stays visible persistently)
   * **Grey eye-slash** — hidden from the customer (icon appears on hover only)

### What the Customer Sees

When one or more cost items are marked as visible, an **Included Costs** section appears on the customer's quote page, as its own section on each option card. Visible flight costs are listed under each flight's route, followed by any visible General Option Costs. This section shows only the costs you've chosen to share, with each cost's name and amount.

The same visible costs are itemised in the **quote PDF**, under each option before the option total.

### Turning the Cost Breakdown Off

The **Cost breakdown (quotes only)** setting under **Settings → Customer Pages** (Element visibility) controls the Included Costs on both the quote page and the PDF. It is on by default. When it is off, customers see no itemised costs anywhere, even for costs marked visible.

<figure><img src="../../.gitbook/assets/Screenshot 2026-03-17 at 8.43.17 pm.png" alt=""><figcaption></figcaption></figure>

{% hint style="info" %}
Customer visibility only controls what is **displayed** to the customer. Hidden costs are still included in the total cost — they are not excluded from costings.
{% endhint %}

{% hint style="success" %}
**Use visibility strategically** — Share costs like landing charges or fuel uplift to justify your pricing, while keeping internal costs like maintenance reserves private.
{% endhint %}

### Visibility on PDFs

The same visibility rules apply to quote PDFs. Only cost items marked as visible will appear on the generated PDF, regardless of which PDF variant you use.

***

## Automatic Price Recalculation

When you edit costs on a quote option that uses a **margin-based** aircraft, AeroQuote automatically recalculates the option price using the aircraft's configured margin percentage.

### How It Works

1. You add, edit, toggle, or delete a cost item on a flight or option
2. The option's total cost updates
3. If the aircraft has a **price margin** configured (not hourly rates), the price recalculates: **price = cost + (cost × margin%)**
4. A notification appears showing the previous price and the new price

### When It Doesn't Apply

* **Hourly-rate aircraft** — Price is based on flight duration, not costs, so it doesn't change when costs are edited
* **Cost overridden** — If you've manually overridden the option cost, neither cost nor price will auto-recalculate
* **Manual price edits** — Only automatic cost changes trigger recalculation; editing the price directly in the option modal works as before

{% hint style="info" %}
The margin percentage used comes from the aircraft's pricing configuration. To change it, go to **Aircraft → Costings** and update the price margin.
{% endhint %}

***

## Ground Time Charges

Ground time charges represent the cost of the aircraft waiting on the ground between flights. These appear as separate rows in the itinerary between consecutive flights.

### How Ground Time is Calculated

1. AeroQuote calculates the time gap between one charter flight's arrival and the next charter flight's departure
2. The ground time charge is looked up from the aircraft's sector charges
3. A single-rate charge is **hourly rate x (ground time minutes / 60)**. A tiered charge walks the waiting-charge tiers for that gap. See [Cost Types](../aircraft/cost-types.md#ground-time)
4. Quote and trip-builder lines show **Tiered rates** when the charge uses tiers

### Setting Up Ground Time Rates

To configure ground time charging for an aircraft:

1. Go to **Aircraft** from the sidebar
2. Click on an aircraft
3. Navigate to the **Costings** tab
4. Add a **Ground Time** sector charge with an hourly rate, or turn on **Use tiered waiting charges**

{% hint style="info" %}
If no ground time rate is configured for an aircraft, no ground time charges will appear.
{% endhint %}

***

## Cost Summary View (Operators)

The **Summary** step of the quote builder shows a complete cost breakdown for each option:

* Option-level costs (day charges, overnight charges, custom charges)
* Per-flight cost breakdowns with all line items, including **Flight Costs**, **Landing Charges**, **Parking Charges**, and **Per Passenger Charge** where they apply
* Explanations under each line (hourly rates, airport fees, per-passenger calculations, and **Minimum charge applied** when a sector minimum is used)
* Ground time charges between flights
* Total sector cost per flight and total cost per option

Use Summary to confirm amounts such as a per-passenger segment fee are visible as their own line before you send.

***

## Costs in Bookings

When a quote is converted to a booking, all cost items are automatically copied:

* Flight cost items carry over to the booking flight items
* The same cost breakdown is available on the booking side
* You can view costs on the booking for reference

***

## Tips

{% hint style="success" %}
**Use the cost breakdown to verify quotes** — Before sending a quote to a customer, expand the costs on each flight to make sure landing charges, fuel, and other costs look correct.
{% endhint %}

* Add custom costs for items not automatically calculated (handling fees, permits, catering)
* Toggle off costs you've negotiated away rather than deleting them — you'll have a record if you need to add them back
* Check ground time charges on multi-leg trips to make sure the wait time costs are reasonable
* The option total always reflects only the costs that are toggled "on"
