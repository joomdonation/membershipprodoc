---
title: 'PayPal Pro'
visible: true
---

The PayPal Pro plugin (`os_paypal_pro`) lets subscribers pay by credit card on your site through PayPal Payments Pro. It supports recurring payments. It is sold separately and does not come with Membership Pro.

## Install the Plugin

After you buy the plugin, extract **os_osm_paypal_pro_unzip_first.zip** to get **os_osm_paypal_pro.zip**. Install that file in **Membership Pro -> Payment Plugins**. See [Install a New Payment Plugin](/basic-setup/payment-plugins#install-a-new-payment-plugin) for the steps.

## Configure the Plugin

1. Click the plugin to edit it. Get your **API Username**, **API Password** and **API Signature** by following [PayPal's instructions](https://developer.paypal.com/docs/archive/nvp-soap-api/apiCredentials/#api-signatures). Enter them in the plugin settings, then publish the plugin.
2. If you use recurring plans, set the IPN URL of your PayPal account to `https://yoursite.com/index.php?option=com_osmembership&task=payment_confirm&payment_method=os_paypal_pro`. Replace `yoursite.com` with your domain. See [PayPal's IPN setup instructions](https://developer.paypal.com/docs/ipn/integration-guide/IPNSetup/#setting-up-ipn-notifications-on-paypal).
