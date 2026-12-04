---
title: 'Delete User Account'
taxonomy:
    category:
        - docs
media_order: delete-user-account.png
published: true
---

This plugin deletes a subscriber's Joomla user account when their last subscription record is deleted from Membership Pro. Use it to keep your user list clean, for example when you delete test subscriptions or old records.

## Enable the Plugin

1. Go to **System -> Plugins**, find **Membership Pro - Delete User Account** and enable it.
2. Open the plugin and review **Exclude User Groups**.

## Settings

- **Exclude User Groups**: users in the selected groups are never deleted, even when all their subscriptions are deleted. Default: Author, Editor, Publisher, Manager, Administrator and Super Users.

![Delete User Account plugin settings](delete-user-account.png "delete-user-account")

>>>>> Administrator and Super Users are always excluded, even if you remove them from the list.

## How It Works

- The plugin runs each time a subscription record is deleted.
- If the user has no active or expired subscription left (and no offline-payment subscription waiting for approval), the Joomla account is deleted, together with any remaining subscription records of that user.
- Subscriptions without a Joomla user are ignored.

>>>>>> Deleting a user account cannot be undone. Test with a non-critical account first.
