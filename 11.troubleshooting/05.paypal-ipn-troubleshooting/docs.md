---
title: 'Subscription status is Pending after paid'
visible: true
---

A customer pays at PayPal, but the subscription stays **Pending** instead of becoming **Active**. This is common while testing.

## Symptom

The payment succeeds on PayPal, but the subscription record keeps the **Pending** status.

## Cause

Membership Pro activates a subscription when PayPal sends an Instant Payment Notification (IPN) to your site, and the plugin verifies it. If PayPal cannot reach your site, or the notification fails a check, the subscription is never activated.

## Fix

1. **Make sure PayPal can reach your site.**
   - A site on a local computer (localhost) cannot receive IPN messages. Test on a live server.
   - Joomla's **Site Offline** mode blocks the notification. Go to **System -> Global Configuration** and set **Site Offline** to **No**.
   - Remove any password protection (htaccess or server-level) from the frontend of the site.
2. **Make sure IPN is enabled in the PayPal account that receives the payment.** IPN is normally on by default. If it is off, enable it in your PayPal account. PayPal asks for a notification URL. Enter your site URL. The plugin sends the exact URL with each payment.
3. **Check the plugin settings.** Go to **Membership Pro -> Setup -> Payment Plugins** and edit **os_paypal**:
   - **Environment** must match the account you are using (**Sandbox** or **Live**), with the matching **Paypal Email** or **Sandbox Paypal Email**.
   - **Paid Payment Subscription Status** should be **Active**. If it is set to **Pending**, paid subscriptions stay pending by design.
4. **Check the IPN log.** Set **Enable Log** to **Yes** in **os_paypal**, save, and make a new test payment. Membership Pro writes the IPN messages and validation failures to `ipn_os_paypal.php` in the Joomla log folder (the **Path to Log Folder** option in **System -> Global Configuration -> Server**). Typical messages are an invalid amount, receiver, currency or payment status. Set **Enable Log** back to **No** when you finish.
5. If it still does not work, send the log to support.

>>>>> In **Sandbox** mode the plugin does not require the PayPal payment status to be **Completed**. In **Live** mode it does.
