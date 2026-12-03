---
title: 'Resend Emails'
media_order: resend-email.png
---

Use **Resend Email** to send the confirmation emails of a subscription again. For example, the subscriber did not receive the email, or you edited the record and want to send the updated details.

1. Go to **Membership Pro -> Subscriptions**.
2. Select the checkbox of each subscription you want to resend. You can select several records.
3. Click **Actions -> Resend Email** in the toolbar.

![resend-email](resend-email.png "resend-email")

## What Is Sent

Membership Pro sends the same emails as when the subscription was created:

- The confirmation email to the subscriber.
- The notification email to the administrators (the addresses in **Notification Emails**, or the plan's own notification emails if set).

The type of email depends on the record:

- A **New** subscription sends the new subscription emails. If the payment method is offline and the record is **Pending**, the offline payment version is used.
- A **Renew** record sends the renewal emails.
- An **Upgrade** record sends the upgrade emails.

The emails are sent in the language of the subscription. If the invoice feature or member card emailing is enabled, the invoice and member card are attached again according to your configuration.

>>>>> **Resend Email** does not send the **Subscription Approved** email which is sent when you approve a pending record. To send a payment link instead, use [Request Payment](/subscriptions-management/request-payment).

Change the text of the emails in **Membership Pro -> Emails & Messages**. See [Emails & Messages](/basic-setup/emails-messages).
