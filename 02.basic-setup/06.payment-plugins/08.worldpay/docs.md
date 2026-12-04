---
title: Worldpay
visible: true
media_order: worldpay_md5.png
---

The **os_worldpay** plugin lets subscribers pay through Worldpay. Before you configure the plugin, set up the payment response URL in your Worldpay installation.

## Set Up the Payment Response URL

1. Log in to your Worldpay merchant account and edit your installation.
2. In the **Payment Response URL** field, enter the following URL, replacing `YOUR_SITE_URL` with your site URL:

   `YOUR_SITE_URL/index.php?option=com_osmembership&task=payment_confirm&payment_method=os_worldpay&notify=1`

   For example: `https://joomdonation.com/index.php?option=com_osmembership&task=payment_confirm&payment_method=os_worldpay&notify=1`

3. Select the **Payment Response enabled** checkbox.

## Configure the Plugin

Go to **Membership Pro -> Payment Plugins**, click **os_worldpay** and set:

- **Worldpay Mode**: **Test Mode** or **Live Mode**. Use Test Mode until you have tested the plugin.
- **Worldpay Installation ID**: The installation ID of your Worldpay installation.
- **Callback Password**: The callback password for your Worldpay installation.
- **MD5 Secret**: The MD5 secret for transactions. This is optional. See [Enhance Security with MD5](#enhance-security-with-md5).
- **Icon**: An image to show instead of the plugin title. See [Show Icons Instead of Titles](/basic-setup/payment-plugins#show-icons-instead-of-titles).
- **Payment Processing Fee ($)** and **Payment Processing Fee (%)**: A fixed and/or percentage fee added to the amount the subscriber pays. See [Add a Processing Fee](/basic-setup/payment-plugins#add-a-processing-fee).

Publish the plugin when you finish.

## Enhance Security with MD5

Worldpay can sign the payment data with an MD5 hash. The plugin uses this signature when you set an MD5 secret. For a detailed explanation, see [Worldpay's MD5 security guide](http://support.worldpay.com/support/kb/bg/htmlredirect/Content/rhtml/Enhance_security_with_MD5.htm).

1. Edit your Worldpay installation and set:
   - **MD5 secret for transactions** to a random string.
   - **SignatureFields** to **instId:amount:currency:cartId**.
2. Edit the **os_worldpay** payment plugin and set **MD5 Secret** to the same string you entered in your Worldpay installation.

![Worldpay MD5 secret setting](worldpay_md5.png "Worldpay MD5 secret setting")

>>>>>> The MD5 secret in the plugin must match the one in your Worldpay installation exactly. Otherwise, Worldpay payment responses may be rejected.

## Go Live

When you are ready to accept real payments, set **Worldpay Mode** to **Live Mode** and enter the Installation ID and Callback Password for your live Worldpay installation.
