---
title: 'Virtuemart Shopper Groups'
taxonomy:
    category:
        - docs
---

The **Membership Pro - Virtuemart Shopper Groups** plugin adds subscribers to selected VirtueMart shopper groups when their subscription becomes active. It removes them from selected groups when the subscription expires. Use it to give members special VirtueMart prices or discounts.

>>>>> The plugin only works when VirtueMart (`com_virtuemart`) is installed and enabled.

## Enable the Plugin

1. Go to **System -> Plugins**.
2. Find **Membership Pro - Virtuemart Shopper Groups** and set its status to **Enabled**.
3. Optional: open the plugin and set **Show On Frontend** to **Yes** if you want the settings to appear in the frontend add/edit plan form. Default **No**.

## Configure a Plan

Edit the plan and open the **Virtuemart Shopper Groups Settings** tab. It has two lists (select several groups with Ctrl/Cmd-click):

- **When Subscription Active -> Assign To Shopper Groups**: the shopper groups subscribers are added to when their subscription becomes active.
- **When Subscription Expired -> Remove From Shopper Groups**: the shopper groups subscribers are removed from when their subscription expires.

## How It Works

- On activation, the user is added to each selected group they are not already in.
- On expiry, the user is removed from the selected groups. If the user still has an active subscription to the same plan (for example after renewing), nothing is removed. A group is also kept if another active plan of the user assigns that group.
- Subscriptions without a Joomla user account (guest subscriptions) are ignored.
