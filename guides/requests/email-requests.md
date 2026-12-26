---
description: >-
  Review draft quotes from emailed, pasted, and PDF charter requests, edit
  replies, and set how those requests are planned, priced, and answered.
---

# Email requests

**Email requests** reads charter requests that arrive by email and prepares draft quotes for your team to review. You can also paste a request or upload a PDF.

{% hint style="info" %}
Available when enabled for your operator. Contact AeroQuote support to enable it.
{% endhint %}

Anyone who can create quotes can open the page. Drafts wait on **Email requests** in the sidebar until someone reviews them.

***

## Open the list

1. Click **Email requests** in the sidebar
2. Use the tabs to filter the list:
   * **Needs review**
   * **Needs attention**
   * **Sent**
   * **All**

Each row shows a status pill. The statuses you will see most often are:

| Status | Meaning |
| --- | --- |
| **Holding reply sent** | A short holding reply went to the requester. The draft is still waiting for review |
| **Reply skipped** | No requester email was given, so no customer reply was drafted |
| **Reviewed** | A reviewer marked the draft reviewed |
| **Needs review** | The draft is waiting for a person to check it |
| **Sent** | The quote reply has been sent |

Open a row to review the source request, the draft quote, and the stored reply.

***

## Trip cards

Each trip on a request is a collapsible card. The header shows the trip, dates, route, passenger count, readiness, and status.

When a request has two or more trips, **Expand All** and **Collapse All** sit above the cards. A request with one trip opens expanded.

Expand a card to see the sectors, options, flags, the internal price breakdown, and the reply.

### Internal price breakdown

When a breakdown is stored, it appears on the card as **Internal price breakdown · stored, not sent**. Aircraft options are tabs. Each tab shows that option's cost items, calculated price, tax, and margin for your team. These costs stay on the draft. They are not written into the customer email.

### Reply

The reply opens in **Edit**. Use **Preview** to see the text or HTML that will go out. Prices and the greeting refresh when the reply is sent.

* **Save reply** stores your edits
* **Rebuild reply from quote** rebuilds the stored reply from the current quote
* **Mark reviewed** marks the draft reviewed. If a required fuel stop is still missing, **Mark reviewed** stays unavailable until a stop is chosen. See [Choosing a fuel stop for an email request](email-requests-fuel-stops.md)

***

## Reply languages

Customer replies can be composed in six languages: **English**, **Italian**, **French**, **German**, **Spanish**, and **Russian**.

AeroQuote matches the sender when the detected language is confident and is one of those six. Otherwise it uses the operator default reply language. A reviewer can override the language on the draft with **Reply language**.

Online quotes, PDFs, and the review screens stay in English.

On **Settings** → **Replies**, set **Default reply language** and choose **Match the sender when the language is clear** or **Always use the default reply language**.

***

## Paste or upload a request

You can create a draft from text or a PDF without waiting for an inbound email.

* On **Email requests**, open **Paste / upload request**
* On **Quotes**, click **New from text / PDF**

Paste the request or upload a PDF. You can add an optional requester email, name, and subject. Click **Create draft quote**.

Manual submissions never auto-send. When you give a requester email, a reply is drafted and stored. Nothing is sent from this form.

If one draft quote can be created, that quote opens. If the request needs a person, you land on **Email requests** to review it.

***

## Settings

Click **Settings** on the **Email requests** page. The **Email request settings** dialog has five tabs:

| Tab | What you set |
| --- | --- |
| **Fleet and aircraft** | Which aircraft automated quotes may offer, ranking, options per quote, and the positioning cap |
| **Planning rules** | Ground stay, payload weights, and related planning choices |
| **Pricing** | Price rounding and block-speed pricing |
| **Replies** | Reply switches, PDF style, reply wording, and reply language |
| **Automatic sending** | Sending status, the automatic-send switch, and the confidence minimum |

You need the **edit settings** permission to change these. Changes apply to new requests and re-runs.

Fuel stops on a draft also need fuel and payload profiles. See [Choosing a fuel stop for an email request](email-requests-fuel-stops.md).

***

## Automatic sending

Open **Settings** → **Automatic sending**.

**Sending status** is one of:

| Status | Meaning |
| --- | --- |
| **Pending** | Sending to requesters is not active yet. Replies are drafted for review |
| **Active** | Sending to requesters is active for this account |

Status becomes **Active** after an account administrator accepts the activation invite and the account meets the confidence minimum.

When **Email the reply to the requester automatically** is on and status is **Active**, a reply is emailed only when the draft's confidence score is at least the minimum. Below that, the draft stays in the queue for review. Requests held for review get a short holding reply only.

Manual submissions from paste or PDF never auto-send.

***

## Analytics

When Email requests is enabled, **Analytics** includes an **Email requests** tab alongside **Overview** and **Quotes**.

The **Email requests** tab shows received, needs review, reviewed, and needs attention counts, median times from email to draft and from draft to reviewed, a weekly chart, and reply totals. The period filter applies to this tab. See [Analytics](../analytics/README.md).

***

## Related guides

* [Choosing a fuel stop for an email request](email-requests-fuel-stops.md)
* [Requests](README.md)
* [Quotes](../quotes/README.md)
* [Fuel Discounts](../settings/fuel-discounts.md)
