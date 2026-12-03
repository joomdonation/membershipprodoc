---
title: Payrexx
visible: true
published: true
media_order: payrexx-webhook.png
---

The **os_payrexx** plugin lets subscribers pay through your Payrexx installation. Payrexx sends a notification to your site when a payment is completed, and Membership Pro activates the subscription.

## Install the Plugin

When you purchase the payment plugin, you will receive a zip file called **os_osm_payrexx.zip**.

1. Go to **Membership Pro -> Payment Plugins**.
2. Install the zip file as any other payment plugin. See [Install a New Payment Plugin](/basic-setup/payment-plugins#install-a-new-payment-plugin) if needed.

## Configure the Plugin

Go to **Membership Pro -> Payment Plugins**, click **os_payrexx** and set:

- **Instance Name**: The part of your Payrexx URL that identifies your installation. For example, if your Payrexx URL is `https://joomdonation.payrexx.com`, the Instance Name is **joomdonation**.
- **API Key**: Log in to your Payrexx installation, go to **Integrations -> API & Plugins** and copy the API Key.
- **Order Prefix**: Optional. Text added before the ID of the payment record when it is sent to Payrexx.
- **Icon**: An image to show instead of the plugin title. See [Show Icons Instead of Titles](/basic-setup/payment-plugins#show-icons-instead-of-titles).
- **Payment Processing Fee ($)** and **Payment Processing Fee (%)**: A fixed and/or percentage fee added to the amount the subscriber pays. See [Add a Processing Fee](/basic-setup/payment-plugins#add-a-processing-fee).
- **Enable Log**: Keep **No** unless the Membership Pro support team asks you to turn on logging for debugging.

Publish the plugin when you finish.

## Set Up the Webhook

Payrexx notifies your site about each transaction through a webhook. Create it in your Payrexx installation:

1. Go to **Integrations -> Webhooks** and create a new webhook.
2. Set **Webhook URL** to the following address, replacing `https://domain.com/` with your site URL:

   `https://domain.com/index.php?option=com_osmembership&task=payment_confirm&payment_method=os_payrexx`

3. Set **Events** to **Transactions** only.
4. Set **Webhook Type** to **Normal (PHP-Post)**.

![Payrexx webhook settings](payrexx-webhook.png "Payrexx webhook settings")
