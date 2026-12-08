---
description: >-
  Record History filters and exports, maintenance attachments, and the
  transfer pack you download when an aircraft changes hands.
modules: [maintenance]
---

# Record history and the transfer pack

**Maintenance → Record History** is a read-only list of maintenance record changes for one aircraft, or for every aircraft, newest first. It needs **Maintenance - View Records**.

The list covers program items, sign-offs, components, life limits, defects, tech log records, templates and confirmed flight hours.

***

## Filter and export

1. Open **Maintenance → Record History**. Choose an aircraft, or leave it on all aircraft
2. Filter by **Action**, **Record type**, and a **From** / **To** date range
3. Click **Reset filters** to clear them

Each row shows **When**, **Who**, **ARN**, **Source**, **Action**, **Record** and **Reason**. Open **Before / after** to see the previous and new values. Rows cannot be edited or deleted.

**Export CSV** and **Export PDF** use the filters you have set. An export writes an **exported** row to the same history (who, when, and the filters). The file is a signed-in download. It is not a public link.

From an aircraft's history you can also open **Reconciliation & log book** and **Defects**.

A single program item has its own **Maintenance audit history**. See [Signing off](sign-off.md).

***

## Attachments

Files can be attached to an aircraft's records, to a sign-off, or to a defect.

Accepted files are JPEG, PNG, HEIC or PDF. Each file can be up to 3 MB, and a record can hold up to 10 files.

1. On **Record History** for one aircraft, find **Attachments**
2. Choose **Attach to** (the aircraft, or a sign-off)
3. Choose the **File**, add a **Caption** if you want one, and click **Upload attachment**

On a defect, the same kinds of file are added from the defect itself.

The download link is private. It expires after 10 minutes. Open the record again if the link has stopped working.

An attachment is not deleted. To withdraw one, click **Void**, enter **Reason for voiding this attachment** and **Your AeroQuote password**, then **Void attachment**. The file stays in the list, marked voided, with the reason.

***

## Download a transfer pack

The transfer pack is a ZIP of one aircraft's records for a sale or handover: a PDF, CSVs and every attachment. It does not delete records, and it does not change how long AeroQuote keeps them.

1. Open **Record History** for that aircraft
2. Under **Transfer pack**, enter **Transfer date**, **Recipient name**, **Recipient organisation** and **Notes**
3. Click **Download transfer pack**

Leave the recipient blank to download a pack without recording a handover.

If you fill in a recipient name or an organisation, AeroQuote asks you to confirm before the transfer is recorded against the aircraft. Check **Transfer date**, **Recipient**, **Organisation** and **Notes**, then click **Record and download**. **Cancel** returns you to the form without recording anything.

***

See also [Hours and the log book](hours-and-log-book.md) and [Auditor access](auditor-access.md).
