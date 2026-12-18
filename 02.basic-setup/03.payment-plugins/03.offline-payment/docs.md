---
title: 'Offline Payment'
media_order: 'os_osm_offline6.zip,os_osm_offline7.zip,os_osm_offline8.zip,os_osm_offline9.zip,os_osm_offline1.zip,os_osm_offline2.zip,os_osm_offline3.zip,os_osm_offline4.zip,os_osm_offline5.zip,os-offline.png'
visible: true
---

The **Offline Payment** plugin (`os_offline`) comes with Membership Pro. It lets subscribers pay later, outside the website, for example by bank transfer or cash. It is also available for recurring plans.

## How It Works

1. The subscriber signs up and chooses offline payment.
2. The subscription is saved with the status **Pending**. The subscriber sees a thank-you message and receives an email that explains how to pay.
3. When you receive the money, open the subscription in the backend and change its status from **Pending** to **Active**. The subscriber can then access the content restricted to subscribers.

## Configure the Plugin

Go to **Membership Pro -> Payment Plugins**, click **os_offline** and set:

- **Subscription Status**: the status given to the subscription when the subscriber chooses this method. Default **Pending**. Set it to **Active** only if you want to grant access before the payment arrives.
- **Icon**: an image to show instead of the plugin title. See [Show Icons Instead of Titles](/basic-setup/payment-plugins#show-icons-instead-of-titles).
- **Payment Processing Fee ($)** and **Payment Processing Fee (%)**: a fixed and/or percentage fee added to the amount the subscriber pays.

![Offline payment plugin settings](os-offline.png "Offline payment plugin settings")

## Edit the Payment Instructions

Tell subscribers how to pay by editing the offline messages in **Membership Pro -> Emails & Messages**:

1. On the **General Messages** tab, edit **User Email Body (Offline Payment)** and **Thank You Message (Offline Payment)**.
2. On the **Renewal Messages** tab, edit **Subscription Renewal User Email Body Offline Payment** and **Subscription Renewal Thanks Message Offline Payment**.
3. If you use recurring plans, the **Recurring** tab has the **Offline Recurring Email** messages. Edit them too.

## Additional Offline Payment Plugins

Sometimes you need more than one offline method, for example "Bank Transfer" and "Cash". From version 4.9.0, you create them by duplicating the **Offline Payment** plugin. You no longer need to download and install separate offline plugins.

1. Go to **Membership Pro -> Payment Plugins**.
2. Tick the checkbox of **os_offline** and click **Duplicate** in the toolbar. A copy named `os_offline_1` with the title **Offline Payment 1** is added, unpublished. Repeat for each extra method you need (`os_offline_2`, `os_offline_3`...).
3. Edit each copy: give it a clear **Title** (for example **Cash**), set its **Subscription Status**, icon and fees, then publish it.

See [Duplicate a Payment Plugin](/basic-setup/payment-plugins#duplicate-a-payment-plugin) for how copies work.

Each extra offline plugin can have its own payment instructions. In **Membership Pro -> Emails & Messages**, the **General Messages**, **Renewal Messages** and **Upgrade Messages** tabs show an extra email body and thank-you message for each one, with the plugin title in brackets, for example **User Email Body (Offline Payment)(Cash)**. If you leave them empty, the general offline messages are used.

### Sites Using Versions Before 4.9.0

Older versions cannot duplicate payment plugins. On those sites, download the extra offline plugins below and install each one as described in [Install a New Payment Plugin](/basic-setup/payment-plugins#install-a-new-payment-plugin). They get their own messages in the same way.

- [os_osm_offline1.zip](os_osm_offline1.zip)
- [os_osm_offline2.zip](os_osm_offline2.zip)
- [os_osm_offline3.zip](os_osm_offline3.zip)
- [os_osm_offline4.zip](os_osm_offline4.zip)
- [os_osm_offline5.zip](os_osm_offline5.zip)
- [os_osm_offline6.zip](os_osm_offline6.zip)
- [os_osm_offline7.zip](os_osm_offline7.zip)
- [os_osm_offline8.zip](os_osm_offline8.zip)
- [os_osm_offline9.zip](os_osm_offline9.zip)
