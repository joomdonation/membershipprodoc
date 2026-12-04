---
title: 'Subscriber Actions'
media_order: 'cancel_recurring_subscriptions.png,update_credit_card.png,user_profile.png,renew_membership.png,upgrade_membership.png'
---

Subscribers can manage their membership from the frontend of your site: update their profile, renew, upgrade, cancel a recurring subscription and update the credit card used for recurring payments. Most actions are available on the **User Profile** page, so a single [User Profile](/frontend-items/user-profile) menu item is enough to offer all of them.

## Update Profile

Create a menu item of type **Membership Pro -> User Profile**. Subscribers open the **Edit Profile** tab to change their profile details, username and password. Changes are applied to all of their subscription records.

![Update profile](user_profile.png "User Profile page")

## Renew Membership

Subscriptions expire after the period set in the plan, such as one month or one year. To let subscribers renew, create at least one of these menu items:

- A [User Profile](/frontend-items/user-profile) menu item. Renew options are shown below the tabs when **Show Renew Membership Options** is **Yes**.
- A [Renew Membership](/frontend-items/renew-membership) menu item, which shows only the renew options.

Subscribers choose a renew option, complete the payment, and their subscription is extended. The options available, and any discount for renewing early, come from the plan: see [Renew Options](/basic-setup/plans/renew-options) and [Early Renewal Discounts](/basic-setup/plans/early-renewal-discounts).

![Renew membership](renew_membership.png "Renew Membership page")

## Upgrade Membership

Upgrade rules let subscribers move to a plan with more access or a longer period. Create at least one of these menu items:

- A [User Profile](/frontend-items/user-profile) menu item. Upgrade options are shown when **Show Upgrade Membership Options** is **Yes**.
- An [Upgrade Membership](/frontend-items/upgrade-membership) menu item, which shows only the upgrade options.

Subscribers choose an upgrade option and complete the payment. The options come from the upgrade rules you create: see [Upgrade Options](/basic-setup/plans/upgrade-options).

![Upgrade membership](upgrade_membership.png "Upgrade Membership page")

## Cancel a Recurring Subscription

Subscribers can cancel a recurring subscription themselves from the **My Subscriptions** tab of the User Profile page. A **Cancel Subscription** button is shown next to an active subscription that was paid through a recurring payment. After the cancellation, the subscription shows **[Recurring Cancelled]** and no further payments are taken. The subscription itself is not ended: it stays active until its expiry date. Membership Pro sends the subscription cancel email and stops the renewal reminders for that plan.

Requirements:

- **Enable User Cancel Recurring Subscription** is **Yes** in **Membership Pro -> Configuration**, **General** tab, **Subscription Settings**. Default **Yes**. Set it to **No** to stop subscribers from cancelling, so that only administrators and staff can.
- The payment plugin used must be able to cancel the subscription at the gateway. Plugins that support it:

| Payment plugin | Notes |
|----------------|-------|
| [PayPal](/basic-setup/payment-plugins/paypal) | Needs the REST API credentials in the plugin: see [Advanced Settings](/basic-setup/payment-plugins/paypal#advanced-settings). Without them, the plugin cannot cancel. |
| [PayPal Pro](/basic-setup/payment-plugins/paypal-pro) | |
| [Authorize.net](/basic-setup/payment-plugins/authorize-net) | |
| [Stripe](/basic-setup/payment-plugins/stripe) | |
| [Stripe Checkout](/basic-setup/payment-plugins/stripe-checkout) | |
| Mollie (iDEAL plugin) | |
| PayFast | |

![Cancel a recurring subscription](cancel_recurring_subscriptions.png "Cancel Subscription button")

For other payment plugins, subscribers cannot cancel from your site. Ask them to contact you, then cancel the subscription at the payment gateway. Administrators can also cancel recurring subscriptions from the subscription record in the administrator area (see [Cancel a Recurring Subscription](/subscriptions-management/cancel-recurring-subscription)).

## Update the Credit Card

Subscribers who pay a recurring plan by credit card can replace the card used for future payments, for example when it expires. On the **My Subscriptions** tab, an **Update Credit Card** button appears next to the subscription. It opens a form where the subscriber enters the new card.

The button only appears if the payment plugin supports it. Plugins that support it:

- Stripe
- Stripe Checkout
- Authorize.net

![Update credit card](update_credit_card.png "Update Credit Card button")

>>>>> The subscription must be linked to a recurring payment at the gateway. One-off payments and subscriptions whose recurring payment was cancelled do not show the buttons.
