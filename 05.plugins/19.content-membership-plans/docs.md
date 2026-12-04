---
title: 'Content - Membership Plans'
---

The **Content - Membership Plans** plugin displays subscription plans inside a Joomla article, or any page that supports Joomla content plugins, such as a K2 item. Use it to show a plan list or pricing table in the middle of your own content.

## Enable the Plugin

1. Go to **System -> Plugins**.
2. Find **Content - Membership Plans** and open it.
3. Set **Layout** (see below), set **Status** to **Enabled** and click **Save**.

### Settings

- **Layout**: how the plans are displayed. Options: **Default Layout**, **Columns Layout**, **Pricing Table**, **Pricing Table Circle**, **Pricing Table Flat**. Default **Default Layout**.

## Display Plans in an Article

Edit the article and enter one of these tags where the plans should appear:

| Tag | Result |
|-----|--------|
| `{membershipplans ids="*"}` | All published plans. |
| `{membershipplans ids="cat-3"}` | All plans in the category with ID 3. |
| `{membershipplans ids="2,4,5"}` | The plans with ID 2, 4 and 5. |

## Notes

- The plugin works on the frontend only.
- Plans are shown in the same way as the **Plans** menu item, with the layout selected in the plugin. The number of plans is not limited.
- Only one layout can be selected, so all tags on your site use the same layout.
