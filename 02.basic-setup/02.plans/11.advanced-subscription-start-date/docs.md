---
title: 'Advanced Subscription Start Date'
published: true
---

By default, a subscription starts at the moment the subscriber signs up. Use the plan's **Subscription Start Date Option** to start subscriptions later, on a date you or the subscriber choose.

The option is in the **Advanced Settings** box of the plan form. It appears only for saved plans that are not recurring.

## Start Date Options

- **Register Date**: the default. The subscription starts when the subscriber signs up.
- **Fixed Date**: all subscriptions of the plan start on the date and time you enter in **Fixed Subscription Start Date**.
- **Determine By Customer**: each subscriber chooses their own start date. To set it up:
  1. Create a **Date** custom field and publish it. See [Custom Fields](/basic-setup/custom-fields). Consider setting **Hide On Membership Renewal** to **Yes**, so the date can be chosen only for a new subscription.
  2. In the plan, select that field in **Subscription Start Date Field**.

  The subscription starts on the chosen date, at the current time of day. If the subscriber leaves the field empty, the subscription starts on the sign-up date.

## Renewals

A subscriber who still has an active subscription to the same plan starts the renewal when that subscription ends, whatever the option (except **Determine By Customer**, where the chosen date wins). So **Fixed Date** applies only when the subscriber has no active subscription to the plan. Membership Pro treats an expired subscription as active for this purpose only if **Always use expired date of previous subscription as start date of the renewal subscription** is **Yes** in Configuration.

## Trigger onMembershipActive on the Start Date

When a subscription becomes active (payment completed, or an administrator approves an offline payment), Membership Pro triggers the **onMembershipActive** event. This is what assigns Joomla user groups, subscribes users to mailing lists and so on.

By default, this happens at sign-up even if the start date is in the future, so subscribers receive their access earlier than the subscription start date. This is fine in most cases. If it is a problem, for example because you use Joomla groups to give discounts in a shopping cart, make Membership Pro wait until the start date:

1. Go to **System -> Plugins** and make sure **Task - Membership Pro** is enabled.
2. Go to **System -> Scheduled Tasks** and create a task of type **[Membership Pro - Trigger Active Event](/scheduled-tasks/trigger-active-event)**.

Once this task is enabled, Membership Pro triggers the event for subscriptions with a future start date only when the start date arrives. Plans on **Register Date** are not affected.
