---
title: 'Manage Subscribers'
taxonomy:
    category:
        - docs
media_order: subscribers.png
---

A subscriber is a person who signed up for one or more plans. The Subscribers screen lists each person once, with all their plans. A subscription record, in contrast, is created each time they subscribe, renew, or upgrade. Use this screen to find a person and update their profile.

Open it in either of these ways.

1. Click the **Subscribers** icon on the Membership Pro dashboard.
2. From any Membership Pro page, open **Subscriptions -> Subscribers** in the menu.

![subscribers](subscribers.png "subscribers")

## The List

- **First Name** (with a link to the Joomla user), **Last Name** (if your forms have it), and **Email**.
- **Membership ID**: when **Generate Membership ID** is **Yes**.
- **Plans**: each plan the subscriber has, with start and end dates and the plan status (**Pending**, **Active**, **Expired**, or **Cancelled**). Click a plan to edit it.
- **ID**.

**Search** looks in first name, last name, email, membership ID, username, and name. Group members are not listed. If **Show Incomplete Payment Subscriptions** is **No**, subscribers who only have an unpaid online payment are hidden.

## Edit a Subscriber

Click a name, or select the checkbox and click **Edit**. There is no **New** or **Delete** button here. To add or delete subscriptions use the [Subscriptions](/subscriptions-management/manage-subscriptions) screen.

The form has these tabs:

- **Profile Information**: the profile fields. If the subscriber has a Joomla account you also see the username and a **Password** box. Enter a new password to reset it. Leave it empty to keep it. The membership ID is shown when available.
- **Subscriptions History**: all subscription records of the subscriber with plan, dates, amount, status, transaction ID, and invoice number (when invoices are enabled).
- Extra tabs added by plugins, for example user files.

When you save:

- The new profile data is copied to the subscriber's other subscription records.
- The email of the Joomla user is updated if no other user has the same email. If **Use Email As Username** is **Yes**, the username is updated too.
- A profile update event runs for plugins (for example to update newsletter lists).
