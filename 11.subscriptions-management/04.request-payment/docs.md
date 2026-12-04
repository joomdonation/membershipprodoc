---
title: 'Request Payment'
media_order: request-payment.png
published: true
---

Use **Request Payment** to email subscribers a link where they can pay for a pending subscription. This is useful in two cases.

- The subscriber chose **Offline Payment**, but now wants to pay online (PayPal, Stripe and so on).
- The subscriber signed up but the payment failed. Instead of asking them to sign up again, send the link so they can complete the payment.

## Send a Payment Request

1. Go to **Membership Pro -> Subscriptions**.
2. Select the checkbox of each subscription you want to send the request for.
3. Click **Actions -> Request Payment** in the toolbar.

![request-payment](request-payment.png "request-payment")

## What the Subscriber Receives

The subscriber receives an email with a link to the site's payment page for that subscription. They choose a payment method, pay, and the subscription becomes active as it would for a normal online payment. The link is built from the subscription's transaction ID.

Only the subscriber is emailed, and only if the record has a valid email address.

## Rules

- The record must have the **Pending** status. For any other status you see the message "Request payment can only be sent to Pending subscription record".
- The record must have an amount to pay. A free subscription gives the message "No payment is necessary for this subscription."
- If you select several records and one of them fails these checks, Membership Pro stops at that record. The records before it have already been sent.
- You need permission to manage subscriptions.

## Change the Email

Go to **Membership Pro -> Emails & Messages**, open the **Subscription Payment Messages** tab, and edit:

- **Request Payment Email Subject**
- **Request Payment Email Body**

Both must contain text, otherwise the request fails with an error. Use the `[PAYMENT_LINK]` tag in the body for the payment link. You can also use `[SUBSCRIPTION_DETAIL]` and the usual subscriber tags. See [Emails & Messages](/basic-setup/emails-messages).
