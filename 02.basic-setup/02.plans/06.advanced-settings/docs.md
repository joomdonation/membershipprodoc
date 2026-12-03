---
title: 'Advanced Settings'
media_order: plan-advanced-settings.png
---

The **Advanced Settings** boxes in the right-hand column of the plan's **Basic Information** tab override global settings for one plan and add per-plan options. If you leave an option empty or on its global value, Membership Pro uses the setting from **Membership Pro -> Configuration**.

![Advanced settings](plan-advanced-settings.png "plan-advanced-settings")

## Group Membership

Use these options when the plan is a group plan. See [Group Membership](/advanced-features/group-membership).

- **Number Members Type**: **Fixed Number** or **From Custom Field**.
- **Max Number Of Group Members**: the maximum number of members a group administrator can add. Shown for **Fixed Number**.
- **Number Members Field**: a custom field whose value sets the maximum, so subscribers choose the size when they sign up. Shown for **From Custom Field**.

## Subscription Form Settings

- **Subscription Form Layout**: **Default Layout** or **Columns Layout** for this plan's sign-up form. The default is to use the global setting.
- **Form Format**: **Horizontal** or **Stacked**. The default is to use the global setting.
- **Number Fields Per Row**: how many fields to show per row (2, 3 or 4).

## Advanced Settings

- **Setup Fee**: an extra amount charged only on the first subscription. It isn't charged on renewal. It is charged on upgrade unless **Apply Setup Fee on Upgrade** is **No** in Configuration.
- **Subscription Start Date Option**, **Fixed Subscription Start Date**, **Subscription Start Date Field**: control when subscriptions start. They appear only for saved, non-recurring plans. See [Advanced Subscription Start Date](/basic-setup/plans/advanced-subscription-start-date).
- **Free Plan Subscription Status**: for a free plan, **Active** (default) activates new subscriptions at once. Choose **Pending** if you want to approve each one.
- **Login Redirect**: the menu item to send subscribers of this plan to when they log in. Publish the **User - Membership Pro** plugin to use it. If a subscriber has several plans with a redirect, the one from the most expensive plan is used.
- **Payment Methods**: the payment plugins available for this plan. Leave **All Payment Methods** selected to offer every published plugin.
- **Currency**: use a different currency for this plan. The default is to use the currency from Configuration. If the payment plugin doesn't support the currency, the amount is converted to USD before payment. Also set **Currency Symbol**.
- **Currency Symbol**: the symbol shown for this plan. If empty, the Configuration symbol is used.
- **Subscription Complete Url (Optional)**: by default subscribers see a page with their subscription details after signing up. Enter a URL to send them elsewhere.
- **Offline Payment Subscription Complete Url (Optional)**: the same, for subscriptions paid with an offline payment method.
- **Notification Emails**: addresses, separated by commas, that receive the admin notification when someone subscribes to this plan. If empty, the addresses from Configuration are used.
- **PayPal Email**: the PayPal account that receives payments for this plan. Fill it only if this plan needs its own account. If empty, the PayPal payment plugin's email is used.
- **Publish Up** and **Publish Down**: show the plan only between these dates. Leave empty for no limit.
- **Require Coupon**: set to **Yes** to require a valid coupon code to subscribe. Default **No**.
- **Subscriptions Manage User**: if set, only this user can manage subscriptions of this plan in the frontend subscriptions management.
- **Created By**: the user who owns the plan. It is used by frontend plan management, where users see only their own plans.
- **Term And Condition Article**: the Joomla article shown as the terms and conditions for this plan. If empty, the article from Configuration is used.
- **Conversion Tracking Code**: tracking code, for example Google Ads conversion code, added to this plan's subscription complete page. See [Conversion Tracking Code](/basic-setup/conversion-tracking-code).
