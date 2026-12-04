---
title: PayPal
media_order: 'open_exchange_rate_app_id.png,os-paypal.png,paypal_rest_api_parameters.png'
visible: true
---

The **os_paypal** plugin sends subscribers to PayPal to pay (PayPal Payment Standard) and receives the payment confirmation through PayPal IPN. It supports one-time and recurring payments.

## Configure the Plugin

Go to **Membership Pro -> Payment Plugins** and click **os_paypal**. On the **Basic** tab, set:

- **Environment**: **Sandbox** for testing, **Live** for real payments. The fields below change with this choice.
- **Paypal Email** (Live) / **Sandbox Paypal Email** (Sandbox): the PayPal ID or email of the account that receives the payments.
- **Icon**: an image to show instead of the plugin title. See [Show Icons Instead of Titles](/basic-setup/payment-plugins#show-icons-instead-of-titles).
- **Paid Payment Subscription Status**: the status given to a subscription after a successful payment. Default **Active**. Change it to **Pending** only if you want to approve each subscription yourself.
- **Locale**: the PayPal locale used on the payment page. Default `en_US`.
- **Payment Processing Fee ($)** and **Payment Processing Fee (%)**: a fixed and/or percentage fee added to the amount the subscriber pays.
- **Use custom certs**: default **No**, which uses the PHP certificates for cURL. Set to **Yes** only if support asks you to.
- **Enable Log**: default **No**. Set to **Yes** only for debugging (see [Troubleshooting](#ipn-troubleshooting)).

![PayPal payment plugin settings](os-paypal.png "PayPal payment plugin settings")

## Advanced Settings

Subscribers can cancel a recurring subscription from their account, and you can refund a payment from the administrator area, only if the plugin has REST API credentials. Get the **Client ID** and **Client Secret** from your PayPal developer dashboard (see [PayPal's instructions](https://developer.paypal.com/api/rest/#link-getclientidandclientsecret)). Then open the **Advanced** tab of the plugin and enter:

- **Client ID** and **Client Secret** for live mode.
- **Sandbox Client ID** and **Sandbox Client Secret** for sandbox mode.

![PayPal REST API settings](paypal_rest_api_parameters.png "PayPal REST API settings")

## Recurring Subscriptions

PayPal limits the subscription length of recurring plans:

| Subscription length unit | Allowed value |
| --- | --- |
| Days | 1 to 90 |
| Weeks | 1 to 52 |
| Months | 1 to 24 |
| Years | 1 to 5 |

For example, PayPal does not accept 365 days. Use 1 year instead.

## Requirements

PayPal must be able to send the payment notification to your site. So:

- Your site must be on a publicly accessible server. A site on your local computer does not work.
- Your site must be online. It does not work when the site is in offline mode.
- The frontend must not be password protected (for example by `.htaccess`), which is common during development.

## Enable PayPal IPN

PayPal IPN may be disabled in your PayPal account. Enable it if support asks you to, following [PayPal's IPN setup instructions](https://developer.paypal.com/docs/api-basics/notifications/ipn/IPNSetup/#setting-up-ipn-notifications-on-paypal). When PayPal asks for the notification URL, enter your site URL, for example `https://yourdomain.com/index.php`.

## IPN Troubleshooting

If PayPal payments do not work, support may ask you to collect the IPN details:

1. Edit **os_paypal** and set **Enable Log** to **Yes**.
2. Subscribe to a plan and make a payment.
3. Log in to the PayPal account that receives the payment and open the [IPN history page](https://www.paypal.com/cgi-bin/webscr?cmd=_display-ipns-history).
4. Find the IPN message for that payment, open it and take a screenshot of its details.
5. Send the screenshot to support in a ticket.

Set **Enable Log** back to **No** afterwards.

## Test With a Sandbox Account

If you don't want to create your own PayPal sandbox account, you can use the one below:

- Seller account (enter it as **Sandbox Paypal Email** in the plugin): `thucdam84-facilitator@yahoo.com`
- Buyer account (log in with it when PayPal asks you to pay): `thucdam84-buyer@yahoo.com` / `dangthucdam`

## Use PayPal With an Unsupported Currency

PayPal supports only [certain currencies](https://developer.paypal.com/docs/reports/reference/paypal-supported-currencies/). If your site uses another currency, Membership Pro converts the amount to USD before sending it to PayPal. It uses the free [Open Exchange Rates](https://openexchangerates.org/) service for this:

1. Register a free account at [openexchangerates.org/signup/free](https://openexchangerates.org/signup/free).
2. Copy your App ID from the email, or from [openexchangerates.org/account/app-ids](https://openexchangerates.org/account/app-ids).
3. Enter it in **Open Exchange Rate APP ID** in the Membership Pro configuration (**Membership Pro -> Configuration**).

![Open Exchange Rate APP ID setting](open_exchange_rate_app_id.png "Open Exchange Rate APP ID setting")
