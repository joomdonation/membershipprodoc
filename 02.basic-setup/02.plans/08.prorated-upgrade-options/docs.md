---
title: 'Prorated Upgrade Options'
published: true
---

The **Prorated** setting of an [upgrade option](/basic-setup/plans/upgrade-options) controls how Membership Pro treats the time and money left on the subscriber's current subscription when they upgrade. Without it, the old subscription ends at once and the subscriber pays the full upgrade price.

## Options

| Option | New subscription duration | Amount to pay |
| ------ | ------------------------- | ------------- |
| **No** | Normal length of the new plan. | The upgrade option **Price**. |
| **By Time** | Normal length plus the time left on the old subscription. | The upgrade option **Price**. |
| **By Price** | Normal length of the new plan. | The upgrade option **Price** minus the value left on the old subscription. |
| **Keep Duration** | Same start and end dates as the old subscription. | The upgrade option **Price**. |
| **Keep Duration, Price Prorated From Original Plan** | Same start and end dates as the old subscription. | The value left on the old subscription (not the upgrade option price). |
| **Keep Duration, Price Prorated From Upgrade Plan** | Same start and end dates as the old subscription. | The new plan's price for the time left. |

## By Time

The remaining active time of the old subscription is added to the new one. For example, a subscriber with 2 months left who upgrades to a 6-month plan gets a subscription of 6 months plus the 2 remaining months.

## By Price

The value left on the old subscription is deducted from the upgrade price.

`VALUE_LEFT = AMOUNT_PAID * (DAYS_LEFT + 1) / LENGTH_IN_DAYS`

- `AMOUNT_PAID` is the gross amount of the subscriber's latest active subscription to the old plan (what they actually paid, including tax and fees).
- `DAYS_LEFT` is the number of days until that subscription ends.
- `LENGTH_IN_DAYS` is the old plan's subscription length in days. Weeks count as 7 days, months as 30 days and years as 365 days.

Example: the old plan cost $30 for 30 days and the subscriber has 9 days left, so `VALUE_LEFT = 30 * 10 / 30 = $10`. If the upgrade option costs $50, the subscriber pays $40. The price never goes below 0.

## Keep Duration

The new subscription gets the same start and end dates as the old one. The subscriber pays the upgrade option price. If Membership Pro can't find the old active subscription, it calculates dates normally.

## Keep Duration, Price Prorated From Original Plan

The dates are kept as above. The amount to pay is the value left on the old subscription, calculated with the same formula as **By Price**. The upgrade option **Price** is not used.

## Keep Duration, Price Prorated From Upgrade Plan

The dates are kept as above. The amount to pay is the **new** plan's price for the time left:

`AMOUNT = UPGRADE_PLAN_PRICE * (DAYS_LEFT + 1) / UPGRADE_PLAN_LENGTH_IN_DAYS`

>>>>> The two **Keep Duration, Price Prorated** options calculate the amount only when the new plan is a one-time (non-recurring) plan. For a recurring plan, the amount is the upgrade option **Price**.

The upgrade form already shows the prorated amount, so subscribers see what they will pay before they continue.
