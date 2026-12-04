---
title: 'Plan Subscribing Restriction'
taxonomy:
    category:
        - docs
media_order: plans_restriction.png
published: true
---

Use this plugin to prevent users from signing up for a plan when they have an active subscription to any of the plans you choose. For example, you can stop a member of the 12 Months plan from buying the 6 Months plan.

## Set Up

1. Go to **System -> Plugins**, find **Membership Pro - Plan Subscribing Restrictions** and open it.
2. Click the **+** button to add a rule. For each rule, set:
   - **Target Plan**: the plan you want to protect.
   - **Block If Having Active Subscriptions Of These Plans**: the plans that block the target plan. If the user has an active subscription to any of them, they cannot subscribe to the target plan.
3. Enable the plugin and save.

![Plan Subscribing Restriction rules](plans_restriction.png "plans_restriction")

In the example above, a user with an active **9 Months Membership** or **12 Months Membership** subscription cannot subscribe to the **6 Months Membership** plan.

## Notes

- The rules apply only to logged-in users. Guests are not checked.
- Only active subscriptions block the user. Once those subscriptions expire, the user can subscribe to the target plan.
- Add one row per target plan.
