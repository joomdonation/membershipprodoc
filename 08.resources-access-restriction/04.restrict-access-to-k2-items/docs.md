---
title: 'Restrict access to K2 items'
media_order: 'restrict_messages.png,k2_items_restrictions_setup.png'
---

Use this method to restrict K2 items, or whole K2 categories, to subscribers of selected plans. It works like the [Joomla articles restriction](/resources-access-restriction/restrict-access-to-joomla-articles), for K2 content.

## How It Works

When a visitor opens a restricted K2 item:

1. If the visitor has an active subscription to one of the plans allowed to access the item, the item is shown.
2. Otherwise, depending on the **Protection Method**:
   - **Prevent Access to Item K2 Detail Page**: the visitor is redirected to the plans page with a message asking them to subscribe.
   - **Hide fulltext from none subscribers**: the visitor stays on the item page and sees the intro text followed by the **Content Restricted Message**.

Super administrators are never restricted.

## Set Up

1. Go to **System -> Plugins**, find **System - Membership Pro K2 items Restriction** and enable it.
2. Edit a plan. A new tab called **K2 Items Restriction Settings** appears.
3. In the **K2 Categories** section, select the categories you want. All items in these categories are restricted to subscribers of this plan.
4. In the **K2 Items** section, select individual items to restrict to subscribers of this plan.
5. Save the plan.

![K2 items restriction settings on the plan form](k2_items_restrictions_setup.png "K2 Items Restriction Settings tab")

>>>>> If your site has many K2 categories and items, set **Setup Method** to **Simple** in the plugin. The plan tab then shows two text boxes where you enter the category IDs and item IDs, separated by commas.

## Plugin Settings

Open **System - Membership Pro K2 items Restriction** in **System -> Plugins**.

- **Redirect URL**: the page non-subscribers are sent to. It should list your subscription plans. Leave it empty and Membership Pro finds the best page automatically.
- **Protection Method**: **Prevent Access to Item K2 Detail Page** (redirect) or **Hide fulltext from none subscribers** (show intro text and message). Default **Prevent Access to Item K2 Detail Page**.
- **Display K2 Items In Profile**: when **Yes**, the [User Profile](/frontend-items/user-profile) shows a **My K2 items** tab with the items the subscriber can access. Default **No**.
- **Allow Search Engine**: when **Yes**, search engine bots can see the protected content. Default **No**.
- **Make New Items Free For X Days**: new items are free for everyone during their first X days after publishing. Default **0** (disabled).
- **Release K2 Items Older Than X Days**: items older than X days become free for everyone. Default **0** (disabled).
- **Display Empty Categories**: with the default setup method, show categories that have no items in the plan tab. Default **No**.
- **Restrict Children Categories**: when **Yes**, restricting a category also restricts its child categories. Default **No**.
- **Setup Method**: **Default** (select categories and items from lists) or **Simple** (enter IDs). Default **Default**.
- **Show On Frontend**: when **Yes**, the tab also appears on the frontend plan add/edit form. Default **No**.

## Change the Restriction Message

With **Hide fulltext from none subscribers**, the hidden text is replaced by the **Content Restricted Message**. Go to **Membership Pro -> Emails & Messages**, open the **General Messages** tab and edit **Content Restricted Message**. You can use `[SUBSCRIPTION_URL]` (the plans page), `[PLAN_TITLES]` and `[PLAN_IDS]` in the message.

![Content Restricted Message](restrict_messages.png "Content Restricted Message")

With **Prevent Access to Item K2 Detail Page**, the message shown after the redirect is a fixed text from the language file (`OS_MEMBERSHIP_K2_ARTICLE_ACCESS_RESITRICTED`). You can change it with a Joomla language override.

## Show the Plans in the Message

1. Enable the [Content - Membership Plans](/plugins/content-membership-plans) plugin and choose a layout.
2. Add `{membershipplans ids="[PLAN_IDS]"}` to the **Content Restricted Message** where you want the plans to appear.

>>>>> To put subscribers into a K2 user group when their subscription is active, see the [K2 Groups](/plugins/k2-groups) plugin.
