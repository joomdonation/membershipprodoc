---
title: 'Manage Subscriptions'
media_order: 'frontend-subscriptions-management.png,manage-subscriptions-permission.png'
---

Membership Pro lets authorized users manage subscriptions from the frontend. As in the backend, they can view, create, renew and delete subscription records, change their status and export them. Use it for staff who should not have administrator access.

![Manage Subscriptions](frontend-subscriptions-management.png)

## Set Up

1. Go to **Membership Pro -> Configuration** and click **Options** in the toolbar.
2. Select the user group, set **Manage Subscriptions** to **Allowed**, then save.

   ![Permission Settings](manage-subscriptions-permission.png)

3. Create a menu item with the type **Membership Pro -> Subscriptions Management**. Set its **Access** level to match the user group, for example **Special**.

Authorized users can log in and open this menu item to manage subscriptions.

## Menu Item Options

Besides the common Joomla menu item options:

- **Hide Buttons**: toolbar buttons to hide: **New**, **Edit**, **Delete**, **Publish/Unpublish**, **Renew Subscription**, **Export**, **Export PDF**, **Disable Reminders**, **Mass Mail** and **Request Payment**.
- **Plans**: manage subscriptions of the plans you select. If empty, all plans are included.
- **Exclude Plans**: leave out subscriptions of these plans.
- **Default Subscription Status**: **All** (default), **Pending**, **Active** or **Expired**.
- **Intro Text**: text shown at the top of the page.
- **Display Options tab**: show or hide the columns **Last Name**, **Created Date**, **Amount**, **Coupon**, **Membership ID** and **ID**. All are shown by default. **Coupon** and **Membership ID** also depend on the matching features being enabled in the configuration.
- **Number Records**: records per page. Leave empty to use the default.
