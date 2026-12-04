---
title: 'Recurring Settings'
media_order: recurring_settings.png
---

A recurring plan charges subscribers automatically through the payment gateway, every subscription length, until they cancel or the number of payments you set is reached. The settings are in the right-hand column of the plan's **Basic Information** tab, in the **Recurring Settings** box.

![Recurring settings](recurring_settings.png "recurring_settings")

>>>>> Your payment plugin must support recurring payments. Offline payment does not charge automatically.

To make a plan recurring, set **Recurring Subscription?** to **Yes**. These settings then appear:

- **Trial Amount**: the price subscribers pay for the trial period. Enter 0 (or leave it empty) for a free trial.
- **Trial Duration**: the length of the trial, in **Days**, **Weeks**, **Months** or **Years**. It is usually shorter than the subscription length. If you set a trial duration, also set the **Trial Amount**.
- **Number Payments**: stop the subscription after this number of payments. Leave it empty to continue until the subscriber or an administrator cancels.

If you set **Number Payments**, two more options appear after you save the plan:

- **After Last Payment**: what happens when the period paid by the last payment ends. **No Change** lets the subscription expire. **Set Subscription To LifeTime** makes it a lifetime subscription. **Extend Subscription** extends it by the **Extend Subscription Duration** you enter.
- **Extend Subscription Duration**: the length and unit (**Minutes** to **Years**) used by **Extend Subscription**.

The **Reminders Settings** box also shows **Send Subscription End** for such plans, to remind subscribers that their subscription is about to end.

## Good to Know

- Saving a recurring plan clears **Fixed Expiration Date** and **Lifetime Membership?**, because they can't be combined with recurring payments.
- **Payment Day** (on the **Basic Information** tab) is available for monthly recurring plans (length 1 month). See [Basic Information](/basic-setup/plans/add-new-plan-basic-information).
- **Setup Fee** (in **Advanced Settings**) is added to the first payment of a recurring plan. See [Sample Plans Setup](/basic-setup/plans/sample-plans-setup).
- The **Subscription Start Date Option** setting isn't available for recurring plans.
