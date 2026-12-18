---
title: 'Membership Pro Cleaner'
taxonomy:
    category:
        - docs
media_order: membershippro-cleaner.png
---

>>> The **System - Membership Pro Cleaner** plugin was removed in version 4.2.1 and is no longer part of Membership Pro. Use the **Membership Pro - Delete Incomplete Payment Subscriptions** scheduled task instead. See [Delete Incomplete Payment Subscriptions](/scheduled-tasks/delete-incomplete-payment-subscriptions).

## What It Did

Sometimes subscribers choose an online payment method but never complete the payment, for example by closing the browser after being redirected to PayPal. These subscription records stay in the system with **Pending** status. They don't affect how the system works, but you may want to delete them.

The scheduled task deletes the records of subscribers who selected an online payment method but did not complete payment, after the number of days you configure (**Days to delete incomplete payment subscriptions after**). Follow the [scheduled task page](/scheduled-tasks/delete-incomplete-payment-subscriptions) to set it up.

![Membership Pro cleaner settings](membershippro-cleaner.png "membershippro-cleaner")
