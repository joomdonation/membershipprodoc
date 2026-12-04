---
title: 'Scheduled Tasks'
taxonomy:
    category:
        - docs
published: true
---

Membership Pro uses Joomla's **Scheduled Tasks** to do background work: sending payment reminders, expiring subscriptions, and cleaning up old data. The tasks are provided by the **Task - Membership Pro** plugin.

>>>>> **Expiry reminder emails are not a scheduled task.** Emails that remind subscribers their membership is about to expire are sent by the system reminder plugin. See [Setup Reminder](/basic-setup/setup-reminder). The **Offline Payment Reminder** task below is different: it reminds subscribers who chose offline payment to pay for a new subscription.

## Available Tasks

| Task type (shown in the New Task list) | Purpose |
|---|---|
| [**Membership Pro - Offline Payment Reminder**](/scheduled-tasks/offline-payment-reminder) | Reminds subscribers who have not paid by offline payment. |
| [**Membership Pro - Offline Recurring Invoice**](/scheduled-tasks/offline-recurring-invoice) | Renews recurring subscriptions paid offline and sends the invoice. |
| [**Membership Pro - Update Subscriptions Status**](/scheduled-tasks/update-subscriptions-status) | Marks subscriptions as expired. |
| [**Membership Pro - Trigger Active Event**](/scheduled-tasks/trigger-active-event) | Activates subscriptions whose start date has been reached. |
| [**Membership Pro - Calculate Subscribers Coordinates**](/scheduled-tasks/calculate-subscribers-coordinates) | Finds map coordinates for existing subscriptions. |
| [**Membership Pro - Delete Incomplete Payment Subscriptions**](/scheduled-tasks/delete-incomplete-payment-subscriptions) | Deletes unpaid online-payment subscriptions. |
| [**Membership Pro - Incomplete Payment Subscriptions Notification**](/scheduled-tasks/incomplete-payment-subscriptions-notification) | Emails administrators about unpaid online-payment subscriptions. |
| [**Membership Pro - Clean Emails Log**](/scheduled-tasks/clean-emails-log) | Deletes old entries from the emails log. |
| [**Membership Pro - Delete Old Subscriptions**](/scheduled-tasks/delete-old-subscriptions) | Deletes subscription records older than a number of years. |
| [**Membership Pro - Delete Old Invoices**](/scheduled-tasks/delete-old-invoices) | Deletes invoice PDF files older than one day. |
| [**Membership Pro - Delete PDF Members Card**](/scheduled-tasks/delete-old-member-cards) | Deletes member card PDF files older than one day. |
| [**Membership Pro - Delete Orphan Files**](/scheduled-tasks/delete-orphan-files) | Deletes uploaded files that do not belong to any subscription. |

## Create a Task

1. Go to **System -> Plugins** and make sure **Task - Membership Pro** is enabled.
2. Go to **System -> Scheduled Tasks** and click **New**.
3. Select the task type from the list, set the **Execution Rule** and the task parameters, then save.

Each page in this chapter gives the recommended **Execution Rule** and the parameters of the task.

## Make Sure Tasks Run Reliably

By default, Joomla runs scheduled tasks with the **lazy scheduler**: a task runs only when someone visits your site after the task became due. On a site with little traffic, tasks can run late or not at all. Choose one of these options:

- **Web cron**: in **System -> Scheduled Tasks**, open **Options**, enable **Web Cron** and set a key. Then call `https://example.com/index.php?option=com_ajax&plugin=RunSchedulerWebcron&group=system&format=json&hash=YOUR_KEY` (use your own domain and key) from your hosting control panel's cron job or from an external cron service every few minutes. The **System - Scheduler Web Cron** plugin must be enabled.
- **Command line**: add a server cron job that runs `php cli/joomla.php scheduler:run` from your Joomla root folder every few minutes.

If you use one of these, you can disable the lazy scheduler in the same **Options** screen. See Joomla's documentation on the scheduler for details.

The execution rule of a task only sets the earliest time it can run again. The real run time is the next time Joomla's scheduler is triggered after that. Run the web cron or CLI job at least as often as your most frequent task.

## Tasks Replace Older System Plugins

Older Membership Pro versions used system plugins to do this work. When you update Membership Pro, it converts them automatically (only if the update starts from an older version):

- It creates a scheduled task with the same settings (run interval and parameters) for the **Offline Recurring Invoice**, **Incomplete Payment Subscriptions Notification**, **Clean Emails Log**, **Delete Incomplete Payment Subscriptions** (the former Cleaner plugin) and **Trigger Active Event** plugins, enables **Task - Membership Pro**, and uninstalls the old plugin.
- It changes the task type of tasks created with the old **Task - Offline Payment Reminder** and **Task - Offline Recurring Invoice** plugins to the new task types, and uninstalls those plugins. It also uninstalls the old **Task - MPHouseKeeping** plugin.

Check **System -> Scheduled Tasks** after updating, and recreate any task that is missing. The **Update Subscriptions Status** task is not created automatically. The **System - Membership Pro Update Subscribers Status** plugin keeps working until you replace it with the task.
