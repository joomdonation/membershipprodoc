---
title: Stripe
visible: true
---

The Stripe plugin (`os_stripe`) lets subscribers pay by credit card on your site through Stripe. It supports recurring payments. It is sold separately and does not come with Membership Pro.

## Install the Plugin

After you buy the plugin, unzip **os_osm_stripe_unzip_first.zip** to get **os_osm_stripe.zip**. Install that file in **Membership Pro -> Payment Plugins** like any other payment plugin. See [Install a New Payment Plugin](/basic-setup/payment-plugins#install-a-new-payment-plugin) for the steps.

## Configure the Plugin

1. Click the plugin to edit it, enter its settings and publish it. Get the API keys from your Stripe account by following [Stripe's instructions](https://stripe.com/docs/keys#api-keys).
2. If you use recurring plans, add a webhook endpoint in your Stripe account (see [Stripe's instructions](https://stripe.com/docs/webhooks/setup#add-endpoint-dashboard)):
   - **URL**: `https://domain.com/index.php?option=com_osmembership&task=recurring_payment_confirm&payment_method=os_stripe`. Replace `domain.com` with your domain.
   - **Event**: select `invoice.payment_succeeded`.
