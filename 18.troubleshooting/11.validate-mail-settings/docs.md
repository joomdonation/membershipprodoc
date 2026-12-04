---
title: 'Validate Mail Settings'
---

Before asking for support on an email problem, check that Joomla itself can send email from your site.

## Symptom

Membership Pro emails are not delivered.

## Cause

Membership Pro sends email through Joomla. If Joomla's mail settings are wrong, no extension on the site can send email.

## Fix

1. Go to **System -> Global Configuration -> Server** and look at the **Mail** section.
2. Click **Send Test Mail**, or create a test user:
   1. Go to **Users -> Manage** and create a new user with an email address you can read.
   2. Check whether that address receives the account notification.
3. If the email does not arrive, correct the mail settings in **System -> Global Configuration -> Server** (mailer, sender address, SMTP details) or ask your hosting provider.
4. If Joomla email works but Membership Pro email does not, continue with [Use Email Logs](/troubleshooting/use-email-logs) and [Don't receive email when subscribe to plan](/troubleshooting/dont-receive-email-when-subscribe-to-plan).
