---
title: 'Membership Pro - K2 Groups'
taxonomy:
    category:
        - docs
---

The **Membership Pro - K2 Groups** plugin assigns subscribers to a K2 user group when their subscription becomes active. It can also move them to another K2 group when the subscription expires. Use it to give subscribers specific permissions in K2.

>>>>> The plugin only works when the K2 component (`com_k2`) is installed and enabled.

## Enable the Plugin

1. Go to **System -> Plugins**.
2. Find **Membership Pro - K2 Groups** and set its status to **Enabled**.
3. Optional: open the plugin and set **Show On Frontend** to **Yes** if you want the settings to appear in the frontend add/edit plan form. Default **No**.

## Configure a Plan

Edit the plan and open the K2 groups tab (the English language file labels it **Ke Groups Settings**). It has two settings:

- **Assign To K2 Group**: the K2 group subscribers are assigned to when they subscribe to this plan.
- **Assign To K2 Group When Subscription Expired**: the K2 group subscribers are assigned to when their subscription to this plan expires.

Leave a setting on **Select K2 Group** to do nothing for that event.

## How It Works

- When a subscription is activated, the user's K2 group is set to the selected group. If the user has no K2 user record yet, one is created.
- When a subscription expires, the user's K2 group is set to the **expired** group. If the subscriber has renewed the same plan and still has an active subscription to it, nothing changes.
- A K2 user belongs to only one group, so each change replaces the previous K2 group.
- Subscriptions without a Joomla user account (guest subscriptions) are ignored.
