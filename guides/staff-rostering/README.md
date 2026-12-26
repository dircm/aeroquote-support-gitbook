---
description: >-
  Plan duty, standby, training, days off and leave on a shared draft, then
  publish the roster staff can see.
modules: [staff_rostering]
---

# 🗓️ Staff Rostering

Staff Rostering is where you plan who is on, who is off, and who is on leave. Duty, standby, training, days off and leave sit on a shared draft until you publish them. Assigning someone to a flight leaves their roster as it is. A roster caution never stops you assigning them.

Available when enabled for your operator. Contact AeroQuote support to enable it.

Staff Rostering is separate from [Flight Time Limits](../ftl/README.md). You can use rostering with Flight Time Limits switched off, and you can use Flight Time Limits with rostering switched off.

When Staff Rostering is on, **My Roster** appears in the sidebar for everyone. **Roster** appears for people who can view the team roster or open roster settings.

***

## Who can do what

Access is split into four permissions. Holding one does not grant the others. An account administrator assigns them at **Settings → Permissions**. The **Account Administrator**, **Manager** and **Chief Pilot** roles have all four by default.

| Permission | What it allows |
| --- | --- |
| **Rostering - View** | Open the team roster and publication history. The published view is read only. |
| **Rostering - Manage** | Edit the draft, copy entries, apply rotation patterns, publish or unpublish a date range, and approve swaps and open-shift claims. |
| **Rostering - Approve leave** | Approve, decline, or cancel leave, and enter leave for someone else. Also open leave balances. |
| **Rostering - Settings** | Change roster settings, groups, roster codes, leave types, and staff roster profiles. |

Everyone at the operator can open **My Roster** and request their own leave, including people with none of the permissions above. They only see their own roster and their own requests.

***

## Set up the roster

Open **Roster**, then **Roster settings**. The first visit creates a starter set of groups, codes, and leave types. You can rename or retire them.

### General

On the **General** tab, set:

* **Timezone** — the zone the roster is planned in. Times on the grid use this zone. Leave it blank to use the operator timezone.
* **Week starts on** — which day the week starts.
* **Weekend days** — which days count as the weekend.
* **Notify staff the first time a roster is published** and **Notify staff when a roster is unpublished**.
* **Minimum rest between ground shifts (minutes)** — an optional warning for ground staff. Leave it blank to skip that warning. Flight crew rest stays with Flight Time Limits when that feature is on.

Click **Save general settings**.

### Roster groups

Groups organise the grid, for example Pilots, Flight attendants, Ground, Ops, and MRO. Mark a group as **Flight crew** when that matters for rest warnings. You can add your own groups and reorder them.

### Roster codes

A code is what you put in a cell: Duty, Day off, Leave, Standby, Training, and so on. Each code has a category. Work, standby and training count as being rostered on. Off and leave count as being rostered off.

You can set a default start and end, or mark the code as **All day**. Colour and label are what people see on the grid. A code can be limited to selected groups. Leave every group unticked to use the code for the whole roster.

### Staff profiles

Each person can have a roster profile:

* **Include in the roster**, or leave them off. Someone left off does not appear on the grid. A person with no profile is included.
* **Home base**. The grid can show this and group or filter by it. A blank home base is fine.
* **Timezone**, when their base uses a different zone from the roster. The grid then shows their base time as well as the operator time.
* Whether they receive an email when their published roster changes. This switch is also on **My Roster**. In-app notices stay on either way.

People you have invited who have not accepted yet can still have a profile and appear on the draft. They receive roster emails only, until they have a login.

Leave types are also on **Roster settings**. See [Leave and leave balances](leave.md).

***

## Build the roster

Open **Roster**. You are looking at the shared draft until you switch the source to **Published**.

* **Draft** is the working copy. Cells that differ from what staff were last given are marked.
* **Published** is the roster staff can see. It is read only. Change it by editing the draft and publishing again.

Move by **Week**, **Fortnight**, or **4 weeks**. Use **Previous**, **Today**, **Next**, or jump to a date.

Group the rows by roster group, by home base, or as a flat list. Filter by group, home base, or name. A person with no home base still appears.

Two optional overlays sit on the grid and leave the roster unchanged:

