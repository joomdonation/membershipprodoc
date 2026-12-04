---
title: 'Develop payment plugin'
taxonomy:
    category:
        - docs
---

Each payment gateway in Membership Pro is a payment plugin: a PHP class plus an XML manifest. To support a gateway that Membership Pro doesn't include, develop your own payment plugin.

>>>>> Membership Pro payment plugins are not Joomla plugins. They are installed from **Membership Pro -> Payment Plugins** and are stored in `components/com_osmembership/plugins`.

## Plugin Files

A payment plugin named `os_demo` consists of two files:

- `os_demo.php`: the plugin class. The class name must be the same as the plugin name.
- `os_demo.xml`: the manifest. It contains the plugin name, title, version and the settings shown on the plugin's edit page.

Package both files in a zip file and install it from **Membership Pro -> Payment Plugins**. Membership Pro copies the files to `components/com_osmembership/plugins` and registers the plugin in the `#__osmembership_plugins` table. The plugin is unpublished after installation; publish it and enter its settings on the same page. Use the plugins in that folder (`os_paypal`, `os_authnet`, `os_offline`) as references.

The manifest must have the root element `<install type="osmplugin" group="payment">`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<install version="1.0" type="osmplugin" group="payment">
    <name>os_demo</name>
    <title>Demo Payment</title>
    <author>Your Name</author>
    <creationDate>January 2026</creationDate>
    <copyright>Copyright</copyright>
    <license>GNU/GPL</license>
    <authorEmail>you@example.com</authorEmail>
    <authorUrl>https://example.com</authorUrl>
    <version>1.0.0</version>
    <description>Demo payment plugin for Membership Pro</description>
    <supportRecurring>0</supportRecurring>
    <config>
        <fields name="params">
            <fieldset name="basic">
                <field name="demo_mode" type="list" label="Mode" default="0">
                    <option value="0">Test</option>
                    <option value="1">Live</option>
                </field>
                <field name="demo_api_key" type="text" label="API Key" />
                <field name="payment_fee_amount" type="text" label="Payment Processing Fee ($)" />
                <field name="payment_fee_percent" type="text" label="Payment Processing Fee (%)" />
            </fieldset>
        </fields>
    </config>
    <files>
        <filename>os_demo.php</filename>
    </files>
</install>
```

- Set `<supportRecurring>` to `1` only if the plugin can handle recurring subscriptions (it must then implement `processRecurringPayment()` and `verifyRecurringPayment()`).
- `payment_fee_amount` and `payment_fee_percent` are read by Membership Pro to charge a payment processing fee. Include them if the gateway should support fees.
- Add an `icon` field (type `imagelist`, directory `media/com_osmembership/assets/images/paymentmethods`) if you want admins to show an icon instead of the title on the subscription form.

## The Plugin Class

The class extends `MPFPayment` (`administrator/components/com_osmembership/libraries/mpf/payment/payment.php`). Membership Pro creates it with `new os_demo($params)`, where `$params` is a `Joomla\Registry\Registry` object with the plugin settings from the manifest.

```php
class os_demo extends MPFPayment
{
	public function __construct($params, $config = [])
	{
		parent::__construct($params, $config);

		$this->mode = $params->get('demo_mode', 0);
		$this->url  = $this->mode ? 'https://gateway.example.com/pay' : 'https://sandbox.gateway.example.com/pay';
	}

	public function processPayment($row, $data)
	{
		// Send the subscriber to the gateway
	}

