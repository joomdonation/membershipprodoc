---
title: 'Content - Membership Tags'
published: true
---

The **Content - Membership Tags** plugin lets you show information about the logged-in subscriber, such as their name or active plans, in a Joomla article or any page that supports Joomla content plugins, such as a K2 item.

## Enable the Plugin

1. Go to **System -> Plugins**.
2. Find **Content - Membership Tags** and set its status to **Enabled**. The plugin has no settings.
3. Edit the article and enter the tags you need, for example `Hello [NAME], your active plans: [ACTIVE_PLANS]`.

## Available Tags

### User Information

- `[USERNAME]`: the username.
- `[NAME]`: the full name of the Joomla user.
- `[USER_GROUPS]`: the Joomla user groups of the user, comma separated.

### Subscription Information

- `[NAME_OF_CUSTOM_FIELD_IN_UPPERCASE]`: the value of any field in the user's subscription profile, for example `[FIRST_NAME]`, `[LAST_NAME]`, `[ORGANIZATION]` or `[EMAIL]`. Use the field name in uppercase.
- `[MEMBER_ID]`: the membership ID.
- `[CREATED_DATE]`: the date the subscriber's profile record was created.
- `[ACTIVE_PLANS]`: titles of the plans with an active subscription, comma separated.
- `[EXPIRED_PLANS]`: titles of the plans the user subscribed to that are expired and have no active subscription, comma separated.

## Notes

- The tags are replaced only for logged-in users and only on the frontend. Guests see the tags as written. Hide such content from guests with Joomla's access levels.
- If a user has no subscription profile, the subscription tags are replaced with an empty value.
- Field values come from the user's latest subscription profile.
