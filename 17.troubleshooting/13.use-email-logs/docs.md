---
title: 'Use Email Logs'
published: true
---

The emails log shows every email Membership Pro handed to Joomla for sending. Use it to find out whether a missing email was sent at all.

## Symptom

An administrator or subscriber does not receive an email from your site.

## Cause

Either Membership Pro did not send the email, or it sent it but the mail server did not deliver it. The log tells you which.

## Fix

1. Go to **Membership Pro -> Configuration**. On the **General** tab, under **Mail Settings**, set **Log Emails** to **Yes** and save.
2. Repeat the action that should send an email. For a paid plan, complete the payment or use the offline payment method.
3. Go to **Membership Pro -> Tools -> Emails Log**. The list shows the **Subject**, **Email**, **Sent To** (administrator or subscriber), **Sent At Time** and **Type** of each email. Use the search and type filter to find your test email.

Then check:

- **The email is in the log.** Membership Pro called Joomla to send it. If it is not delivered, try another email address, then ask your hosting provider to check why the mail server did not deliver it. Delivery is the mail server's job.
- **The email is not in the log.** Membership Pro did not try to send it. Contact support.

>>>>> The log can grow quickly. You can clean it automatically with the [Clean Emails Log](/scheduled-tasks/clean-emails-log) scheduled task. Turn **Log Emails** off when you finish testing.
