---
title: 'Multi-factor Authentication'
taxonomy:
    category:
        - docs
published: true
media_order: mfa.png
---

The **Membership Pro - Multi-factor Authentication** plugin lets subscribers manage the Joomla multi-factor authentication (MFA) methods of their account from the Membership Pro user profile page. They don't need to open the Joomla user edit form.

## Enable the Plugin

1. Go to **System -> Plugins**.
2. Find **Membership Pro - Multi-factor Authentication** (plugin group `osmembership`) and set its status to **Enabled**.

The plugin has no settings of its own.

## How It Works

When a subscriber opens the Membership Pro user profile, a new **Multi-Factor Authentication** tab appears. It shows the standard Joomla MFA setup screen, where the subscriber can add, edit or remove authentication methods for their account.

![Multi-factor authentication tab in the user profile](mfa.png "mfa")

>>>>> The methods available to subscribers are the ones enabled in Joomla (**System -> Plugins**, plugin group **Multi-factor Authentication**). Enable at least one of them, otherwise the tab is not shown.
