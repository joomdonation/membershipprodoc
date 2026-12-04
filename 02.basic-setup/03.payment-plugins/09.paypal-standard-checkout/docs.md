---
title: 'PayPal Standard Checkout'
visible: true
published: true
---

The **os_paypalstc** plugin lets subscribers pay with PayPal on the subscription form. Use it when you want PayPal buttons instead of, or alongside, your other payment methods.

## Install the Plugin

When you purchase the payment plugin, you will receive a zip file called **os_osm_paypalstc.zip**.

1. Go to **Membership Pro -> Payment Plugins**.
2. Install the zip file as any other payment plugin. See [Install a New Payment Plugin](/basic-setup/payment-plugins#install-a-new-payment-plugin) if needed.

## Get Your PayPal Credentials

1. Follow [PayPal's instructions for getting a Client ID and Client Secret](https://developer.paypal.com/api/rest/#link-getclientidandclientsecret).
2. Copy the **Client ID** and **Client Secret** for the Sandbox app (for testing) and for the Live app (for real payments).

## Configure the Plugin

Go to **Membership Pro -> Payment Plugins**, click **os_paypalstc** and set:

- **Payment Mode**: **Sandbox** for testing or **Live** for real payments. Default **Sandbox**. The plugin uses the credentials that match the selected mode.
- **Sandbox Client ID** and **Sandbox Client Secret**: The credentials of your Sandbox app. Used in Sandbox mode.
- **Client ID** and **Client Secret**: The credentials of your Live app. Used in Live mode.
- **Icon**: An image to show instead of the plugin title. See [Show Icons Instead of Titles](/basic-setup/payment-plugins#show-icons-instead-of-titles).
- **Payment Processing Fee ($)** and **Payment Processing Fee (%)**: A fixed and/or percentage fee added to the amount the subscriber pays. See [Add a Processing Fee](/basic-setup/payment-plugins#add-a-processing-fee).

On the **Advanced** tab, you can change how the PayPal buttons look and which payment options they show:

- **Disable Funding**: Hide payment options, such as **Venmo** or **Pay Later**, from the buttons.
- **Enable Funding**: Show payment options that PayPal does not display by default.
- **Buttons Style**: Set the **Layout** (**Vertical** by default or **Horizontal**), **Color** (**Gold** by default) and **Shape** (**Rect** by default or **Pill**).

Publish the plugin when you finish.

## Change the Payment Instructions

The plugin shows a short instruction message above the PayPal buttons. To change it:

1. Go to **Membership Pro -> Translation**.
2. Find the language item **OSM_PAYPAL_STC_PAYMENT_INSTRUCTIONS** and change its text.

The message can include the **[GROSS_AMOUNT]** tag, which Membership Pro replaces with the amount the subscriber pays.

## Joomla 4 and Joomla 5 Note

>>>>> Joomla 4.0 and later include a system plugin called **System - HTTP Headers**. By default, this plugin blocks the PayPal payment popup window. To fix this:

1. Edit the **System - HTTP Headers** plugin.
2. Change the **Cross-Origin-Opener-Policy** parameter to **same-origin-allow-popups**.
3. Save the plugin.

## Go Live

When you have tested the plugin in Sandbox mode, set **Payment Mode** to **Live** and enter your Live **Client ID** and **Client Secret**.
