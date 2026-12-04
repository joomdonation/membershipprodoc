---
title: 'Export Subscriptions'
media_order: export-subscriptions.png
---

Export subscriptions to a file to use them in a spreadsheet, send them to an accountant, or import them into another system. You can export an Excel or CSV list, a PDF list, or the invoices as a PDF.

## Export From the Subscriptions Screen

1. Go to **Membership Pro -> Subscriptions**.
2. Narrow the list with the filters. Only the subscriptions that match the filters are exported (see below).
3. Optionally select the checkboxes of the records you want. If you select records, only those are exported.
4. Click **Export** in the toolbar and choose one of the options.

![export-subscriptions](export-subscriptions.png "export-subscriptions")

| Option | Result |
| --- | --- |
| **Export Excel** | Downloads the subscriptions as an Excel (XLSX) or CSV file, depending on **Export Data Format** in the configuration. If you created export templates (see below), a popup asks which template to use. |
| **Export PDF** | Downloads a PDF list of the subscriptions. |
| **Export Invoices** | Downloads the invoices of the subscriptions as one PDF. Only appears when **Activate Invoice Feature** is **Yes**. Records without an invoice number are skipped. |

The filters you can use before exporting are the same as on the list: category, plan, type (New, Renewal, Upgrade), status, created date (or start/end date) range, the quick **Duration** filter, custom field filters, and the search box. See [Manage Subscriptions](/subscriptions-management/manage-subscriptions).

If nothing matches, you get the message "There are no subscription records to export".

>>>>> There are also **Subscriptions -> Export** and **Subscriptions -> Import Template** items in the Membership Pro menu. **Export** exports all subscriptions with the default fields. **Import Template** downloads an empty sample file for [Import Subscribers](/subscriptions-management/import-subscribers).

## Export Settings

Go to **Membership Pro -> Configuration** and open the **Export Settings** tab.

- **Export Column Header Format**: use the **Field Name (e.g. first_name)** or the **Field Title (e.g. First Name)** as the column heading. With the field title option, the status and payment method are exported as readable names instead of codes.
- **Export Exclude Status**: subscriptions with the selected statuses are never exported.
- **Export ...** (one switch per field): ID, Category, Plan, User ID, Username, Created Date, Payment Date, Start Date, End Date, Status, Amount, Discount Amount, Tax Amount, Total Amount, Payment Method, Transaction ID, Membership ID, Subscription Type, Invoice Number, Coupon, and Subscribe to Newsletter. Set a field to **No** to remove its column.

Two other settings affect the export.

- **Export Data Format** (**General** tab, **Other Settings**): **CSV** or **Excel (XLSX)**. Default **Excel (XLSX)**.
- **Include Group Members In Subscriptions Export** (**General** tab, **Subscription Settings**): also exports the group members, which are not shown on the screen.

Custom fields are exported after the core fields. To keep a custom field out of the export, edit the field and set **Hide On Export** to **Yes**.

## Export Templates

An export template saves a list of columns, so you can export just the data you need. For example, one template for your accountant and another for a mailing list.

1. Go to **Membership Pro -> Setup -> Export Templates** and click **New**.
2. Enter a **Title**.
3. In **Fields**, add one row for each column and choose the field. The columns are exported in this order.
4. Set **Published** to **Yes** and save.

When at least one template is published, **Export -> Export Excel** opens a popup. Choose a template in **Select Template** and click **Process**. Choose **Default** to export all columns as usual. Templates only apply to the Excel/CSV export. Fields you turned off in **Export Settings** are not available in a template.

## Export for a Single Plan

Select the plan in **Select Plan** before exporting. The file then also includes the custom fields which belong to that plan only. If no plan is selected, only fields which apply to all plans are exported.

>>>>> Reports of one row per subscriber are available too. See [Report](/subscriptions-management/report).
