---
title: 'Upgrade Options'
media_order: plan_upgrade_options.png
---

Upgrade options let subscribers move from one plan to a higher-level plan, for example from **3 Months Membership** to **6 Months Membership** or **12 Months Membership**. You define the options on the plan subscribers upgrade **from**.

## Add Upgrade Options

1. Edit the plan subscribers upgrade from and open the **Upgrade Options** tab.
2. Click the **+** button to add a row.
3. For each row, set:
   - **To Plan**: the plan subscribers can upgrade to.
   - **Price**: the price of the upgrade.
   - **Prorated**: how the remaining time or money of the current subscription is handled. See [Prorated Upgrade Options](/basic-setup/plans/prorated-upgrade-options). Default **No**.
   - **Published**: set to **No** to hide the option without deleting it.
4. Save the plan.

![Upgrade options](plan_upgrade_options.png "plan_upgrade_options")

## How an Upgrade Works

When a subscriber upgrades from plan A to plan B:

1. Membership Pro creates a new subscription for plan B.
2. The subscription for plan A is marked **Expired** immediately, and its pending reminder emails are marked as sent. Group members of plan A are moved to plan B.
3. If the plan A subscription is recurring, Membership Pro asks the payment gateway to cancel it.

Because the old subscription ends right away, subscribers lose the time they have already paid for. Use the **Prorated** setting to give them credit for it.

The upgrade form is shown to subscribers who have an active subscription to the **from** plan. They can choose only options whose **To Plan** they are allowed to subscribe to (see **Subscribe Access** on the plan). If a subscriber has several active plans, plans they already hold are not offered.

If **Setup Fee** is set on the target plan, it is charged on upgrade unless you set **Apply Setup Fee on Upgrade** to **No** in **Membership Pro -> Configuration**.

>>>>>> Upgrading from one recurring plan to another recurring plan only works with payment gateways that let Membership Pro cancel the original recurring subscription through their API. PayPal, for example, does not support this. The Stripe payment plugin supports it. Test your gateway before offering such upgrades.
