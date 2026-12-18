---
title: 'User - Membership Pro'
taxonomy:
    category:
        - docs
media_order: user-membership-pro.png
---

The **User - Membership Pro** plugin automatically signs new users up for a selected plan when their Joomla account is created, either through Joomla's own registration form or by an administrator. It is usually used with a free plan, for example to give every registered user a basic membership.

## Enable and Configure the Plugin

1. Go to **System -> Plugins**.
2. Find **User - Membership Pro** and open it.
3. Set **Plan** to the plan new users should be signed up for. Default **0** (none: the plugin does nothing).
4. Set **Status** to **Enabled** and click **Save**.

![User - Membership Pro plugin settings](user-membership-pro.png "user-membership-pro")

## How It Works

- The plugin runs only when a **new** Joomla user is created. Editing an existing user does nothing.
- It creates a subscription for the selected plan, using the name and email of the new user. The name is split at the first space into first name and last name.
- It does not run for accounts created by the Membership Pro registration process itself, because those users already get their subscription.
- If the user already has a subscription to the plan (active, expired, or created with an offline payment method), no new one is created.

>>>>> Users who sign up this way don't fill in the plan's custom fields, so only the name and email are stored. Use a plan that doesn't require other information.