* **Flights** shows bookings the person is already assigned to.
* **FTL duties** shows duty from Flight Time Limits, and only when that feature is on for the operator.

Times are shown in the roster timezone. When a person's base timezone is different, their time is shown as well.

### Add, edit, delete and copy draft entries

On the **Draft** view, with **Rostering - Manage**:

1. Click an empty cell, or the **+** on that cell, to open **Add draft**.
2. Choose the **Roster code**. Set **All day**, or enter **Start** and **End**. You can also set a **Base airport** and a **Note**.
3. Click **Save draft**.

Click an entry to open **Edit draft**. Change the code, times, base or note, then **Save draft**. **Delete** asks you to confirm, then removes that draft entry.

A finish time that is earlier than or equal to the start, such as 22:00 to 06:00, is an overnight shift and finishes the next morning. Equal start and end times are a 24-hour shift. All-day codes cover that local day.

**Copy cell** copies one entry onto another person and date. **Copy duties** copies a range of duties across people.

***

## Rotation patterns

Open **Patterns** when you have a cycle you use again, such as four days on and four days off. A pattern can be 1 to 56 days. Patterns apply to the draft only. Nothing on this page is published.

* **Templates** are the cycle. Each day in the cycle can have a roster code, or be left empty.
* **Assignments** attach a template to a person, with a start date and an offset so two people on the same cycle can be staggered.
* **Apply** previews the draft entries the assignment would write between two dates, then writes them into the draft. Review the preview before you click **Apply to draft**.

Applying a pattern preserves approved leave and manual entries. Days that already have a planner edit, a manual entry, or approved leave are listed as kept. Untouched pattern drafts are refreshed.

Turn a template off when you stop using it. Existing draft entries stay until you change or delete them.

***

## Publish, unpublish and history

Publishing copies a date range from the draft onto the roster staff can see. The draft stays editable.

1. Click **Publish**.
2. Choose **From** and **To**.
3. Choose everyone, selected groups, selected home bases, or selected people.
4. Add an optional **Note**.
5. Review the preview: added, updated and removed days for each person, plus any warnings. Warnings do not block publishing.
6. Click **Publish**.

Each publish is kept in **History**, including the note you typed and the warnings that were showing at the time. History also shows how many of the people on that event have acknowledged it, and each person's acknowledged time.

Staff with a change are notified when the operator's publish setting says to notify. See [My Roster and the Crew app](my-roster.md).

**Unpublish** withdraws a published date range. Those days go back to not published on **My Roster**. Unpublish leaves drafts intact. It does not restore an older published version. The unpublish is recorded in **History**, and staff are notified when that setting is on.

***

## Roster warnings

Amber **Warn** and blue **Info** badges on a cell are advisory. You can still save the entry and you can still publish. Open the cell to read the full message.

Typical warnings include overlapping shifts, work sitting on approved leave or a day off, a flight while the person is rostered off or on approved leave, a tracked leave balance that would go below zero, and insufficient rest between ground shifts when you have set a minimum. An info badge is used for a pending leave request and for a flight with no rostered duty that day.

These roster warnings are independent of Flight Time Limits. Flight Time Limits cautions, when that feature is on, are a separate check.

***

## Crew-assignment cautions

On a booking, the **Crew** tab and the crew search show roster cautions next to the person. Amber is a warning. Blue is information. They never stop you adding the person or saving the booking.

* **Approved leave** — they have approved leave that overlaps the flight. This is checked as soon as the leave is approved.
* **Rostered off** — the published roster shows an off or leave code over that flight. The draft is not used here.
* **Not rostered** — their roster profile says to include them, and the published roster has no duty, standby, or training covering that flight. This is information. It is hidden when they are already on approved leave or rostered off, and it is hidden for people who are not included on the roster.

Cautions appear when Staff Rostering is on, whether or not Flight Time Limits is on. See [Crew Assignment](../bookings-operators/crew-assignment.md).

***

## Guides

* [Leave and leave balances](leave.md) — request, approve, and track leave
* [My Roster and the Crew app](my-roster.md) — the published roster, acknowledgements, swaps and open shifts

See also [Crew Assignment](../bookings-operators/crew-assignment.md) and [Flight Time Limits](../ftl/README.md).
