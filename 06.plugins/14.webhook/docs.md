---
title: Webhook
media_order: membership-webhook.png
taxonomy:
    category:
        - docs
published: true
---

The **Membership Pro - Webhook** plugin sends subscription data to an external URL in a POST request when a subscription is created with an offline payment method, becomes active, or expires. The receiving system (a CRM, an automation service, your own application) can then process the data.

## Enable and Configure the Plugin

1. Go to **System -> Plugins**.
2. Find **Membership Pro - Webhook** and open it.
3. Configure the settings below, set **Status** to **Enabled** and click **Save**.

![Webhook plugin settings](membership-webhook.png "membership-webhook")

### Settings

- **URL**: the external URL that receives the data. If it is empty, nothing is sent.
- **Content Type**: the format of the data. **application/json** sends a JSON body. **application/x-www-form-urlencoded** sends key-value pairs. Default **application/json**.
- **Send Webhook On**: the events that trigger a request. You can select several. Default **Subscription Active**.
  - **Subscription Store Offline Payment**: when a subscription that uses an offline payment method is stored (status Pending).
  - **Subscription Active**: when a subscription becomes active.
  - **Subscription Expired**: when a subscription expires.

### HTTP Headers tab

Add extra headers sent with each request, besides `Content-Type`. Each row has a **Name** and a **Value**. Use it mostly for authentication, for example an `Authorization` header. Rows with an empty name or value are ignored.

### Fields Mapping tab

If the receiving system expects different field names, add rows with **Original Field Name** and **New Field Name**. For example, map `first_name` to `firstname` to send `firstname` instead of `first_name`.

## Data Sent to the URL

Requests are sent immediately when the event happens. If the request fails, the error is ignored and it is not retried.

### Subscription Data

- The value of every custom field collected on the subscription form, using the field name as key (`first_name`, `last_name`, `organization`, `address`, `city`, `state`, and so on).
- `id`, `plan_id`, `user_id`, `profile_id`
- `from_date`, `to_date`, `created_date`
- `subscription_id`, `subscription_code`
- `amount`, `discount_amount`, `tax_amount`, `gross_amount`, `payment_processing_fee`, `tax_rate`
- `transaction_id`, `payment_method`
- `coupon_id`, `coupon_code`
- `vies_registered`
- `published`: the numeric status (0 Pending, 1 Active, 2 Expired)
- `subscription_status`: **Pending**, **Active** or **Expired**
- `email`, `username`, `country_code`
- `membership_id`, `invoice_number`

### Plan Data

- `plan_id`, `plan_title`, `plan_alias`, `plan_price`
- `category`: the title of the plan category

### Event Data

- `event`: the event that triggered the request: `onAfterStoreSubscription`, `onMembershipActive` or `onMembershipExpire`. The receiving system can use it to know why the data was sent.
