---
title: 'Offline Payment Reminder'
media_order: task-offline-payment-reminders.png
---

If subscribers can pay with the [**Offline Payment**](/basic-setup/payment-plugins/offline-payment) plugin, some of them will forget to send the payment. This task emails them a reminder when their subscription is still unpaid after a number of days.

- **Task type**: **Membership Pro - Offline Payment Reminder** (`membershippro.offlinePaymentReminder`)

## How It Works

Each time the task runs, it looks for subscriptions that:

- have status **Pending**,
- use an offline payment method (payment method name starting with `os_offline`),
- have not received a reminder yet, and
- were created at least **Number Days** days ago.

It sends one reminder email to each of them, up to **Number Subscribers** subscriptions per run, then marks those subscriptions so they never get a second reminder. If you use the BCC option, the BCC addresses receive a copy of every reminder.

This is not the expiry reminder. To remind active subscribers that their membership is about to expire, see [Setup Reminder](/basic-setup/setup-reminder).

## Create the Task

1. Go to **System -> Plugins** and make sure **Task - Membership Pro** is enabled.
2. Go to **System -> Scheduled Tasks** and click **New**. Select the **Membership Pro - Offline Payment Reminder** task type.
3. Set the execution rule and parameters below, then save.

![Offline Payment Reminder task](task-offline-payment-reminders.png "task-offline-payment-reminders")

### Execution Rule

Run the task several times a day, so reminders go out soon after a subscription reaches the number of days. Recommended:

- **Execution Rule**: **Interval, Hours**
- **Interval in Hours**: **3** (the task runs every 3 hours).

### Task Parameters

- **Number Days**: send the reminder when a subscription is still unpaid after this number of days. Default **7**, minimum **3**.
- **Number Subscribers**: the maximum number of subscriptions reminded per run. Default **15**, minimum **5**. Keep it between 10 and 20 to avoid PHP time-outs and the hourly email limit of your host. If more subscriptions are waiting, the next runs handle them.
- **BCC Emails**: optional. Addresses that receive a copy of each reminder. Separate several addresses with commas. Default empty.

## Customize the Email

Go to **Membership Pro -> Emails & Messages** and edit these message items:

- `offline_payment_reminder_email_subject`
- `offline_payment_reminder_email_body`

The subscription tags (for example `[FIRST_NAME]`) are replaced in both. If your site is multilingual, the message in the language of the subscription is used when it exists.

>>>>> Emails sent by this task are written to the emails log when **Log Emails** is enabled in the configuration.
