---
title: 'Stripe Checkout'
visible: true
media_order: signing_secret.png
---

The Stripe Checkout plugin (`os_stripecheckout`) sends subscribers to a payment page hosted by Stripe. It supports recurring payments. It is sold separately and does not come with Membership Pro.

## Install the Plugin

After you buy the plugin, unzip **os_osm_stripecheckout_unzip_first.zip** to get **os_osm_stripecheckout.zip**. Install that file in **Membership Pro -> Payment Plugins** like any other payment plugin. See [Install a New Payment Plugin](/basic-setup/payment-plugins#install-a-new-payment-plugin) for the steps.

## Configure the Plugin

1. Add a webhook endpoint in your Stripe account (see [Stripe's instructions](https://stripe.com/docs/webhooks/setup#add-endpoint-dashboard)):
   - **URL**: `https://domain.com/index.php?option=com_osmembership&task=recurring_payment_confirm&payment_method=os_stripe`. Replace `domain.com` with your domain.
   - **Events**: select `checkout.session.completed` and `invoice.payment_succeeded`.
2. Click the plugin to edit it, enter its settings and publish it:
   - **API keys**: get them by following [Stripe's instructions](https://stripe.com/docs/keys#api-keys).
   - **Signing Secret**: open the webhook endpoint you just created in Stripe and click **Reveal** to see it.

![Stripe webhook signing secret](signing_secret.png "Stripe webhook signing secret")
