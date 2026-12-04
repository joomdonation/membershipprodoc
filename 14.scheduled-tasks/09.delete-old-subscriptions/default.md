---
title: 'Delete Old Subscriptions'
media_order: task-delete-old-subscriptions.png
published: true
---

This task permanently deletes subscription records that were created more than a number of years ago. Most sites do not need it. Use it only if you must remove old personal data, for example to follow a data retention policy.

- **Task type**: **Membership Pro - Delete Old Subscriptions** (`membershippro.deleteOldSubscriptions`)

## How It Works

Each time the task runs, it deletes **all** subscriptions whose creation date is at least **Years to delete old subscriptions after** years (counted as 365 days each) ago, together with their custom field values. There is no limit per run.

>>>>>> The task checks only the creation date, not the status. A subscription created 11 years ago is deleted even if it is still **Active** (a lifetime membership, for example). Deleted records cannot be restored, so make a database backup before you enable the task.

## Create the Task

1. Go to **System -> Plugins** and make sure **Task - Membership Pro** is enabled.
2. Go to **System -> Scheduled Tasks** and click **New**. Select the **Membership Pro - Delete Old Subscriptions** task type.
3. Set the execution rule and parameters below, then save.

![Delete Old Subscriptions task](task-delete-old-subscriptions.png "task-delete-old-subscriptions")

### Execution Rule

Running it once every few months is enough:

- **Execution Rule**: **Interval, Months**
- **Interval in Months**: **3**
- **Execution Day**: for example **1**, the first day of the month.
- **Execution Time (UTC)**: a quiet time, for example **02:00**.

### Task Parameters

- **Years to delete old subscriptions after**: subscriptions created this many years ago or more are deleted. Default **10**, minimum **5**.
