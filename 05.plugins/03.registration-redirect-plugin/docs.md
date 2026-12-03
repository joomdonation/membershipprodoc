---
title: 'System - Registration Redirect'
taxonomy:
    category:
        - docs
media_order: membershippro-system-registration-redirect.png
---

This plugin redirects visitors to your Membership Pro subscription page when they open the Joomla, Community Builder or JomSocial registration page. Use it when all registrations must go through a membership plan.

## Enable the Plugin

1. Go to **System -> Plugins**, find **System - Membership Pro Registration Redirect** and enable it.
2. Open the plugin and set the parameter below.
3. Save.

## Settings

- **Subscription Page URL**: the URL visitors are sent to. Enter the URL of the page where users start a subscription, for example your plans list. Leave it empty to use the URL of an existing Membership Pro menu item (categories, plans, plan or register), or the default plans page if none is found.

![Registration Redirect plugin settings](membershippro-system-registration-redirect.png "membershippro-system-registration-redirect")

## Notes

- The plugin works only on the front end, and only the registration pages of `com_users`, Community Builder and JomSocial are redirected. Login pages are not affected.
- If **Use Email As Username** is enabled in the Membership Pro configuration, the plugin also lets users log in with their email address by converting it to the matching username.
