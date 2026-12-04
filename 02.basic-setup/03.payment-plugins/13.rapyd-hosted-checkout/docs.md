---
title: 'Rapyd Hosted Checkout'
visible: true
published: true
media_order: 'rapyd_creds.png,rapd_webhook.png'
---

The **os_rapyd** plugin sends subscribers to a Rapyd hosted checkout page to pay. Rapyd notifies your site through a webhook when a payment is completed, and Membership Pro activates the subscription.

## Install the Plugin

When you purchase the payment plugin, you will receive a zip file called **os_osm_rapyd.zip**.

1. Go to **Membership Pro** -> **Payment Plugins**.
2. Install the zip file as any other payment plugin. See [Install a New Payment Plugin](/basic-setup/payment-plugins#install-a-new-payment-plugin) if needed.

## Get Your Rapyd Credentials

1. Log in to the Rapyd dashboard. In the left sidebar, open the **Developers** menu, then go to [API control](https://dashboard.rapyd.net/developers/api-control).
2. Copy the **Access Key** and **Secret Key** for the environment you want to use.

![Rapyd access key and secret key](rapyd_creds.png "Rapyd access key and secret key")

## Configure the Plugin

Go to **Membership Pro -> Payment Plugins**, click **os_rapyd** and set:

- **Payment Mode**: **Sandbox** for testing or **Live** for real payments. Default **Sandbox**.
- **Access Key** and **Secret Key**: Your Live credentials. Used in Live mode.
- **Sandbox Access Key** and **Sandbox Secret Key**: Your Sandbox credentials. Used in Sandbox mode.
- **Order Prefix**: Text added to the payment reference sent to Rapyd.
- **Icon**: An image to show instead of the plugin title. See [Show Icons Instead of Titles](/basic-setup/payment-plugins#show-icons-instead-of-titles).
- **Paid Payment Subscription Status**: The status given to a subscription after a successful payment. Default **Active**. Change it to **Pending** only if you need that.
- **Payment Processing Fee ($)** and **Payment Processing Fee (%)**: A fixed and/or percentage fee added to the amount the subscriber pays. See [Add a Processing Fee](/basic-setup/payment-plugins#add-a-processing-fee).
- **Enable Log**: Keep **No** unless the Membership Pro support team asks you to turn on logging.
- **Webhook URL**: Leave empty. The plugin detects the URL automatically. Fill it in only if automatic detection does not work.

Publish the plugin when you finish.

## Create the Webhook

1. In the Rapyd dashboard, open the **Developers** menu and go to **Webhooks**.
2. Create a webhook with the following URL, replacing `https://domain.com` with your site URL:

   `https://domain.com/index.php?option=com_osmembership&task=payment_confirm&payment_method=os_rapyd`

3. In the **Collect** section, select **Payment Completed**. The plugin acts only on completed payments.

![Rapyd webhook settings](rapd_webhook.png "Rapyd webhook settings")

## Go Live

When you have tested the plugin in Sandbox mode, set **Payment Mode** to **Live** and make sure the Access Key and Secret Key fields contain your Live values.
