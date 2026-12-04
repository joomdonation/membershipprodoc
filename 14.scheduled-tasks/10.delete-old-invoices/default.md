---
title: 'Delete Old Invoices'
media_order: task-delete-old-invoices.png
published: true
---

Membership Pro saves a PDF file on your server each time it generates an invoice. This task deletes these files after one day to save disk space.

- **Task type**: **Membership Pro - Delete Old Invoices** (`membershippro.deleteOldInvoicesPDF`)

## How It Works

Each time the task runs, it deletes the `.pdf` files in `media/com_osmembership/invoices` that were last modified more than 24 hours ago. The invoice data stays in the database, and Membership Pro generates the PDF again when it is needed (for example when a subscriber downloads the invoice). Subscriptions and invoice numbers are not affected. The task has no parameters.

## Create the Task

1. Go to **System -> Plugins** and make sure **Task - Membership Pro** is enabled.
2. Go to **System -> Scheduled Tasks** and click **New**. Select the **Membership Pro - Delete Old Invoices** task type.
3. Set the execution rule below, then save.

![Delete Old Invoices task](task-delete-old-invoices.png "task-delete-old-invoices")

### Execution Rule

- **Execution Rule**: **Interval, Days**
- **Interval in Days**: **7**
- **Execution Time (UTC)**: a quiet time, for example **10:00**.
