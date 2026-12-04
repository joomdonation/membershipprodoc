---
title: 'Stripe vs Stripe Checkout'
visible: true
---

Use **Stripe Checkout** if your business is affected by the Strong Customer Authentication (SCA) requirement. Otherwise, use **Stripe**, which is faster for customers.

## The Difference

- **Stripe** (`os_osm_stripe`) lets customers enter their credit card details directly on your site.
- **Stripe Checkout** (`os_osm_stripecheckout`) redirects customers to the Stripe website to complete payment.

## Which One to Use

- If your business is affected by the [SCA requirement](https://stripe.com/docs/strong-customer-authentication#impacted-businesses), use **Stripe Checkout**. It meets the SCA requirement.
- Otherwise, use **Stripe**. Customers enter their card details on your site, so paying for a subscription is faster.

For setup steps, see [Stripe](/basic-setup/payment-plugins/stripe) and [Stripe Checkout](/basic-setup/payment-plugins/stripe-checkout).
