---
title: 'User''s Resources'
media_order: 'my_downloads.png,my_pages.png,my_schedule_content.png,access_resources_from_profile.png'
---

Membership Pro can give subscribers access to restricted resources when they sign up for a plan. Use these menu item types to show subscribers a list of the resources they can open. Each type lists only what the logged-in user is allowed to access.

Create each menu item with **Menus**, then **New**, then **Select** next to **Menu Item Type**, and choose the type under **Membership Pro**.

## User's Documents

Menu item type: **User's Documents**. It lists the documents the subscriber can download. Use it with the [Downloads Manager plugin](/advanced-features/downloads-manager-plugin). The plugin must be enabled.

Options:

- **Show Modified Date**: show the last modified date of each document. Default **No**.
- **Intro Text**: text shown at the top of the page.

![My Downloads](my_downloads.png)

## My Pages

Menu item type: **My Pages**. It lists the pages and URLs the subscriber can open. Use it with [URLs restriction](/resources-access-restriction/restrict-access-to-urls).

![My Pages](my_pages.png)

## My Articles

Menu item type: **My Articles**. It lists the Joomla articles the subscriber can access. Use it with [articles restriction](/resources-access-restriction/restrict-access-to-joomla-articles).

## User's Schedule Content

Menu item type: **User's Schedule Content**. It lists the scheduled (drip feed) articles available to the subscriber. See [Schedule Drip Feed Content](/advanced-features/schedule-drip-feed-content-plugin). The **System - Membership Schedule Content** plugin must be enabled, or the page shows a message.

Options:

- **Select Plan**: show the scheduled content of this plan. If a subscriber has several plans with scheduled content, a plan dropdown lets them switch.
- **Intro Text**: text shown at the top of the page.

![My Schedule Content](my_schedule_content.png)

## Other Resource Menu Item Types

These types work the same way and use the matching plugins:

- **My K2 Items**: K2 items the subscriber can access.
- **User's Schedule K2 Items**: scheduled K2 items.
- **User's Schedule SP Page Builder Pages**: scheduled SP Page Builder pages.
- **My Files**: files you upload for individual users. Upload them to `media/com_osmembership/userfiles/<username>` or `media/com_osmembership/userfiles/<userid>`.
- **Download Ids**: the download IDs available to the logged-in user.

## Show Resources in the User Profile

Instead of separate menu items, you can show resources as tabs on the [User Profile](/frontend-items/user-profile) page.

1. **My Articles**: go to **System -> Plugins**, edit **System - Membership Pro Articles Restriction** and set **Display Articles in Profile** to **Yes**.
2. **My Pages**: edit **System - Membership Pro URLs Restriction** and set **Display Urls In Profile** to **Yes**.
3. **My Downloads**: shown automatically when you use the Downloads Manager plugin.
4. **My Schedule Content**: shown automatically when you use Schedule Content.

![Access resources from the user profile](access_resources_from_profile.png)
