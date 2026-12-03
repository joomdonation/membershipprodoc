---
title: 'Restrict access to SP Page Builder Pages'
media_order: 'sp_page_builder_restrictions.png,plugin_parameters.png'
---

Use this method to restrict pages created with [SP Page Builder](https://www.joomshaper.com/page-builder) to subscribers of selected plans.

## How It Works

When a visitor opens a restricted page without an active subscription to one of the allowed plans, Membership Pro redirects them to the plans page and shows a message asking them to subscribe. After they log in or subscribe, they are sent back to the page.

Super administrators are never restricted, and neither is the page's creator.

## Set Up

1. Go to **System -> Plugins**, find **System - Membership Pro SP Page Builder Restriction** and enable it.
2. Edit a plan. A new tab called **SP PageBuilder Restriction Settings** appears.
3. In the **Categories** section, select the categories you want. All pages in these categories are restricted to subscribers of this plan.
4. In the **Pages** section, select individual pages to restrict to subscribers of this plan.
5. Save the plan.

![SP Page Builder restriction settings on the plan form](sp_page_builder_restrictions.png "SP PageBuilder Restriction Settings tab")

## Plugin Settings

Open **System - Membership Pro SP Page Builder Restriction** in **System -> Plugins**.

- **Redirect URL**: the page non-subscribers are sent to. It should list your subscription plans. Leave it empty and Membership Pro finds the best page automatically.
- **Display Pages in Profile**: when **Yes**, the [User Profile](/frontend-items/user-profile) shows a **My Pages** tab listing the pages the subscriber can access. Default **No**.
- **Release pages older than X days**: pages older than this number of days become free for everyone. Default **0** (disabled).
- **Show On Frontend**: when **Yes**, the tab also appears on the frontend plan add/edit form. Default **No**.

![Plugin settings](plugin_parameters.png "Plugin settings")

The message shown after the redirect is a fixed text from the language file (`OSM_SPPAGEBUILDER_PAGE_ACCESS_RESITRICTED`). You can change it with a Joomla language override.
