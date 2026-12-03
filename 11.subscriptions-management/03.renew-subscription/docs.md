---
title: 'Renew Subscription'
media_order: renew-subscription.png
---

Use **Renew Subscription** to renew one or more subscriptions from the administrator area, for example when a member pays you in cash or by bank transfer outside of the site.

1. Go to **Membership Pro -> Subscriptions**.
2. Select the checkbox of each subscription you want to renew. You can select several records.
3. Click **Actions -> Renew Subscription** in the toolbar.

![renew-subscription](renew-subscription.png "renew-subscription")

## What Happens

For each selected record, Membership Pro creates a new **Renewal** record for the same user and plan. The original record is not changed.

- The new record is **Active** right away. The plugins for an active subscription run, so user groups and other integrations are updated.
- The profile data and the payment method are copied from the selected record. The payment date is set to now.
- The start date follows the normal renewal rule. If the subscriber still has an active subscription for the plan, the new period starts when it ends. Otherwise it starts now. The end date comes from the plan duration.
- The fees are calculated from the plan, including your tax rules. If the plan has exactly one renew option, that option's price and duration are used. If it has several, or none, the normal plan price is used.
- No payment is taken. Make sure you have received the money before you renew.
- The subscriber and the administrators receive the **Subscription Renewal** emails. You can change them in **Membership Pro -> Emails & Messages**. See [Emails & Messages](/basic-setup/emails-messages).

>>>>> Select the most recent record of each subscriber. If you select an old record, the renewal is still created from the user's latest end date, but profile data is copied from the record you selected.

Related pages: [Renew Options](/basic-setup/plans/renew-options) and [Renew Membership](/frontend-items/renew-membership) (renewal by the subscriber on the site).
