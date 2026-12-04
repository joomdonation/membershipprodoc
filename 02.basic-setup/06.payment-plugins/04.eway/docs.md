---
title: Eway
media_order: os-eway.png
visible: true
---

The **os_eway** plugin lets subscribers pay by credit card through Eway. It supports one-time payments only, so it is not offered for recurring plans.

## Configure the Plugin

Go to **Membership Pro -> Payment Plugins**, click **os_eway** and set:

- **Environment**: **Sandbox** for testing, **Live** for real payments.
- **Customer ID**: your Eway customer ID, from your Eway account. The default value `87654321` is Eway's test ID. Replace it with your own ID before going live.
- **Icon**: an image to show instead of the plugin title. See [Show Icons Instead of Titles](/basic-setup/payment-plugins#show-icons-instead-of-titles).
- **Payment Processing Fee ($)** and **Payment Processing Fee (%)**: a fixed and/or percentage fee added to the amount the subscriber pays.

![Eway plugin settings](os-eway.png "Eway plugin settings")

Publish the plugin when you finish.
