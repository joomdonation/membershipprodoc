---
title: 'Don''t receive email when subscribe to plan'
---

A subscriber signs up for a plan, but neither the subscriber nor you (as administrator) receive any email. Work through these checks in order.

## Symptom

No confirmation email reaches the subscriber and no notification reaches the administrator after a subscription.

## Cause

Usually the mail server or the Joomla mail settings are wrong. Less often, the sender settings in Membership Pro are rejected by the mail server, or the mail is accepted but not delivered.

## Fix

1. **Check Joomla mail settings.** Go to **System -> Global Configuration -> Server** and look at the **Mail** section. Click **Send Test Mail**. If the test email does not arrive, correct the settings (or ask your hosting provider) until it does. See [Validate Mail Settings](/troubleshooting/validate-mail-settings).
2. **Check the sender in Membership Pro.** Go to **Membership Pro -> Configuration**. On the **General** tab, look at **Mail Settings**. If **From Name** and **From Email** are filled in, empty them and test again. If email now works, the custom sender is being rejected. Use a sender address the mail server accepts, or leave the fields empty to use the Joomla settings.
3. **Test with a different email address.** Some mail servers cannot deliver to certain providers such as Gmail or Hotmail. If another address works, ask your hosting provider to investigate delivery to the failing provider.
4. **Check the emails log.** Turn on **Log Emails**, repeat the test, and open **Membership Pro -> Tools -> Emails Log**. If the email is listed, Membership Pro handed it to Joomla, and the problem is in mail delivery. Ask your hosting provider to check the server mail logs. See [Use Email Logs](/troubleshooting/use-email-logs).
