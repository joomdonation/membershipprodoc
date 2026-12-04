---
title: 'Quick Start'
taxonomy:
    category:
        - docs
---

Follow these steps to go from a new installation to a working membership site: one paid plan, a payment method, a sign-up page and a tested subscription. Restricting content to members is an optional step. Each step links to the full documentation if you need more options.

Before you start, [install Membership Pro](/getting-started/installation).

## Step 1: Check the Basic Settings

Go to **Membership Pro -> Configuration**, check these settings on the **General** tab, then click **Save**.

- **Currency** and **Currency Symbol**: the currency you sell in. The default currency is **USD**.
- **Registration Integration**: keep it set to **Yes** (the default on a new installation), so subscribers get a Joomla account and can log in.
- **Only Create User Account When Membership Active/Approved**: we recommend **Yes**. Accounts are then created only after payment or your approval.
- **From Name**, **From Email** and **Notification emails**: who sends the emails, and who is told about new subscriptions.

See [Configuration](/getting-started/configuration) for the other settings.

## Step 2: Create a Plan

1. Go to **Membership Pro -> Plans** and click **New**.
2. Enter a **Title**, for example `Gold Membership`.
3. Enter the **Price**, for example `50`. Enter `0` for a free plan.
4. Set the **Subscription Length**, for example **1 Year**.
5. Enter a **Short Description**, which visitors see in the plans list.
6. Make sure **Published** is **Yes**, then save.

You don't need categories for your first plan. For renewals, upgrades and recurring billing, see [Plans](/basic-setup/plans).

## Step 3: Set Up Payment

Go to **Membership Pro -> Payment Plugins**. On a new installation, **PayPal** and **Authorize.net** are published.

1. Click **os_paypal**. Set **Environment** to **Sandbox** while you test, enter your **Sandbox Paypal Email**, and save. See [PayPal](/basic-setup/payment-plugins/paypal).
2. To accept bank transfer or cash, publish **os_offline**. See [Offline Payment](/basic-setup/payment-plugins/offline-payment). It is also the easiest way to test your setup.
3. Unpublish the payment methods you don't use, such as **Authorize.net**.

For other gateways, see [Payment Plugins](/basic-setup/payment-plugins).

## Step 4: Add Menu Items

Visitors need a way to find your plans, and members need an account page.

1. Go to **Menus**, open your menu and click **New**.
2. Next to **Menu Item Type**, click **Select** and choose **Membership Pro -> Plans List Default Layout**. Give it a title such as `Join Us` and save. See [Plans](/frontend-items/plans) for the other layouts.
3. Create a second menu item of type **Membership Pro -> User Profile**, for example `My Account`. Members use it to update their profile, renew and upgrade. See [User Profile](/frontend-items/user-profile).

## Step 5: Restrict Content to Members (Optional)

Skip this step if you only use Membership Pro to sell plans and manage memberships. If members should get access to protected content on your site, a common choice is to restrict Joomla articles:

1. Go to **System -> Plugins** and enable **System - Membership Pro Articles Restriction**.
2. Edit your plan and open the **Articles Restriction Settings** tab.
3. Select the article categories or articles that are for members only, then save.

To protect menu items, modules or other extensions, add subscribers to a [Joomla user group](/features/joomla-groups-integration) instead. For all the methods, see [Resources Access Restriction](/resources-access-restriction).

## Step 6: Test a Subscription

1. Open your site in a private browser window, so you are not logged in.
2. Open the plans page, click **Sign Up**, fill in the form and choose a payment method.
3. If you chose offline payment, the subscription is **Pending**. In the administrator area, go to **Membership Pro -> Subscriptions** and click its **Pending** status to make it **Active**.
4. Log in as the test subscriber and check that the subscription appears on the account page. If you did Step 5, also check that you can open the restricted articles.
5. Check that the subscriber and the administrator received their emails. If not, see [Validate Mail Settings](/troubleshooting/validate-mail-settings).

## Step 7: Go Live

- In **os_paypal**, change **Environment** to **Live** and enter your **Paypal Email**.
- Adapt the default texts in [Emails & Messages](/basic-setup/emails-messages). If you use offline payment, add your payment instructions there.
- Delete your test subscriptions and test user accounts.
- Make sure subscriptions expire on time. A new installation enables the [Update Subscribers Status](/plugins/update-subscribers-status) plugin for this. It runs when people visit your site. To use Joomla Scheduled Tasks instead, see [Update Subscriptions Status](/scheduled-tasks/update-subscriptions-status).

## What to Set Up Next

- [Email Reminders](/features/setup-reminder): ask members to renew before they expire.
- [Invoices](/features/invoice-integration): send PDF invoices.
- [Coupons](/features/coupons): offer discounts.
- [Custom Fields](/basic-setup/custom-fields): collect more information on the subscription form.
- [Tax Rules](/basic-setup/tax-rules): charge tax or VAT.
