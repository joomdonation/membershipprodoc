---
title: 'Trigger Active Event'
published: true
media_order: scheduled-task-trigger-active-event.png
---

When a subscription starts in the future, Membership Pro must wait until the start date before it treats the subscription as active. This task triggers the `onMembershipActive` event for these subscriptions once their start date is reached.

- **Task type**: **Membership Pro - Trigger Active Event** (`membershippro.triggerActiveEvent`)

## When You Need It

Use it if you have plans whose **Subscription Start Date Option** is not the default, that is **Fixed Date**, or **Determine By Customer** where the customer picks the start date from a Date custom field. See [Advanced Subscription Start Date](/basic-setup/plans/advanced-subscription-start-date).

Plugins that act on activation (for example adding the user to a Joomla group) wait for this event. Membership Pro delays the event only while this task exists and is enabled in **System -> Scheduled Tasks**. Without the task, the event is triggered immediately, even if the start date is in the future.

## How It Works

Each time the task runs, it looks at published plans with a custom start date option. From those plans it takes up to **20** subscriptions that are **Active**, have not been processed yet and whose start date is now or in the past (oldest start date first). For each one it marks the subscription as processed and triggers `onMembershipActive`. The task sends no email by itself.

If you updated from a version before 5.8.0 that used the **System - Membership Pro Trigger Active Event** plugin, the update converted that plugin into this task and uninstalled it.

## Create the Task

1. Go to **System -> Plugins** and make sure **Task - Membership Pro** is enabled.
2. Go to **System -> Scheduled Tasks** and click **New**. Select the **Membership Pro - Trigger Active Event** task type.
3. Set the execution rule below, then save. The task has no other parameters.

![Trigger Active Event task](scheduled-task-trigger-active-event.png "scheduled-task-trigger-active-event")

### Execution Rule

- **Execution Rule**: **Interval, Hours**
- **Interval in Hours**: **1** or **2** is right for almost all sites. Use a shorter interval if start dates must be honored promptly.

Each run handles at most 20 subscriptions, so an hourly task handles up to 480 subscriptions a day.
