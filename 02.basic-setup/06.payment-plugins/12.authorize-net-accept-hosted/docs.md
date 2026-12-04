---
title: 'Authorize.net Accept Hosted'
visible: true
published: true
media_order: 'plugin_parameters.png,webhook.png'
---

The **os_authnetaccepthosted** plugin sends subscribers to the Authorize.net hosted payment page to pay. Authorize.net notifies your site through a webhook after each payment, and Membership Pro activates the subscription.

## Install the Plugin

When you purchase the payment plugin, you will receive a zip file called **os_osm_authnetaccepthosted_unzip_first.zip**. Unzip it. You will get the plugin package **os_osm_authnetaccepthosted.zip** and three PHP files.

1. Go to **Membership Pro** -> **Payment Plugins** and install **os_osm_authnetaccepthosted.zip** as any other payment plugin. See [Install a New Payment Plugin](/basic-setup/payment-plugins#install-a-new-payment-plugin) if needed.
2. Upload these three PHP files to the root folder of your site, the same folder as `index.php`:
   - `authaccepthosted_mp_cancel.php`
   - `authaccepthosted_mp_return.php`
   - `authaccepthosted_mp_webhook.php`
3. If you use the Admin Tools Pro .htaccess marker, add these three files to the **Exceptions from Server Protection** section and regenerate the .htaccess file. This makes sure they are accessible.

## Get Your Authorize.net Credentials

1. Log in to your Authorize.net account.
2. Go to **Account -> Settings -> Security Settings -> General Security Settings -> API Credentials and Keys**.
3. Copy the **API Login ID**. Generate a **Transaction Key** if you do not have one.
4. Generate a **Signature Key** if you do not have one, and copy it.

Use the Sandbox credentials for testing and the Live credentials for real payments.

## Configure the Plugin

Go to **Membership Pro -> Payment Plugins**, click **os_authnetaccepthosted** and set:

- **Authorize.net Mode**: **Sandbox** for testing or **Live** for real payments.
- **API Login**, **Transaction Key** and **Webhook Signature Key**: Your Live credentials. Used in Live mode.
- **Sandbox API Login**, **Sandbox Transaction Key** and **Sandbox Webhook Signature Key**: Your Sandbox credentials. Used in Sandbox mode.
- **Paid Payment Subscription Status**: The status given to a subscription after a successful payment. Default **Active**. Change it to **Pending** only if you need that.
- **Order Prefix**: Text added to the order reference sent to Authorize.net. Default **OSM**.
- **Icon**: An image to show instead of the plugin title. See [Show Icons Instead of Titles](/basic-setup/payment-plugins#show-icons-instead-of-titles).
- **Payment Processing Fee (Fixed Amount)** and **Payment Processing Fee (Percent)**: A fixed and/or percentage fee added to the amount the subscriber pays. See [Add a Processing Fee](/basic-setup/payment-plugins#add-a-processing-fee).
- **Enable Log**: Keep **No** unless the Membership Pro support team asks you to turn on logging.

![Authorize.net Accept Hosted plugin settings](plugin_parameters.png "Authorize.net Accept Hosted plugin settings")

Publish the plugin when you finish.

## Create the Webhook

1. In your Authorize.net account, open the **Webhooks** section and create a new webhook.
2. Set the **Endpoint URL** to the following address, replacing `https://yourdomain.com` with your site URL:

   `https://yourdomain.com/authaccepthosted_mp_webhook.php`

3. Select the event **Authcapture Created (net.authorize.payment.authcapture.created)**. The plugin processes only this event.

![Authorize.net webhook event selection](webhook.png "Authorize.net webhook event selection")

## Go Live

When you have tested the plugin in Sandbox mode:

1. Set **Authorize.net Mode** to **Live**.
2. Make sure the **API Login**, **Transaction Key** and **Webhook Signature Key** fields contain your Live values.
3. Create the webhook in your Live Authorize.net account if you have not already done so.
