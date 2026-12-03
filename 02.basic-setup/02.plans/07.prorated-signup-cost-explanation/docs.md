---
title: 'Prorated Signup Cost'
media_order: pro-rated-signup-cost.png
---

On a plan with a fixed expiration date, every subscription expires on the same day, such as 31 December, whenever the customer signs up. By default, new subscribers pay the full price even if only a month remains. **Prorated Signup Cost** lets you charge only for the time that is left.

## Set It Up

1. Edit the plan and set **Fixed Expiration Date** on the **Basic Information** tab.
2. Save the plan. **Prorated Signup Cost** appears below the date.
3. Choose **By Days** or **By Months**, then save again.

![Prorated signup cost](pro-rated-signup-cost.png "pro-rated-signup-cost")

The options are **No** (default, full price), **By Days** and **By Months**. The setting applies to new sign-ups only. Renewals and upgrades are priced as usual.

## By Days

The price is multiplied by the number of days left until the expiration date, including today, and divided by 365.

Example: the plan costs $365 (about $1 per day) and expires on 31 December 2026. Someone who signs up on 16 November 2026 has 45 days left plus today, so they pay 46 / 365 x $365 = $46. The next day they pay $45, and so on.

## By Months

The price is multiplied by the number of months left, and divided by 12. A started month counts as a full month, and the current month is included.

Example: the plan costs $120 ($10 per month) and expires on 31 December 2026. Someone who signs up on 16 November 2026 pays 2 x $10 = $20. If they sign up on 16 December, they pay $10.

## Notes

- If the plan's **Subscription Length** is in years (for example 2 years), the price is divided by that many years (730 days or 24 months).
- Use **Overlap Period** on the **Basic Information** tab to avoid very short subscriptions. If a customer signs up when fewer days than this remain, the subscription runs to the following year instead. The prorated price does not take the overlap period into account, so those customers still pay only for the days up to the nearest expiration date. Avoid combining the two unless that is what you want. See [Basic Information](/basic-setup/plans/add-new-plan-basic-information).
- A recurring plan can't have a fixed expiration date, so prorating doesn't apply to it.
