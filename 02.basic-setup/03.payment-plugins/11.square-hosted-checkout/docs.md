---
title: 'Square Hosted Checkout'
visible: true
published: true
media_order: 'webhook_signature_key.png,sandbox_location_id.png,sandbox_access_token.png'
---

The **os_squarehostedcheckout** plugin sends subscribers to Square's hosted checkout page to pay. Square notifies your site through a webhook after each payment, and Membership Pro activates the subscription.

## Install the Plugin

When you purchase the payment plugin, you will receive a zip file called **os_osm_squarehostedcheckout.zip**.

1. Go to **Membership Pro** -> **Payment Plugins**.
2. Install the zip file as any other payment plugin. See [Install a New Payment Plugin](/basic-setup/payment-plugins#install-a-new-payment-plugin) if needed.

## Create a Square Application

1. Go to the [Square Developer Console](https://developer.squareup.com/console/en/apps).
2. Create an application for Membership Pro on your site, or open an existing one.
3. Select the application to open it.

## Configure the Plugin

Go to **Membership Pro** -> **Payment Plugins**, click **os_squarehostedcheckout** and set the following parameters. Use the Sandbox fields for testing and the Live fields for real payments.

- **Environment**: **Sandbox** for testing or **Live** for real payments. Default **Sandbox**.
- **Sandbox Access Token** or **Access Token**: Copy the access token from your application. Use the Sandbox token for Sandbox mode and the production token for Live mode.

  ![Square access token location](sandbox_access_token.png "Square access token location")

- **Sandbox Location ID** or **Location ID**: Open **Locations** in the application sidebar and copy the Location ID.

  ![Square location ID location](sandbox_location_id.png "Square location ID location")

- **Sandbox Signature Key** or **Signature Key**: The signature key of the webhook you create in the next step.
- **Order Prefix**: Optional. Enter a prefix to make the payment note sent to Square unique.
- **Icon**: An image to show instead of the plugin title. See [Show Icons Instead of Titles](/basic-setup/payment-plugins#show-icons-instead-of-titles).
- **Payment Processing Fee ($)** and **Payment Processing Fee (%)**: A fixed and/or percentage fee added to the amount the subscriber pays. See [Add a Processing Fee](/basic-setup/payment-plugins#add-a-processing-fee).
- **Enable Log**: Keep **No** unless you need to debug a payment.

Save the plugin, but do not publish it until you have entered the Signature Key in the next step.

## Create the Webhook

1. In your Square application, go to **Webhooks -> Subscriptions** in the left menu and add a new webhook subscription.
2. Set **Webhook URL** to the following address, replacing `https://domain.com/` with your site URL:

   `https://domain.com/index.php?option=com_osmembership&task=payment_confirm&payment_method=os_squarehostedcheckout`

   The plugin checks the webhook signature against this exact URL, so enter it exactly as shown, including `https://`.

3. Set **Events** to **payment.created** and **payment.updated**.
4. After you create the webhook, copy its **Signature Key** and paste it into the **Signature Key** parameter of the plugin.

  ![Square webhook signature key](webhook_signature_key.png "Square webhook signature key")

Publish the plugin when you finish.

## Go Live

When you have tested the plugin in Sandbox mode:

1. Switch your Square application to **Production** and copy the production access token and Location ID.
2. Create the webhook subscription for the production environment, and copy its Signature Key.
3. In the plugin, set **Environment** to **Live** and enter the Live values.
