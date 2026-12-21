---
modules: [rfq]
---

# Sending Request For Quotes

Once you have generated a Quote with an External Aircraft, the RFQs are created automatically (see [creating-a-request-for-quote.md](creating-a-request-for-quote.md "mention")).

All newly generated Quotes open the Quote Details page. A window asks whether you would like to send all the RFQs to all the [External Operators](../external-operators/) immediately.

<figure><img src="../../.gitbook/assets/image (4) (1).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**Send All Now** sends live emails immediately to the External Operators on this quote. That includes test quotes and test RFQs — AeroQuote does not hold these as drafts, and there is no separate test send.

Before you click **Send All Now**, confirm the departure and arrival airports on every leg of the route. Sending individually from the **Request for Quotes** page is live in the same way.
{% endhint %}

Clicking **Send All Now** emails every External Operator associated with the External Aircraft you selected in the Quote building process.

<figure><img src="../../.gitbook/assets/image (10).png" alt="" width="375"><figcaption><p>Sample email sent to an External Operator</p></figcaption></figure>

If more than one aircraft is associated with the same External Operator, the RFQs are bundled into the same email to that operator.

You may also send the RFQs individually from the **Request for Quotes** page.

## What happens when you send

* Professional emails are sent to external operators
* Multiple requests to the same operator are combined into one email
* Each email includes the flight details, passenger counts, aircraft specifications, and any included FBO information
* External operators receive a secure link to respond on an online page
