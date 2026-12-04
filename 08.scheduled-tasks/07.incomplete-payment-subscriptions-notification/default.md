---
title: 'Incomplete Payment Subscriptions Notification'
media_order: task-incomplete-payment-subscriptions-notification.png
published: true
---

This task emails administrators about subscribers who chose an online payment method such as PayPal or Stripe but did not complete the payment (the payment failed or was abandoned). You can then contact these subscribers.

- **Task type**: **Membership Pro - Incomplete Payment Subscriptions Notification** (`membershippro.sendICPSNotification`)

If you updated from a version that used the **System - Incomplete Payment Subscription Notification** plugin, the update converted it into this task, keeping its interval, emails, subject and message.

## How It Works

Each time the task runs, it looks at subscriptions that:

- have status **Pending**,
- use an online payment method (not offline payment),
- were not reported before, and
- were created between **20 minutes** and **48 hours** ago.

It handles up to **10** subscriptions per run. A subscription is skipped if the same user (or the same email, for guests) has a newer subscription to the same plan that is active or uses offline payment, because the subscriber has probably paid in another attempt. The remaining subscriptions are listed in **one** email sent to the notification addresses, and are marked as reported so they are not reported again.

The task only sends the notification. It does not change or delete the subscriptions. To remove them later, use [Delete Incomplete Payment Subscriptions](/scheduled-tasks/delete-incomplete-payment-subscriptions).

## Create the Task

1. Go to **System -> Plugins** and make sure **Task - Membership Pro** is enabled.
2. Go to **System -> Scheduled Tasks** and click **New**. Select the **Membership Pro - Incomplete Payment Subscriptions Notification** task type.
3. Set the execution rule and parameters below, then save.

![Incomplete Payment Subscriptions Notification task](task-incomplete-payment-subscriptions-notification.png "task-incomplete-payment-subscriptions-notification")

### Execution Rule

Run the task every few hours, so notifications arrive within the 48-hour window:

- **Execution Rule**: **Interval, Hours**
- **Interval in Hours**: **3**

### Task Parameters

- **Notification Emails**: the addresses that receive the notification, separated by commas. If you leave it empty, the **Notification Emails** of **Membership Pro -> Configuration** are used.
- **Subject**: the subject of the email. Use `[IDS]` for the IDs of the subscriptions. Example: `Payment for subscriptions [IDS] was not completed`.
- **Message**: the body of the email. Use `[IDS]` for the IDs and `[LINKS]` for links to the subscriptions in the backend. The task has no default subject or message, so fill in both.

Example message:

```
Dear administrator,

Payment for the subscriptions with these IDs was ignored or not completed: [IDS].
You might want to contact these subscribers to find out why. Links to the subscriptions:

[LINKS]

Regards,
Company Name
```
