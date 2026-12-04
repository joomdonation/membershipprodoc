---
title: 'Delete Orphan Files'
media_order: delete_orphan_files.png
published: true
---

If you use **File** custom fields, visitors upload files while filling in the subscription form. When they leave without finishing the subscription, the uploaded files stay on your server and waste disk space. This task deletes these orphan files.

- **Task type**: **Membership Pro - Delete Orphan Files** (`membershippro.deleteOrphanFiles`)

## How It Works

Each time the task runs, it checks the files in `media/com_osmembership/upload` (the `.htaccess` and `index.html` files are skipped). A file is deleted when both conditions are true:

- it is not used as the value of a **File** custom field of any subscription that is not **Pending**, or that uses offline payment, and
- it was last modified at least **Hours** hours ago.

>>>>> Files of **Pending** subscriptions that use an online payment method are not protected. If the subscriber pays later than the **Hours** value, the uploaded file may already be gone. Keep the value at 24 hours or more.

The task deletes only files. It sends no email and does not change database records. If a file cannot be deleted, a warning is written to the task log.

## Create the Task

1. Go to **System -> Plugins** and make sure **Task - Membership Pro** is enabled.
2. Go to **System -> Scheduled Tasks** and click **New**. Select the **Membership Pro - Delete Orphan Files** task type.
3. Set the execution rule and parameters below, then save.

![Delete Orphan Files task](delete_orphan_files.png "delete_orphan_files")

### Execution Rule

- **Execution Rule**: **Interval, Days**
- **Interval in Days**: **1**
- **Execution Time (UTC)**: a quiet time, for example **10:00**.

### Task Parameters

- **Hours**: only files older than this number of hours are deleted. Default **72** (3 days), minimum **1**. Do not set it lower than 24.
