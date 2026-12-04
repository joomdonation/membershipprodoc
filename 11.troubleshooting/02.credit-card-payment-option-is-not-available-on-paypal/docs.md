---
title: 'Credit-card payment option is not available on PayPal'
---

Customers who are redirected to PayPal cannot find an option to pay by credit card. Membership Pro only sends the customer to PayPal with the correct amount. The PayPal pages, including the credit card option, are controlled entirely by PayPal.

## Symptom

On the PayPal payment page, customers see only the PayPal login, or only a small link to the credit card option.

## Causes

Whether the card option appears depends on your PayPal account and on the customer's browser:

- Your PayPal account must be a **Premier** or **Business** account, with a verified email address.
- **PayPal Account Optional** must be turned on. This lets customers without a PayPal account pay by card.
- The email address (or Business ID) you entered in the **os_paypal** payment plugin must be a verified address of your PayPal account.
- Your bank account must be registered and verified.
- Not all PayPal features are available in every country. This applies to both your country and the customer's country.
- The IP address of your hosting server may be on a PayPal block list.
- PayPal uses cookies to decide what to show. Returning visitors see only a small link to the credit card option, which is still available.

## Fix

1. Log in to your PayPal account, open your profile, then **Selling Preferences -> Website Payment Preferences**, and turn on **PayPal Account Optional**. PayPal may rename these pages, so search its help if you cannot find them.
2. In Membership Pro, go to **Membership Pro -> Setup -> Payment Plugins**, edit **os_paypal**, and check that **Paypal Email** (live) or **Sandbox Paypal Email** (sandbox) is the verified email of the account that receives payments.
3. Check which features PayPal offers in the countries involved, using PayPal's country functionality page.
4. When testing, clear your browser cookies, close and reopen the browser, and try again. PayPal then treats you as a new visitor and shows the credit card option clearly.
5. If the option is still missing, contact PayPal and ask them to check your account. Tell them the site uses the **PayPal Website Payments Standard** integration.
