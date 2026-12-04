---
title: Plugins
taxonomy:
    category:
        - docs
---

### Plugins

Much of what Membership Pro does is provided by plugins, so you only enable the ones you need. Find your goal below, then open the plugin's page to set it up. Some of these plugins are documented in other chapters, next to the feature they belong to.

- [Core and Background Plugins](#core-and-background-plugins)
- [Control Sign-ups](#control-sign-ups)
- [Automate Subscription Actions](#automate-subscription-actions)
- [Restrict Access and Deliver Member Benefits](#restrict-access-and-deliver-member-benefits)
- [Show Membership Pro in Your Content](#show-membership-pro-in-your-content)
- [Add Features to the User Profile](#add-features-to-the-user-profile)
- [Send Reminders](#send-reminders)
- [Connect Other Extensions and Services](#connect-other-extensions-and-services)
- [Administration and PDF Files](#administration-and-pdf-files)
- [Removed Plugins](#removed-plugins)

>>>>> To enable a plugin, go to **System -> Plugins** and search for its name. Most names start with the plugin type, such as **Membership Pro -**, **System -** or **Content -**.

<a id="core-and-background-plugins"></a>

### Core and Background Plugins

| Plugin | What it does |
|--------|--------------|
| [System - Membership Pro](/plugins/system-membership-pro) | The core plugin. Keep it enabled. |
| [System - Membership Pro Update Subscribers Status](/plugins/update-subscribers-status) | Changes subscriptions to **Expired** after their end date. |
| [Task - Membership Pro](/scheduled-tasks) | Provides scheduled tasks for renewals, subscription status and cleanup. |
| **Installer - Membership Pro** | Lets Joomla install Membership Pro updates. Keep it enabled, and enter your **Download ID** as described in [Installation](/getting-started/installation). |

<a id="control-sign-ups"></a>

### Control Sign-ups

| If you want to... | Use |
|-------------------|-----|
| Limit how many subscriptions a plan accepts | [Membership Pro - Limit Subscriptions](/plugins/limit-subscriptions-plugin) |
| Block a plan for users with an active subscription to other plans | [Membership Pro - Plan Subscribing Restrictions](/plugins/plan-subscribing-restriction) |
| Send visitors of the registration page to your subscription page | [System - Membership Pro Registration Redirect](/plugins/registration-redirect-plugin) |
| Subscribe every new Joomla account to a plan | [User - Membership Pro](/plugins/user-membership) |
| Preselect the visitor's country on the subscription form | [Membership Pro - GeoIP](/plugins/geoip) |
| Select a plan's custom fields on the plan edit screen | [Membership Pro - Fields Assignment](/plugins/fields-assignment) |

<a id="automate-subscription-actions"></a>

### Automate Subscription Actions

| If you want to... | Use |
|-------------------|-----|
| Add subscribers to Joomla user groups | [Membership Pro - Joomla Groups](/features/joomla-groups-integration) |
| Assign subscribers to a K2 user group | [Membership Pro - K2 Groups](/plugins/k2-groups) |
| Add subscribers to VirtueMart shopper groups | [Membership Pro - Virtuemart Shopper Groups](/plugins/vm-shopper-groups) |
| Subscribe members of one plan to other plans too | [Membership Pro - Auto Subscribe](/plugins/auto-subscribe) |
| Expire other subscriptions on activation, or start new ones on expiry | [Membership Pro - Subscription Control](/plugins/subscription-control) |
| Delete the Joomla account when a user's subscriptions are deleted | [Membership Pro - Delete User Account](/plugins/delete-user-account) |
| Send subscription data to another system | [Membership Pro - Webhook](/plugins/webhook) |
| Run your own PHP code on subscription events | [Membership Pro - PHP Script](/plugins/script-plugin) |

<a id="restrict-access-and-deliver-member-benefits"></a>

### Restrict Access and Deliver Member Benefits

To choose a restriction method, see [Resources Access Restriction](/resources-access-restriction).

| If you want to... | Use |
|-------------------|-----|
| Restrict Joomla articles and categories | [System - Membership Pro Articles Restriction](/resources-access-restriction/restrict-access-to-joomla-articles) |
| Choose the required plans on the article edit form | [Content - Membership Restriction](/resources-access-restriction/restrict-access-to-joomla-articles), together with the plugin above |
| Hide only part of an article | [Content - Membership Pro Content Restriction](/resources-access-restriction/restrict-access-to-part-of-article) |
| Restrict K2 items and categories | [System - Membership Pro K2 items Restriction](/resources-access-restriction/restrict-access-to-k2-items) |
| Restrict SP Page Builder pages | [System - Membership Pro SP Page Builder Restriction](/resources-access-restriction/restrict-access-to-sp-page-builder-pages) |
| Restrict pages by URL | [System - Membership Pro URLs Restriction](/resources-access-restriction/restrict-access-to-urls) |
| Give subscribers of a plan files to download | [Membership Pro - Documents](/features/downloads-manager-plugin) |
| Give individual users their own files | [Membership Pro - User Files](/plugins/user-files) |
| Release content gradually (drip-feed) | [System - Membership Schedule Content, Documents, K2 Items and SPPageBuilder](/features/schedule-drip-feed-content-plugin) |
| Sell group memberships managed by a group administrator | [Membership Pro - Group Membership Plugin](/features/group-membership) |

<a id="show-membership-pro-in-your-content"></a>

### Show Membership Pro in Your Content

| If you want to... | Use |
|-------------------|-----|
| Show a plan list or pricing table in an article | [Content - Membership Plans](/plugins/content-membership-plans) |
| Embed a plan's subscription form in an article | [Content - Membership Pro Subscription Form](/plugins/content-subscription-form) |
| Show the logged-in subscriber's details in an article | [Content - Membership Tags](/plugins/content-membership-tags) |
| Let visitors find plans with Joomla Smart Search | [Smart Search - Membership Pro](/plugins/smart-search) |

<a id="add-features-to-the-user-profile"></a>

### Add Features to the User Profile

These plugins add a tab to the [User Profile](/frontend-items/user-profile) page. **Membership Pro - Documents** and **Membership Pro - User Files**, listed above, add tabs too.

| If you want subscribers to see or manage... | Use |
|---------------------------------------------|-----|
| The coupons assigned to them | [Membership Pro - User's Coupons](/plugins/membership-pro-user-coupons) |
| Their multi-factor authentication methods | [Membership Pro - Multi-factor Authentication](/plugins/multi-factor-authentication) |
| Their Events Booking registrations | [Membership Pro - Events Booking Registration History](/plugins/eb-registration-history) |
| Their Helpdesk Pro tickets | [Membership Pro - Helpdesk Pro Tickets History](/plugins/helpdesk-pro-tickets-history) |

<a id="send-reminders"></a>

### Send Reminders

| If you want to... | Use |
|-------------------|-----|
| Email subscribers before or after their subscription expires | [System - Membership Pro Reminder](/features/setup-reminder) |
| Send SMS reminders and notifications | [System - Membership Pro SMS, plus a Membership Pro SMS gateway plugin](/features/sms-reminders) |

<a id="connect-other-extensions-and-services"></a>

### Connect Other Extensions and Services

| If you want to... | Use |
|-------------------|-----|
| Add subscribers to mailing lists | [Membership Pro - AcyMailing, Mailchimp or ActiveCampaign](/integration/newsletters-integration) |
| Copy subscription data to user profiles (Joomla, Community Builder, JomSocial, EasySocial, Easy Profile) | [Profile synchronization plugins](/integration/synchronize-profile-data) |
| Manage categories, plans and subscriptions through Joomla's API | [Web Services - Membership Pro](/developer-documentation/web-services) |

For groups in Joomla, K2 and VirtueMart, and for webhooks, see [Automate Subscription Actions](#automate-subscription-actions).

<a id="administration-and-pdf-files"></a>

### Administration and PDF Files

| If you want to... | Use |
|-------------------|-----|
| See which user changed a plan or subscription | [Action Log - Membership Pro](/plugins/actions-log) |
| Use more CSS in PDF invoices and member cards | [Membership Pro - MPDF](/plugins/mpdf) (separate download) |

<a id="removed-plugins"></a>

### Removed Plugins

These system plugins were removed in version 4.2.1. Use the scheduled task instead.

| Old plugin | Replacement |
|------------|-------------|
| [Offline Recurring Invoice](/plugins/offline-recurring-invoice) | [Offline Recurring Invoice task](/scheduled-tasks/offline-recurring-invoice) |
| [Membership Pro Cleaner](/plugins/cleaner-plugin) | [Delete Incomplete Payment Subscriptions task](/scheduled-tasks/delete-incomplete-payment-subscriptions) |
| [Membership Pro Clean Email Logs](/plugins/clean-email-logs) | [Clean Emails Log task](/scheduled-tasks/clean-emails-log) |
| [Incomplete Payment Notification](/plugins/incomplete-payment-notification) | [Incomplete Payment Subscriptions Notification task](/scheduled-tasks/incomplete-payment-subscriptions-notification) |
