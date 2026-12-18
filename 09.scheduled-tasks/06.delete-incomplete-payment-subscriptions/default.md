---
title: 'Delete Incomplete Payment Subscriptions'
media_order: task-delete-incomplete-payment-subscriptions.png
published: true
---

When a subscriber chooses an online payment method such as PayPal or Stripe but never completes the payment, a subscription with status **Pending** stays in your database. This task deletes these records after a number of days.

- **Task type**: **Membership Pro - Delete Incomplete Payment Subscriptions** (`membershippro.deleteIncompletePaymentSubscriptions`)

If you updated from a version that used the **System - Membership Pro Cleaner** plugin, the update converted it into this task automatically.

## How It Works

Each time the task runs, it deletes up to **20** subscriptions that:

- have status **Pending**,
- use a payment method other than offline payment (names starting with `os_offline` are never deleted), and
- were created at least **Days to delete incomplete payment subscriptions after** days ago.

The oldest subscriptions are deleted first. The task deletes the subscription records and their custom field values. It sends no email. Offline payment subscriptions are never touched, because the subscriber may still pay.

>>>>>> The deleted records cannot be restored. If you want to follow up with these subscribers first, use the [Incomplete Payment Subscriptions Notification](/scheduled-tasks/incomplete-payment-subscriptions-notification) task, and set the number of days here higher than the notification window (48 hours).

## Create the Task

1. Go to **System -> Plugins** and make sure **Task - Membership Pro** is enabled.
2. Go to **System -> Scheduled Tasks** and click **New**. Select the **Membership Pro - Delete Incomplete Payment Subscriptions** task type.
3. Set the execution rule and parameters below, then save.

![Delete Incomplete Payment Subscriptions task](task-delete-incomplete-payment-subscriptions.png "task-delete-incomplete-payment-subscriptions")

### Execution Rule

The task does not need to run often, but each run removes at most 20 records, so choose the interval according to how many unpaid subscriptions your site collects. For a small site:

- **Execution Rule**: **Interval, Days**
- **Interval in Days**: **1**
- **Execution Time (UTC)**: a quiet time, for example **02:00**.

### Task Parameters

- **Days to delete incomplete payment subscriptions after**: the age in days after which an unpaid subscription is deleted. Default **20**, minimum **5**.
