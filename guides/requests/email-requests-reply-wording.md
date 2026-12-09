---
description: >-
  How to write your own intro and sign-off for the automatic reply to emailed
  charter requests, the placeholders you can use (including the quote link),
  and who can change the wording.
---

# Email requests: reply wording

When AeroQuote reads a charter request that arrives by email, it prepares a reply to the person who sent the request. The **Reply wording** section on the **Email requests** page lets you write your own **intro** and **sign-off** for that reply.

## Where to find it

Open the **Email requests** page and look for **Reply wording**, just under the reply switches in **Quoting rules**.

There are two boxes:

* **Intro**: your opening text, shown below the greeting and **above the quote details**.
* **Sign-off**: your closing text, shown **below the quote details** and the closing line about replying.

Choose **Save reply wording** to apply your changes. Changes apply to replies composed after you save. Replies that were already prepared keep their wording.

## Blank means the standard wording

If you leave a box blank, that part of the reply keeps the standard wording, unchanged:

* **Intro**: "Thank you for your enquiry. We have read your request and have quoted based on the detail below."
* **Sign-off**: "Kind regards," followed by your company name.

**Use the standard wording** clears both boxes and saves, so the reply goes back to the standard wording.

Nothing changes unless you edit a box.

## Placeholders

You can type these placeholders in either box. They are filled in when the reply is composed:

| Placeholder | What it fills in |
| --- | --- |
| `{customer_first_name}` | The requester's first name, when it is known. If it isn't known, it is left out, so "Hi {customer_first_name}," reads "Hi,". On a forwarded request the name on the email is the forwarder's, so the first name is left out. |
| `{operator_name}` | Your company name. |
| `{sender_name}` | The name the reply is sent from. |
| `{quote_link}` | The customer link to the quote the reply is about. |

**When the quote link is left out:** `{quote_link}` is left out, together with the space before it, when the reply doesn't offer a quote. That includes a request that couldn't be planned and a request whose connection timing can't be met. It is also left out of replies that price each day separately (see [Email requests: price each day separately](email-requests-price-each-day.md)), because that one reply covers a quote for each day.

Anything else you type in braces stays as written. The wording is plain text only: it is sent exactly as typed, and it is never run as code or treated as formatted text.

## Preview

A **Preview** under the boxes shows how your intro and sign-off will read, using a sample name and a sample quote link. It updates as you type. The itinerary and options are shown as a placeholder line.

## What stays the same

Your wording replaces only the intro and the sign-off. These parts of the reply are not changed:

* The greeting at the top ("Good morning,", "Good afternoon," or "Good evening,", based on the time of day in your time zone).
* The itinerary, the options and their prices.
* The closing line inviting the requester to reply.
* The short **holding reply** ("We've received it and are reviewing it…") sent when a request is held for review. It always uses its standard wording.

Some replies add a sentence that explains the situation, for example that a connection timing can't be met. Your intro goes before that sentence, so it is never lost.

## Who can change the wording

Anyone who can open the Email requests page can see the wording. To change it, you need the **edit settings** permission. Without it, the boxes are read-only.

Every change is recorded, with the wording before and after.
