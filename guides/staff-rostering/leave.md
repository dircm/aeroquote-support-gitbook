---
description: >-
  Request, approve and cancel leave, and keep opening balances, adjustments
  and projected balances up to date.
modules: [staff_rostering]
---

# Leave and leave balances

**Leave** is where staff request time off, and where approvers decide those requests. Approved leave is drawn on the roster grid straight away. The matching draft cells join the published roster when you publish that date range.

Available when enabled for your operator. Contact AeroQuote support to enable it.

Open **Leave** from **Roster**, or from **My Roster**.

Leave types start as Annual Leave, Sick Leave, Personal Leave, Unpaid Leave, and Day Off Request. You can add, rename, reorder, or retire types under **Roster settings**. A type can track a balance in days, or not. Unpaid leave and a day-off request do not track a balance unless you change that.

***

## Request leave

Anyone at the operator can request their own leave:

1. Open **Leave**.
2. Choose the **Leave type**.
3. Set **From** and **To**.
4. Leave **All day** ticked, or untick it and choose **Morning** or **Afternoon**.
5. Add a **Note** if you need one.
6. Click **Submit request**.

The request stays pending until an approver decides it. You can **Cancel** a request that is still pending. You cannot approve your own request, and you cannot see other people's requests unless you have **Rostering - Approve leave**.

If the leave type tracks a balance, the form shows the projected balance. A projected balance below zero is a warning. You can still submit the request.

***

## Approve, decline, or enter leave for others

Approvers see the **Approval queue**. **Approve**, **Decline**, and **Cancel approved leave** need **Rostering - Approve leave**.

A person with **Rostering - Manage** or **Rostering - Approve leave** can also **Enter leave for staff**. Choose the person, type, dates and whether it is all day or a morning or afternoon. Tick **Approve now** to save it already approved, or leave it waiting. People who have been invited and have not accepted yet can still have leave entered for them.

Approved leave is visible immediately on the roster grid, and it is what booking crew cautions use, even before you next publish. See [Staff Rostering](README.md#crew-assignment-cautions).

If Flight Time Limits is on, and the leave type is set to create an FTL leave duty, approving leave also records that duty for Flight Time Limits. Rostering itself does not require Flight Time Limits. With Flight Time Limits off, leave stays entirely in the roster.

***

## How balances are deducted and restored

Open **Leave balances** if you can manage the roster or approve leave. Each person can also see **My leave balances** on the **Leave** page.

When a balance-tracked leave request is approved, AeroQuote deducts the days from that person's balance. Days charged are rostered working days when the person already has roster entries in the range. Otherwise the charge is calendar days outside the operator's weekend. A morning or afternoon is half a day.

Declining a pending request, or cancelling a pending request, writes nothing to the balance.

Cancelling approved leave restores the days that were deducted.

There is no automatic accrual yet. Balances change when you set an opening balance, import opening balances, add a manual adjustment, approve tracked leave, or cancel approved tracked leave.

***

## Opening balances and adjustments

For each person and each balance-tracked type you can:

* Set an opening balance, with the date it applies from.
* Add an adjustment, up or down, with a reason.
* **Import opening balances** from a CSV.

The CSV columns are staff email, leave type name, and opening balance days. Effective date and reason are optional. A later import replaces the opening balance for that person and leave type.

```
staff email,leave type name,opening balance days,effective date,reason
ada@operator.test,Annual Leave,20,2026-01-01,Brought forward
```

The **Balances** table shows **Current**, **Pending** and **Projected**. Projected is the current balance after pending requests.

***

## Negative projected balance

When someone requests or is approved for tracked leave, the page shows the balance that request would leave. A projected balance below zero is a warning only. You can still submit the request and you can still approve it. The row is marked **Insufficient balance** or **Below zero**.

***

## Also see

* [Staff Rostering](README.md)
* [My Roster and the Crew app](my-roster.md)
* [Permissions](../settings/permissions.md)
