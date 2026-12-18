---
title: 'Update Subscriptions Status'
media_order: scheduled-task-update-subscription-status.png
published: true
---

Subscriptions do not expire by themselves. This task changes active subscriptions to **Expired** once their end date, plus the grace period, has passed.

- **Task type**: **Membership Pro - Update Subscriptions Status** (`membershippro.updateSubscriptionsStatus`)

## How It Works

Each time the task runs, it takes up to **20** subscriptions that:

- have status **Active**,
- belong to a plan that is not a lifetime plan, and
- have an end date in the past (UTC). If you set a **Grace Period** in **Membership Pro -> Configuration**, the end date plus the grace period (in minutes, hours or days) must be in the past.

For each subscription, the task sets the status to **Expired** and triggers the `onMembershipExpire` event, so other plugins can react (for example to remove the user from a Joomla group, see [Joomla User Groups](/features/joomla-groups-integration)). The task sends no email.

The task does the same job as the [System - Membership Pro Update Subscribers Status](/plugins/update-subscribers-status) plugin, which is not converted automatically when you update. **If you use this task, disable that plugin**, so the work is not done twice.

## Create the Task

1. Go to **System -> Plugins** and make sure **Task - Membership Pro** is enabled.
2. Go to **System -> Scheduled Tasks** and click **New**. Select the **Membership Pro - Update Subscriptions Status** task type.
3. Set the execution rule below, then save. The task has no other parameters.

![Update Subscriptions Status task](scheduled-task-update-subscription-status.png "scheduled-task-update-subscription-status")

### Execution Rule

- **Execution Rule**: **Interval, Hours**
- **Interval in Hours**: **1** or **2** is right for almost all sites.

Because each run handles at most 20 subscriptions, running every hour expires up to 24 x 20 = 480 subscriptions a day. Increase the frequency (for example every 15 minutes with **Interval, Minutes**) if many subscriptions end on the same day.
