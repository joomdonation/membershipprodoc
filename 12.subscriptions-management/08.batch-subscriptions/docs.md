---
title: 'Batch Subscriptions'
media_order: 'batch-subscriptions.png,batch-extend-subscription-duration.png'
---

**Batch Subscriptions** changes several subscription records at once. At the moment it has one action: extend the end date of the selected subscriptions by a period you choose, for example 10 days, 2 weeks, or 1 month. Use it to give all members extra time after an outage, or as a goodwill gesture.

1. Go to **Membership Pro -> Subscriptions**. Use the filters to find the subscriptions.
2. Select the checkbox of each subscription to change.
3. Click **Actions -> Batch Subscriptions**. A popup window opens.

![batch-subscriptions](batch-subscriptions.png "batch-subscriptions")

## Extend Subscription Duration

Enter a number in **Extend Subscription Duration**, choose the unit (**Hours**, **Days**, **Weeks**, **Months**, or **Years**, default **Days**), and click **Process**. The number must be greater than 0.

![batch-extend-subscription-duration](batch-extend-subscription-duration.png "batch-extend-subscription-duration")

For each selected record:

- The period is added to the record's current **End Date**. The start date does not change.
- If the record was **Expired** and the new end date is in the future, it becomes **Active** again. The plugins for an active subscription run, so the subscriber gets their Joomla groups back.
- Records with other statuses (for example **Pending**) only get a new end date.
- No email is sent to the subscribers.

>>>>> A record whose end date is far in the past may stay **Expired** after the extension, because the new end date is still in the past. Extend by a longer period, or edit the end date of that record directly.

>>>>> The batch action changes only the selected records. If the subscriber has a newer renewal record, extend that one.
