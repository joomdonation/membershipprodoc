---
title: 'System - Membership Pro'
media_order: plg_system_membershippro.png
---

**System - Membership Pro** is the core system plugin of Membership Pro. It does the background work that runs whenever subscriptions are created, activated, updated, expired or deleted.

>>>>>> Membership Pro installs and enables this plugin automatically. Do not uninstall or unpublish it. Membership Pro will not work correctly without it.

## What the Plugin Does

- Generates the invoice number, when the **Activate Invoice Feature** option is enabled.
- Generates the Membership ID, when the **Generate Membership ID** option is enabled.
- Creates the user account for the subscriber and sends the activation email when the subscription becomes active, if **Only Create User Account When Membership Active/Approved** is set to **Yes** in the configuration.
- Activates the user account when the subscription becomes active, if **Send Activation Email** is set to **No**.
- Updates the subscription status and expiration date of the plan, disables old reminders when a member renews, and updates coupon usage.
- Recalculates subscription data when a subscription is deleted, and keeps subscriptions in sync with the Joomla user profile when users edit their profile.

## Settings

Go to **System -> Plugins**, find **System - Membership Pro** and open it.

- **Block account when subscription expired**: blocks the subscriber's Joomla account when a subscription expires and the user has no other active subscription. Default **No**. Super users are never blocked.
- **Calculate Coordinates**: when set to **Yes**, the plugin calculates the latitude and longitude of a subscriber from their address each time a subscription is saved, so you can show members on a map. Default **No**. To calculate coordinates for existing records, use the [Calculate Subscribers Coordinates](/scheduled-tasks/calculate-subscribers-coordinates) scheduled task.
- **Geocoding Provider**: the service used to find the coordinates. The only option is **OpenStreetMap (Nominatim)**. It shows only when **Calculate Coordinates** is **Yes**.

![System - Membership Pro plugin settings](plg_system_membershippro.png "plg_system_membershippro")

>>>>>> Think carefully before enabling **Block account when subscription expired**. A blocked subscriber cannot log in, so they cannot renew their membership from the site. You can lose renewals.