	public function verifyPayment()
	{
		// Handle the notification sent by the gateway
	}
}
```

### Methods You Implement

| Method | Required | Purpose |
|---|---|---|
| `processPayment($row, $data)` | Yes (abstract in `MPFPayment`) | Starts the payment for a one-time subscription. |
| `verifyPayment()` | For gateways that send a notification | Validates the notification from the gateway and activates the subscription. |
| `processRecurringPayment($row, $data)` | For recurring plugins | Starts the payment for a recurring subscription. Membership Pro calls it instead of `processPayment()` when the plan is recurring and the method exists. |
| `verifyRecurringPayment()` | For recurring plugins | Validates recurring payment notifications (first payment, later payments, cancellation). |
| `cancelSubscription($row)` | Optional | Cancels the recurring subscription at the gateway. Return `true` on success. When the method exists, subscribers can cancel from their profile. |
| `refund($row)` | Optional | Refunds the payment. Return `false` on failure. When the method exists, admins can refund from the backend. |
| `updateCard($data, $subscription)` | Optional | Updates the card of a recurring subscription (credit card plugins). |
| `getSupportedCurrencies()` | Optional | Returns an array of currency codes the gateway supports. If the plan's currency is not in the list, the amount is converted to USD before it is passed to `processPayment()`. |

Parameters:

- `$row`: the subscription record (`OSMembershipTableSubscriber`).
- `$data`: array with the posted data plus values prepared by Membership Pro: `amount` (rounded gross amount), `currency`, `item_name`, `country` (country code) and, for credit card plugins, `x_card_num`, `x_card_code`, `exp_month`, `exp_year`, `card_holder_name` and `card_type`. Recurring payments add values such as `regular_price`, `trial_amount`, `trial_duration` and `trial_duration_unit`.

### Helper Methods You Can Use

`MPFPayment` and the `MPFPaymentCommon` trait provide these:

| Member | Description |
|---|---|
| `$this->params` | The plugin settings (`Registry`). |
| `$this->mode`, `$this->url` | Free-to-use properties for the gateway mode and URL. |
| `setParameter($name, $value)`, `getParameter($name, $default)` | Store and read the parameters you send to the gateway (`$this->parameters`). |
| `renderRedirectForm($url = null, $data = [], $newWindow = false)` | Outputs an auto-submitting form that sends the subscriber to the gateway with the parameters you set. |
| `getPaymentNotifyUrl($row)`, `getRecurringPaymentNotifyUrl($row)` | URL the gateway must call to notify your plugin. It runs `payment_confirm` or `recurring_payment_confirm`, which call `verifyPayment()` or `verifyRecurringPayment()` of the plugin given in the `payment_method` parameter. |
| `getPaymentCompleteUrl($row, $Itemid, $absolute = false)` | The "payment complete" page URL. |
| `getPaymentCancelUrl($row, $Itemid, $absolute = false)`, `getPaymentFailureUrl($row, $Itemid, $absolute = false)` | URLs for cancelled and failed payments. |
| `handlePaymentError($row, $Itemid, $message)` | Shows the error message on the failure page and redirects there. |
| `onPaymentSuccess($row, $transactionId)` | **Call this when the payment is confirmed.** It stores the transaction ID and payment date, activates the subscription, triggers `onMembershipActive` and sends the emails. |
| `processRenewRecurringSubscription($row, $subscriptionId, $transactionId)` | Call this when a recurring payment is received to extend the subscription. |
| `transactionProcessed($row, $transactionId)` | Returns `true` if the transaction was already processed or the subscription is already published. Use it to ignore duplicate notifications. |
| `getSubscriberTable()` | Returns an `OSMembershipTableSubscriber` table object. |
| `logNotificationData($extraData)` | Writes `$this->notificationData` to the log when the plugin has an `ipn_log` setting set to Yes. |
| `applySandboxParams(Registry $params, array $fields)` | Replaces the live settings with settings prefixed `sandbox_` when the plugin runs in sandbox mode. |

Throw `MPFPaymentException` from `processPayment()` to show an error to the subscriber and send them to the failure page.

## Redirect-Based Plugins

For gateways that take the subscriber to a hosted payment page (like `os_paypal`):

1. In `processPayment()`, set the parameters the gateway needs with `setParameter()`. Include `$row->id` so the notification can find the subscription, and use `getPaymentNotifyUrl()`, `getPaymentCompleteUrl()` and `getPaymentCancelUrl()` for the URLs.
2. Call `renderRedirectForm()` to send the subscriber to the gateway.
3. In `verifyPayment()`, read the gateway's notification, validate it (signature, amount, currency, transaction status), load the subscription, and call `onPaymentSuccess($row, $transactionId)`.

See [https://github.com/joomdonation/os_osm_redirect](https://github.com/joomdonation/os_osm_redirect) for a sample plugin.

## Credit Card Plugins

For gateways where the subscriber enters the card on your site, pass `['type' => 1]` as the configuration so that Membership Pro shows the card fields on the subscription form:

```php
public function __construct($params, $config = ['type' => 1])
{
	parent::__construct($params, $config);
}
```

In `processPayment()`, send the card data in `$data` to the gateway. If the payment succeeds, call `onPaymentSuccess($row, $transactionId)` and redirect the subscriber to `getPaymentCompleteUrl()`. If it fails, throw an `MPFPaymentException` with an error message. No `verifyPayment()` is needed because there is no notification from the gateway.

`MPFPaymentOmnipay` (see `os_authnet` and `os_eway`) is an alternative base class for credit card gateways supported by the [Omnipay](https://omnipay.thephpleague.com/) library.

See [https://github.com/joomdonation/os_osm_creditcard](https://github.com/joomdonation/os_osm_creditcard) for a sample plugin.
