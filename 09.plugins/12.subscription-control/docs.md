---
title: 'Membership Pro - Subscription Control'
taxonomy:
    category:
        - docs
media_order: subscription_control_settings.png
---

Use this plugin to link the life cycle of plans together. When a subscription to a plan becomes active, it can expire the subscriber's subscriptions to other plans. When a subscription expires, it can sign the subscriber up for other plans. A typical use is upgrades: a "Premium" subscription replaces the "Basic" one, and a "Trial" plan is followed by a "Basic" plan.

## Set Up

1. Go to **System -> Plugins**, find **Membership Pro - Subscription Control** and enable it.
2. Edit a plan and open the **Subscription Control Settings** tab.
3. Choose the plans in each list, then save the plan.

![Subscription Control Settings tab](subscription_control_settings.png "subscription_control_settings")

## Settings on the Plan

- **When Subscription Active -> Expiring From Plans**: when a subscription to this plan becomes active, the user's active and pending subscriptions to the selected plans are expired immediately.
- **When Subscription Expired -> Subscribe To Plans**: when a subscription to this plan expires, the user is subscribed to the selected plans.

## Plugin Settings

- **Show On Frontend**: shows the tab on the front-end add/edit plan form. Default **No**.

## How It Works

- Expiring a subscription sets its end date to now and triggers the normal expiration events, so other plugins react to it too.
- The new subscriptions created when a subscription expires copy the subscriber's details from the expired subscription. They are created through the Membership Pro API, the same way as subscriptions added by code.
- If the user still has another active subscription to the same plan, nothing is created.
- Both actions apply only to subscriptions that belong to a Joomla user account.
