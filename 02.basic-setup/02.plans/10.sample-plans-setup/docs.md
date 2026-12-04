---
title: 'Sample Plans Setup'
published: true
---

These examples show which settings to use for common types of plans. Amounts are examples; use your own currency and prices.

## Manual Renewal Plan

Subscribers sign up, stay active for one period (for example one month) and renew manually before it expires.

- **Subscription Length**: 1 Month
- **Price**: 100 (charged for every period)
- **Recurring Subscription?**: No
- **Enable Renewal**: Yes

## Fixed Expiration Date

All subscriptions expire on the same day, whenever subscribers sign up.

- **Fixed Expiration Date**: 31 December (use the date you want)
- **Subscription Length**: 1 Year
- **Price**: 100

Every subscription expires on 31 December. After that date has passed, new sign-ups expire on 31 December of the next year. By default, subscribers pay the full price even if only a month remains. To charge for the remaining time only, set **Prorated Signup Cost** to **By Days** or **By Months**. See [Prorated Signup Cost](/basic-setup/plans/prorated-signup-cost-explanation).

## Plan with Setup Fee

Charge an extra fee on the first payment only.

- **Subscription Length**: 1 Month
- **Price**: 100
- **Setup Fee** (in **Advanced Settings**): 250

A new subscriber pays 350 (100 + 250). On renewal, whether manual or automatic, they pay only 100. The setup fee is charged again on upgrade unless **Apply Setup Fee on Upgrade** is **No** in **Membership Pro -> Configuration**.

## Automatic Renewal

The payment gateway charges subscribers every period. They don't need to return to renew.

- **Subscription Length**: 1 Month
- **Price**: 100 (charged every month)
- **Recurring Subscription?**: Yes

Make sure the payment plugin you use supports recurring payments.

## Automatic Renewal With Trial Duration

Subscribers get a trial period at a different price (lower, higher or free), then pay the regular price every period.

- **Subscription Length**: 1 Month
- **Price**: 100
- **Recurring Subscription?**: Yes
- **Trial Duration**: 1 Week
- **Trial Amount**: 0

Subscribers get one free week, then pay 100 every month automatically. See [Recurring Settings](/basic-setup/plans/recurring-settings).

## Trial Plan Without Renewal

Let subscribers try your site for a short time before they choose another plan.

- **Subscription Length**: 1 Week
- **Price**: 0 (or any price)
- **Enable Renewal**: No

The subscription expires after one week and can't be renewed.

## Lifetime Plan

Subscribers pay once (or nothing) and stay active forever.

- **Subscription Length**: 1 Year (not used for lifetime plans)
- **Price**: 0, or the price you want
- **Lifetime Membership?**: Yes
