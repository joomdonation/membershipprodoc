---
title: 'Enable/Disable Reminders'
media_order: enable-disable-reminders.png
---

Use **Enable Reminders** and **Disable Reminders** to control whether selected subscriptions receive the renewal reminder emails. Enable them to send reminders again, for example when subscribers did not receive them. Disable them when you do not want these subscribers to be reminded.

1. Go to **Membership Pro -> Subscriptions**.
2. Select the checkbox of each subscription you want to change.
3. Click **Actions -> Enable Reminders** or **Actions -> Disable Reminders** in the toolbar.

![enable-disable-reminders](enable-disable-reminders.png "enable-disable-reminders")

## How It Works

Membership Pro remembers on every subscription record which reminders were already sent, so it never sends the same reminder twice. These actions change that memory.

- **Disable Reminders** marks every reminder (first, second, third and any extra reminders your plan has) as already sent. The subscription will not receive reminders any more.
- **Enable Reminders** clears the sent status and the sent dates of all reminders. The next time the reminder process runs, the subscription is checked again and receives the reminders it qualifies for, even if they were sent before.

The reminders are sent by the process described in [Setup Reminder](/basic-setup/setup-reminder), and they are only sent for plans which have reminders configured. Enabling reminders does not send anything immediately. A subscription only receives a reminder when it is inside the reminder period of its plan (for example, 7 days before it expires).

The edit form of a subscription shows **Reminder Emails Information**, where you can see which reminders were sent and which will not be sent.

>>>>> Reminders are also disabled automatically for older records when the same user renews a plan. This way a member who has already renewed does not get a reminder for the previous subscription.

>>>>> The confirmation message after clicking **Enable Reminders** reads "Reminder emails were successfully disabled...". This is only the wording of the message. The reminders are enabled.
