---
title: 'Limit Subscriptions'
media_order: limit-subscriptions-plugin.png
---

Use this plugin to set the maximum number of subscriptions a plan accepts, for example 50. When the limit is reached, nobody can sign up for the plan, and the plan can be unpublished automatically.

## Enable the Plugin

1. Go to **System -> Plugins**, find **Membership Pro - Limit Subscriptions** and enable it.
2. Edit a plan and open the **Max Subscriptions Setting** tab.
3. Enter a number in **Max Number Of Subscriptions**. Leave it empty for no limit.
4. Save the plan.

![Limit Subscriptions plugin](limit-subscriptions-plugin.png "limit-subscriptions-plugin")

## Plugin Settings

Open the plugin in **System -> Plugins** to change these options.

- **Show On Frontend**: shows the **Max Subscriptions Setting** tab on the front-end add/edit plan form. Default **No**.
- **Exclude Group Members**: when **Yes**, members added by the group membership plugin are not counted towards the limit. Default **No**.
- **Unpublish Plan When Limit Reached**: when **Yes**, the plan is unpublished once the limit is reached. When **No**, the plan stays published but users cannot subscribe to it. Default **Yes**.

## How It Works

- The plugin counts the plan's active and expired subscriptions. Pending subscriptions are not counted.
- The check runs when a subscription becomes active. At that point the plan is unpublished if the limit is reached and **Unpublish Plan When Limit Reached** is **Yes**.
- Users cannot sign up for a plan that has reached its limit.
- Because expired subscriptions still count, the limit is the total number of subscribers over time, not the number of current members.
