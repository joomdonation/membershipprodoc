---
title: 'Refund a Subscription'
taxonomy:
    category:
        - docs
---

Refund a subscription to return the payment to the member from within Membership Pro. The payment plugin sends the refund to the gateway, and the subscription is closed on your site at the same time.

## Supported Payment Plugins

Refunding depends on the payment plugin which was used for the subscription.

| Payment plugin | Notes |
| --- | --- |
| [PayPal](/basic-setup/payment-plugins/paypal) | Needs the REST API credentials in the plugin. See [Advanced Settings](/basic-setup/payment-plugins/paypal#advanced-settings). |
| [Authorize.net](/basic-setup/payment-plugins/authorize-net) | |
| PayPal Expanded Checkout | |
| [Stripe](/basic-setup/payment-plugins/stripe) | |
| [Stripe Checkout](/basic-setup/payment-plugins/stripe-checkout) | |
| Stripe Card | |
| Mollie (`os_ideal`) | Mollie must report the payment as refundable. |
| [Square Card](/basic-setup/payment-plugins/square-card) | |
| [Square Hosted Checkout](/basic-setup/payment-plugins/square-hosted-checkout) | |
| Pesapal | |

For other payment plugins, including Offline Payment, return the money yourself and then update the record by hand.

## Give Staff the Refund Permission

Super Users can refund. Other users need the **Refund Subscriptions** permission:

1. Go to **Membership Pro -> Configuration** and click **Options** in the toolbar.
2. Open the permissions, select the user group, set **Refund Subscriptions** to **Allowed**, and save.

The group also needs access to the subscriptions, for example the **Manage Subscriptions** permission.

## Refund a Payment

>>>>>> A refund moves real money (in live mode) and cannot be undone from Membership Pro. The whole payment of the record is refunded. You cannot enter a partial amount.

1. Go to **Membership Pro -> Subscriptions**.
2. Click the subscription which holds the payment you want to return. Each payment, including each renewal of a recurring subscription, has its own record and **Transaction ID**.
3. Click **Refund** in the toolbar.
4. Confirm the question **Are you sure you want to refund the payment for this subscription?**

When the gateway accepts the refund, you see the message **The subscription was successfully refunded** and the status changes to **Cancelled-Refunded**. If the gateway rejects it, you see an error message and the record is not changed.

### When the Button Is Shown

The **Refund** button appears only if all of these are true:

- The record is saved, its **Total Amount** is greater than zero, and it has a **Transaction ID** and a payment method.
- It was not already refunded from Membership Pro.
- The payment method is installed, **published**, and supports refunds (see the table above).
- You have the refund permission.

Staff who manage subscriptions on the website see the same button there. See [Manage Subscriptions](/frontend-items/manage-subscriptions).

The gateway has its own rules too, such as time limits or whether the payment is already settled. If a refund is refused, check the error message and your gateway's documentation.

## What Happens After a Refund

- The status changes to **Cancelled-Refunded** and the record is flagged as refunded.
- The plugins for an expired subscription run. For example, the member is removed from the plan's Joomla groups. See [Joomla Groups](/features/joomla-groups-integration).
- The record no longer gives access. Other active subscriptions of the member are not changed.
- Revenue figures on the dashboard no longer count the record as paid. It is counted as refunded.
- The start and end dates stay as they were.
- Membership Pro sends no email about the refund. Tell the member yourself, for example with [Mass Mail](/subscriptions-management/mass-mail-subscriptions). Your gateway may send its own notice.

## Refund a Recurring Subscription

A refund returns one payment only. By design, it does **not** cancel the recurring subscription, so future charges continue. To end a recurring membership and return the last payment:

1. [Cancel the recurring subscription](/subscriptions-management/cancel-recurring-subscription).
2. Refund the record of the payment you want to return.

If the member has records for earlier periods which are still active, they keep access through those records. Check the member's other records for the plan.

## Refunds Made Outside Membership Pro

A refund you make in the gateway's dashboard, or in cash or by bank transfer, does not update the record in Membership Pro. Update it by hand:

1. Open the subscription.
2. Set **Status** to **Cancelled-Refunded** and save.

Changing an **Active** record this way runs the plugins for an expired subscription. No money is moved.

Use **Cancelled-Refund Pending** while you still have to return the money. Membership Pro never sets this status itself.
