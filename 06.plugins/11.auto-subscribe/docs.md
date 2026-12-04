---
title: 'Membership Pro - Auto Subscribe'
media_order: membershippro-auto-subscribe.png
taxonomy:
    category:
        - docs
---

Use this plugin to subscribe users automatically to other plans when they subscribe to a plan. For example, a "Gold" plan can also give access to the "Newsletter" plan.

## Set Up

1. Go to **System -> Plugins**, find **Membership Pro - Auto Subscribe** and enable it.
2. Edit the main plan and open the **Auto Subscribe** tab.
3. In **Select Plans**, choose the plans users should be subscribed to automatically.
4. Save the plan.

![Auto Subscribe tab](membershippro-auto-subscribe.png "membershippro-auto-subscribe")

## Plugin Settings

- **Show On Frontend**: shows the **Auto Subscribe** tab on the front-end add/edit plan form. Default **No**.

## How It Works

- The extra subscriptions are created when the subscription to the main plan becomes active (after payment or approval).
- Each extra subscription is free: amount, discount, tax and fees are set to 0. It copies the subscriber's details and is linked to the main subscription.
- The main plan itself is not offered in the list, and the plugin never subscribes a user to the plan they just subscribed to.
- The extra subscriptions are created as active.
