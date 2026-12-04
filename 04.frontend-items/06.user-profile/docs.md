---
title: 'User Profile'
media_order: user_profile.png
taxonomy:
    category:
        - docs
---

The User Profile page is the subscriber's account area. From it, subscribers can:

- Update their profile information, including username and password. Changes are synchronized to all of their subscription records.
- See their active plans and expiry dates (**My Subscriptions** tab).
- See all their subscription records (**Subscription History** tab).
- Renew their membership, if renew options are available.
- Upgrade their membership, if upgrade options are available.
- Cancel a recurring subscription (see below).

![User Profile](user_profile.png)

## Create the Menu Item

1. Go to **Menus**, open your menu and click **New**.
2. Click **Select** next to **Menu Item Type**, then choose **Membership Pro -> User Profile**.
3. Set the options below, then save.

Users must be logged in. A user with no subscription is redirected to the Joomla user profile, or sees a message, depending on **No subscription behavior**.

## Menu Item Options

Besides the common Joomla menu item options:

- **Show My Subscriptions Tab**: default **Yes**.
- **Show Subscriptions History**: default **Yes**.
- **Show Edit Profile**: default **Yes**. Set it to **No** to hide the edit profile tab.
- **Show Renew Membership Options**: default **Yes**. Set it to **No** only if you have a separate [Renew Membership](/frontend-items/renew-membership) menu item.
- **Show Upgrade Membership Options**: default **Yes**. Set it to **No** only if you have a separate [Upgrade Membership](/frontend-items/upgrade-membership) menu item.
- **No subscription behavior**: what happens when a user without any subscription opens the page. **Redirect to Joomla! core user profile** (default) or **Display no profile message**.
- **Active Tab**: the tab shown first: **Default**, **Edit Profile**, **My Subscriptions** or **Subscriptions History**.
- **Intro Text**: text shown at the top of the page.
- **Additional Tabs**: add your own tabs. For each, enter a **Tab Title** and **Tab Content**.

## Cancel a Recurring Subscription

A subscriber can cancel a recurring subscription from the **My Subscriptions** tab with the **Cancel Subscription** button next to an active subscription.

- **Enable User Cancel Recurring Subscription** in **Membership Pro -> Configuration** must be **Yes**, which is the default. Set it to **No** to hide the button and let only administrators and staff cancel.
- The button only works with payment plugins that support cancellation. See the [supported payment plugins](/subscriptions-management/cancel-recurring-subscription#supported-payment-plugins). For other payment methods, the subscriber cannot cancel from the site.
- If the payment plugin supports it, an **Update Card** button also appears for subscriptions that are not cancelled.

## Show Protected Resources in the Profile

Some plugins add tabs to the profile page, for example **My Articles**, **My Pages**, **My Downloads** and **My Schedule Content**. See [User's Resources](/frontend-items/user-resources).

## Let Members Hide Themselves From the Members List

If you set **Enable Select Show/Hide On Members List** to **Yes** in **Membership Pro -> Configuration**, subscribers can choose on their profile page whether they appear in the [members list](/frontend-items/display-members-list).
