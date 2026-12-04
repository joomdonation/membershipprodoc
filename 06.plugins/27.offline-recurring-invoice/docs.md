---
title: 'Offline Recurring Invoice'
taxonomy:
    category:
        - docs
media_order: offline-recurring-invoice.png
---

>>> The **System - Membership Pro Offline Recurring Invoice** plugin was removed in version 4.2.1 and is no longer part of Membership Pro. Use the **Membership Pro - Offline Recurring Invoice** scheduled task instead. See [Offline Recurring Invoice (scheduled task)](/scheduled-tasks/offline-recurring-invoice).

## When You Need It

Use this feature if:

- You have recurring subscription plans on your site, and
- You let subscribers sign up for these plans with an offline payment method.

## How It Works

The task finds offline subscriptions that expire soon. For each of them it:

1. Creates a renewal subscription record with **Pending** status.
2. Sends an invoice to the subscriber, so they know about the renewal and can pay it manually (for example by bank transfer).

After you receive the payment, approve (publish) the renewal record to extend the subscriber's membership.

## Set Up

1. Create and configure the scheduled task as described in [Offline Recurring Invoice (scheduled task)](/scheduled-tasks/offline-recurring-invoice).
2. Go to **Membership Pro -> Emails & Messages**, open the **Recurring Subscription Messages** tab and set up the email sent to subscribers with the invoice:
   - **Offline Recurring Email Subject**
   - **Offline Recurring Email Body**

![Offline recurring invoice settings](offline-recurring-invoice.png "offline-recurring-invoice")
