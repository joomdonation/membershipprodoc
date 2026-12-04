---
title: 'Offline Recurring Invoice'
media_order: task-offline-recurring-invoice.png
---

Subscribers who pay for a recurring plan with offline payment (for example bank transfer) cannot be charged automatically. This task creates the next renewal for them before their subscription ends and emails them the invoice, so they can pay in time.

- **Task type**: **Membership Pro - Offline Recurring Invoice** (`membershippro.sendOfflineRecurringInvoice`)

## When You Need It

Use this task if:

- you have recurring subscription plans, and
- you let subscribers sign up for them with an offline payment method.

If you updated from an older version that used the **System - Membership Pro Offline Recurring Invoice** plugin, the update converted it into this task automatically.

## How It Works

Each time the task runs, it finds subscriptions that:

- are **Active**, on a **recurring** plan, and not cancelled,
- use an offline payment method (payment method name starting with `os_offline`),
- were not handled before by this task, and
- end within the next **Number Days** days (today included).

Group members added by a group admin are ignored. Up to **Number Subscribers** subscriptions are handled per run. For each subscription:

1. If the subscriber (matched by user, or by email for guests) already has a newer active subscription to the same plan, nothing is created. Otherwise a renewal subscription is created, with the status set in **Renewal Subscription Status**. If the original subscription stored a regular recurring amount, that amount is used for the renewal.
2. An email with the invoice is sent to the subscriber. The invoice PDF is attached when **Activate Invoice Feature** is enabled in the configuration. A notification email is also sent to the administrators (notification emails of the plan or of the configuration).
3. The original subscription is marked as processed so the task does not renew it twice.

After you receive the payment, open the renewal subscription and set its status to **Active** to extend the membership.

## Create the Task

1. Go to **System -> Plugins** and make sure **Task - Membership Pro** is enabled.
2. Go to **System -> Scheduled Tasks** and click **New**. Select the **Membership Pro - Offline Recurring Invoice** task type.
3. Set the execution rule and parameters below, then save.

![Offline Recurring Invoice task](task-offline-recurring-invoice.png "task-offline-recurring-invoice")

### Execution Rule

Run the task a few times a day:

- **Execution Rule**: **Interval, Hours**
- **Interval in Hours**: **1** to **6**, for example 3.

### Task Parameters

- **Number Days**: create the renewal and send the invoice this many days before the subscription ends. Default **10**, minimum **3**.
- **Number Subscribers**: the maximum number of subscriptions renewed per run. Default **10**, minimum **5**. Keep it low to avoid time-outs and email limits. If more subscriptions are waiting, the next runs handle them.
- **Renewal Subscription Status**: the status of the renewal created by the task. Options **Pending** and **Active**. Default **Pending**.

>>>>>> Keep **Renewal Subscription Status** on **Pending**. With **Active**, the renewal is active immediately, before the subscriber has paid.

## Customize the Emails

Go to **Membership Pro -> Emails & Messages**, open the **Recurring Subscription Messages** tab and edit:

- `offline_recurring_email_subject` and `offline_recurring_email_body`: the email sent to the subscriber.
- `admin_offline_recurring_email_subject` and `admin_offline_recurring_email_body`: the notification sent to administrators.
