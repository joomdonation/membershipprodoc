---
title: 'Payment Plugins'
media_order: 'payment-plugins.png,install-payment-plugin.png'
taxonomy:
    category:
        - docs
---

Subscribers must pay for a paid plan (price greater than 0) before their subscription becomes active. Payment plugins connect Membership Pro to the payment gateways that collect this money.

Membership Pro ships with four payment plugins: **PayPal** (`os_paypal`, PayPal Payment Standard), **Authorize.net** (`os_authnet`), **Eway** (`os_eway`) and **Offline Payment** (`os_offline`). Other plugins are distributed separately. Install the ones you need, configure them, and publish only the ones you want subscribers to see.

## Available Payment Plugins

Each plugin has its own page with setup instructions:

- [PayPal](/basic-setup/payment-plugins/paypal)
- [Authorize.net](/basic-setup/payment-plugins/authorize-net)
- [Offline Payment](/basic-setup/payment-plugins/offline-payment)
- [Eway](/basic-setup/payment-plugins/eway)
- [PayPal Pro](/basic-setup/payment-plugins/paypal-pro)
- [Stripe](/basic-setup/payment-plugins/stripe)
- [Stripe Checkout](/basic-setup/payment-plugins/stripe-checkout)
- [Worldpay](/basic-setup/payment-plugins/worldpay)
- [PayPal Standard Checkout](/basic-setup/payment-plugins/paypal-standard-checkout)
- [Payrexx](/basic-setup/payment-plugins/payrexx)
- [Square Hosted Checkout](/basic-setup/payment-plugins/square-hosted-checkout)
- [Authorize.net Accept Hosted](/basic-setup/payment-plugins/authorize-net-accept-hosted)
- [Rapyd Hosted Checkout](/basic-setup/payment-plugins/rapyd-hosted-checkout)
- [Square Card](/basic-setup/payment-plugins/square-card)

## Open the Payment Plugins Screen

Use either of these ways:

1. Go to **Components -> Membership Pro -> Payment Plugins**.
2. On any Membership Pro screen, open the **Setup -> Payment Plugins** menu item.

![Payment Plugins management](payment-plugins.png "Payment Plugins management")

The list shows each plugin's **Name**, **Title**, **Author**, **Author Email**, whether it supports recurring payments (**Support Recurring**), its **Published** status and its **ID**. You can search the list, filter it by state and drag plugins to change their order.

## Recurring Payments

>>>>> Plugins that support recurring payments: PayPal, PayPal Pro, Authorize.net, Stripe, Stripe Checkout, iDEAL/Mollie and PayFast. The **Support Recurring** column of the list shows this for each installed plugin. All other plugins only support one-time payments.

When a subscriber signs up for a recurring plan, only recurring-capable plugins are offered. Offline payment plugins are always offered as well. For example, **Eway** does not support recurring payments, so it does not appear on the subscription form of a recurring plan, even when it is published.

## Install a New Payment Plugin

Some plugins do not come with Membership Pro. You can buy them at [joomdonation.com](https://joomdonation.com/payment-plugins/membership-pro-payment-plugins.html) (if available), or develop one yourself. To install a plugin:

1. Go to **Components -> Membership Pro -> Payment Plugins**.
2. Scroll to the **Install New Plugin** section at the bottom of the page.
3. Click **Choose File** and select the plugin package (a `.zip` file).
4. Click **Install**.

The new plugin is added **unpublished**. Edit it, enter its settings and publish it.

![Install a payment plugin](install-payment-plugin.png "Install a payment plugin")

## Duplicate a Payment Plugin

From version 4.9.0, you can create a copy of any installed payment plugin and configure it separately from the original. Use it when you need the same gateway more than once, for example:

- Two offline methods, such as **Bank Transfer** and **Cash**, each with its own payment instructions.
- Two accounts on the same gateway, such as two Stripe accounts, each limited to a different **Access** level.
- The same gateway with a different title, icon or processing fee.

To duplicate a plugin:

1. Go to **Components -> Membership Pro -> Payment Plugins**.
2. Tick the checkbox of the plugin (you can tick several) and click **Duplicate** in the toolbar. You can also open a plugin and click **Duplicate** on its edit screen.
3. Edit the copy: change its **Title**, adjust its **Plugin Parameters**, then publish it.

How copies work:

- The copy is named after the original plugin with a number: `os_offline_1`, `os_offline_2`, `os_paypal_1`, and so on. Duplicating a copy creates a new copy of the original plugin (for example `os_paypal_2`), not `os_paypal_1_1`.
- The copy's title is the original title followed by the same number, for example **Offline Payment 1**. Change it to something subscribers will understand.
- The copy starts with the same settings as the plugin you duplicated (title, icon, access, recurring support and plugin parameters) and is **unpublished**. After that, the original and the copy are configured independently.
- The copy has no files of its own. It uses the code of the original plugin, so updating the original plugin also updates its copies.

>>>>>> You cannot uninstall a plugin while copies of it exist. Uninstall the copies first (uninstalling a copy only removes it from the list; no files are deleted), then the original plugin.

## Common Tasks

### Unpublish Unused Plugins

You probably won't use all four default plugins, so unpublish the ones you don't need. Either:

- Click the green **Published** icon of the plugin, or
- Tick the plugin's checkbox and click **Unpublish** in the toolbar.

### Change the Title of a Plugin

The title is what subscribers see on the subscription form. For example, you can change **Authorize.net** to **Credit Card**.

1. Click the plugin to edit it.
2. Change **Title**.
3. Click **Save**.

The plugin edit screen also has an **Access** field to limit the plugin to a Joomla access level. Plugin settings are on the right, in the **Plugin Parameters** section.

### Translate the Title of a Plugin

On a multilingual site, you can show a different title for each frontend language.

1. Edit the plugin and enter a language key as the title, for example `OS_PAYPAL`.
2. Go to **Membership Pro -> Translation** and click **New Item**.
3. Enter the language key and its translation for each language, then click **Save**.

### Show Icons Instead of Titles

By default, the subscription form shows the title of each payment method. You can show an icon instead.

1. Edit the plugin.
2. Choose an image in the **Icon** setting.
3. Save.

Icons come from the `media/com_osmembership/assets/images/paymentmethods` folder. If your gateway has no icon there, upload one (for example from the gateway's website) to that folder, then select it. The icons available by default are:

`beanstream-logo.jpg`, `os_authnet.gif`, `os_braintree.jpg`, `os_ccavenue.gif`, `os_creditcard.gif`, `os_eselect.gif`, `os_eway.gif`, `os_express_checkout.png`, `os_firstdatae4.png`, `os_gocardless.png`, `os_moip.gif`, `os_offline.png`, `os_pagseguro.gif`, `os_payfast.png`, `os_paymill.png`, `os_paypal.png`, `os_paypal_pro.gif`, `os_paypoint.png`, `os_realex.jpg`, `os_saferpay.png`, `os_stripe.png`

If a plugin has no **Icon** setting, open its XML file in `components/com_osmembership/plugins` (for example `os_ideal.xml`) and add this line inside its `basic` fieldset:

```xml
<field name="icon" type="imagelist" directory="media/com_osmembership/assets/images/paymentmethods" label="Icon" />
```

### Choose the Default Payment Method

The first published plugin in the list is selected by default on the subscription form. To change the default, drag the plugin to the top of the list on the **Payment Plugins** screen.

### Add a Processing Fee

Most plugins have **Payment Processing Fee ($)** (a fixed amount) and **Payment Processing Fee (%)** settings. Enter a value to charge subscribers the gateway's fee on top of the plan price.
