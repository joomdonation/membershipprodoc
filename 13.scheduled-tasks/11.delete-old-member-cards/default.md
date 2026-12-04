---
title: 'Delete Old Member Cards'
media_order: task-delete-old-membercards.png
published: true
---

Membership Pro saves a PDF file on your server each time it generates a member card. This task deletes these files after one day to save disk space.

- **Task type**: **Membership Pro - Delete PDF Members Card** (`membershippro.deleteMemberCardsPDF`)

## How It Works

Each time the task runs, it deletes the `.pdf` files in `media/com_osmembership/membercards` that were last modified more than 24 hours ago. Subscriptions are not affected, and Membership Pro generates the card again when it is needed. The task has no parameters. See [Membership Card](/basic-setup/membership-card) for the member card feature.

## Create the Task

1. Go to **System -> Plugins** and make sure **Task - Membership Pro** is enabled.
2. Go to **System -> Scheduled Tasks** and click **New**. Select the **Membership Pro - Delete PDF Members Card** task type.
3. Set the execution rule below, then save.

![Delete Old Member Cards task](task-delete-old-membercards.png "task-delete-old-membercards")

### Execution Rule

- **Execution Rule**: **Interval, Days**
- **Interval in Days**: **7**
- **Execution Time (UTC)**: a quiet time, for example **10:00**.
