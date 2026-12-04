---
title: 'Clean Emails Log'
media_order: task-clean-email-logs.png
published: true
---

When **Log Emails** is set to **Yes** in **Membership Pro -> Configuration**, Membership Pro stores every email it sends. You can review them in **Membership Pro -> Tools -> Emails Log**. The table grows quickly, so use this task to delete old entries.

- **Task type**: **Membership Pro - Clean Emails Log** (`membershippro.cleanEmailLogs`)

If you updated from a version that used the **System - Membership Pro Clean Email Logs** plugin, the update converted it into this task automatically, keeping its number of days.

## How It Works

Each time the task runs, it deletes every entry of the emails log that was sent **Days to delete emails log after it is sent** or more days ago. There is no limit on the number of entries per run. The task deletes only log entries. Nothing is sent, and subscriptions are not affected.

## Create the Task

1. Go to **System -> Plugins** and make sure **Task - Membership Pro** is enabled.
2. Go to **System -> Scheduled Tasks** and click **New**. Select the **Membership Pro - Clean Emails Log** task type.
3. Set the execution rule and parameters below, then save.

![Clean Emails Log task](task-clean-email-logs.png "task-clean-email-logs")

### Execution Rule

Running it every few days is enough:

- **Execution Rule**: **Interval, Days**
- **Interval in Days**: **3**
- **Execution Time (UTC)**: a quiet time, for example **10:00**.

### Task Parameters

- **Days to delete emails log after it is sent**: entries older than this number of days are deleted. Default **30**, minimum **1**.
