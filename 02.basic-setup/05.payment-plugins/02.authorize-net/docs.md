---
title: Authorize.Net
media_order: 'authorize.net_plugin_parameters.png,webhook.png'
visible: true
---

The **os_authnet** plugin lets subscribers pay by credit card through Authorize.net. It supports one-time and recurring payments. It also lets admins refund a payment and subscribers cancel a recurring subscription.

## Configure the Plugin

In your Authorize.net account, go to **Account -> Account and API Settings -> API Credentials & Keys**. Get your **API Login ID**, **Transaction Key** and **Signature Key** (generate the keys if needed).

Then go to **Membership Pro -> Payment Plugins**, click **os_authnet** and set:

- **Environment**: **Sandbox** for testing, **Live** for real payments. The credential fields below change with this choice.
- **API Login** / **Sandbox API Login**: your API Login ID.
- **Transaction Key** / **Sandbox Transaction Key**: your transaction key.
- **Signature Key** / **Sandbox Signature Key**: your signature key. Needed for recurring plans. Membership Pro uses it to verify that webhook notifications come from Authorize.net.
- **Icon**: an image to show instead of the plugin title. See [Show Icons Instead of Titles](/basic-setup/payment-plugins#show-icons-instead-of-titles).
- **Payment Processing Fee ($)** and **Payment Processing Fee (%)**: a fixed and/or percentage fee added to the amount the subscriber pays.
- **Enable Log**: default **No**. Set to **Yes** only for debugging, when support asks.

![Authorize.net plugin settings](authorize.net_plugin_parameters.png "Authorize.net plugin settings")

Sandbox mode sometimes does not work well, even though live mode does. To test in sandbox mode anyway, you can use this shared test account:

- **API Login**: `2Sht9m67PD`
- **Transaction Key**: `35J2rq5d6LtJ2Yg6`

## Configure the Webhook

If you have recurring plans, set up a webhook so that Authorize.net tells Membership Pro about each recurring charge. Membership Pro then renews the subscription.

1. In your Authorize.net account, go to **Account -> Account and API Settings -> API Credentials & Keys -> Webhooks** and create a new webhook.
2. Set the webhook URL to `https://yourdomain.com/mp_authnet_webhook.php`. Replace `yourdomain.com` with your site's domain.
3. Select the event **Authcapture Created** (`net.authorize.payment.authcapture.created`).

![Authorize.net webhook](webhook.png "Authorize.net webhook")

Membership Pro processes only this event. If a **Signature Key** is entered and the webhook's signature does not match it, the notification is ignored.

## Silent Post URL (Old Versions)

Membership Pro 4.4.2 and older do not support webhooks. They need the **Silent Post URL** of your Authorize.net account set to:

`https://yourdomain.com/index.php?option=com_osmembership&task=recurring_payment_confirm&payment_method=os_authnet`

See [Authorize.net's instructions](https://support.authorize.net/knowledgebase/Knowledgearticle/?code=000001399) to set it. Silent Post is not reliable, so update to the latest Membership Pro and use the webhook instead.
