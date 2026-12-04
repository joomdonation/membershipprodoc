---
title: 'Cancel a Recurring Subscription'
taxonomy:
    category:
        - docs
---

Cancel a recurring subscription to stop future payments, for example when a member asks you to end their automatic billing. Membership Pro sends the cancellation to the payment gateway, so you do not have to log in to the gateway to do it.

This applies only to recurring subscriptions. A one-time payment has no future charges, so there is nothing to cancel.

Cancelling does **not** end the membership right away and does **not** return any money. The subscription stays valid until its end date. To return a payment, see [Refund a Subscription](/subscriptions-management/refund-subscription).

## Supported Payment Plugins

Cancelling depends on the payment plugin which was used for the subscription.

| Payment plugin | Notes |
| --- | --- |
| [PayPal](/basic-setup/payment-plugins/paypal) | Needs the REST API credentials in the plugin. See [Advanced Settings](/basic-setup/payment-plugins/paypal#advanced-settings). |
| [Authorize.net](/basic-setup/payment-plugins/authorize-net) | |
| [Offline Payment](/basic-setup/payment-plugins/offline-payment) | No gateway is involved. See [Offline Payment](#offline-payment) below. |
| [PayPal Pro](/basic-setup/payment-plugins/paypal-pro) | |
| [Stripe](/basic-setup/payment-plugins/stripe) | |
| [Stripe Checkout](/basic-setup/payment-plugins/stripe-checkout) | |
| Mollie (`os_ideal`) | |
| PayFast | |

For other payment plugins, cancel the recurring payment in your account at the payment gateway.

## Cancel From the Administrator Area

1. Go to **Membership Pro -> Subscriptions**.
2. Click the subscription to open it. If the member has several records for the plan, open the most recent one.
3. Click **Cancel subscription** in the toolbar.
4. Confirm the question **Are you sure you want to cancel this recurring subscription?**

When the gateway accepts the request, you see the message **Subscription Cancelled**. If it refuses, you see the error from the payment plugin and the record is not changed.

### When the Button Is Shown

The **Cancel subscription** button appears only if all of these are true:

- The record is saved and has a **Subscription ID**, which is the ID of the recurring payment.
- It is not already marked as **[Recurring Cancelled]**.
- Its payment method is installed, **published**, and supports cancellation (see the table above). If you unpublish a payment plugin, you can no longer cancel its subscriptions from Membership Pro.

You also need the **Manage Subscriptions** permission. To grant it, click **Options** in **Membership Pro -> Configuration** and open the permissions.

The same button is available to staff who manage subscriptions on the website. See [Manage Subscriptions](/frontend-items/manage-subscriptions).

## What Happens After Cancelling

- No further payments are taken through the cancelled recurring payment.
- The list shows **[Recurring Cancelled]** under the status of the record.
- The status and the end date do not change. The member keeps access until the subscription expires. User groups and other integrations are updated at that time, as for any expired subscription.
- The subscriber and the notification email addresses (or the plan's own notification emails) receive the **Recurring Subscription Cancel Email**. You can edit both versions in **Membership Pro -> Emails & Messages**. See [Emails & Messages](/basic-setup/emails-messages).
- The remaining email reminders of that member for the plan are marked as sent, so the member does not receive them.
- Plugins which react to a cancellation run. For example, [ActiveCampaign](/integration/newsletters-integration) can remove tags from the contact.

>>>>>> You cannot undo a cancellation in Membership Pro. To be billed automatically again, the member has to subscribe or renew with a new recurring payment.

If you also want to remove access now, edit the record and change the status or the **Subscription End Date**. See [Add New Subscription](/subscriptions-management/add-new-subscription#changing-the-status).

## Offline Payment

For a recurring plan paid with Offline Payment, there is no automatic charge. Cancelling stops the follow-up for the next period:

- The record and the member's other Offline Payment records for the same plan are marked as cancelled.
- Membership Pro no longer creates the next offline recurring subscription or sends the offline recurring email. See [Offline Recurring Invoice](/scheduled-tasks/offline-recurring-invoice).

A pending record which was already created for the next period is not deleted. Delete it if you do not expect the payment.

## Let Members Cancel Themselves

Members can cancel from the **My Subscriptions** tab of the [User Profile](/frontend-items/user-profile) page. After cancelling, the member sees the **Recurring Subscription Cancel Message**. See [Subscriber Actions](/frontend-items/subscriber-actions#cancel-a-recurring-subscription).

You control this with **Enable User Cancel Recurring Subscription** in **Membership Pro -> Configuration** (**General** tab, **Subscription Settings**):

- **Yes** (default): members see the **Cancel Subscription** button and can cancel on their own.
- **No**: members cannot cancel. Only administrators and staff with the **Manage Subscriptions** permission can cancel. Tell your members how to ask for a cancellation, for example in the intro text of the User Profile menu item.

The setting does not affect the button on the subscription edit screen. It also cannot stop a member from cancelling in their own account at the payment gateway, for example in PayPal.

## Cancellations Made Elsewhere

- **Upgrades**: when a member upgrades from a recurring subscription, Membership Pro tries to cancel the old recurring payment. If the payment plugin cannot do it, the old payment may continue, so check your gateway. See [Upgrade Options](/basic-setup/plans/upgrade-options).
- **At the payment gateway**: PayPal notifies Membership Pro when a subscription is cancelled in PayPal, and the record is marked as cancelled. Do not expect this from every gateway. If you cancel in the gateway's own dashboard, check the record in Membership Pro afterwards.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| There is no **Cancel subscription** button | Check the conditions in [When the Button Is Shown](#when-the-button-is-shown). For PayPal, enter the REST API credentials for the current environment (live or sandbox). |
| You see an error from the gateway | Check the credentials and environment of the payment plugin, and look up the **Subscription ID** in your gateway account. It may already be cancelled or belong to another account or environment. |
