---
title: Plans
media_order: 'plans_list_default_layout.png,plans_list_columns.png,plans_list_pricing_table.png,plans_list_pricing_table_circle.png,plans_list_pricing_table_flat.png'
---

The Plans page lists the subscription plans you set up in Membership Pro, from one category or from all categories. Visitors can browse the plans, open a plan's details, or click **Sign Up** to subscribe. Membership Pro offers five layouts, each with its own menu item type.

## Create the Menu Item

1. Go to **Menus**, open your menu and click **New**.
2. Click **Select** next to **Menu Item Type**, then choose one of the layouts below under **Membership Pro**.
3. Set the options, then save.

| Menu item type | Layout |
|---|---|
| **Plans List Default Layout** | A list of plans |
| **Plans List Column Layout** | Plans in columns |
| **Pricing Table Layout** | A pricing table |
| **Pricing Table Circle Layout** | A pricing table with the price in a circle |
| **Pricing Table Flat Layout** | A flat-style pricing table |

## Options for All Layouts

Besides the common Joomla menu item options, every layout has these options:

- **Select Category**: show the plans of this category. If you leave it empty (default **0**), plans from all categories are shown.
- **Plans**: show only the plans you select. If you select none, all plans are shown.
- **Exclude Plan Ids**: IDs of plans to hide, separated by commas.
- **Number Plans Per Page**: how many plans to show per page. Leave empty to show all.
- **Intro Text**: text shown at the top of the plans list.

## Plans List Default Layout

![Plans List Default Layout](plans_list_default_layout.png)

Extra options:

- **Link Plan Title**: link the plan title to the plan details page. Default **Yes**.
- **Show Plan Information**: show details such as duration, price and setup fee. Default **Yes**.
- **Plan Information Position**: where the information is shown: **Right** (default), **Top** or **Bottom**. Available when **Show Plan Information** is **Yes**.

## Plans List Column Layout

![Plans List Columns Layout](plans_list_columns.png)

Extra options:

- **Link Plan Title**: link the plan title to the plan details page. Default **Yes**.
- **Min Height**: minimum height of each plan box. Default **130**. If a scrollbar appears in a box, increase the value.

## Pricing Table Layout

![Plans List Pricing Table Layout](plans_list_pricing_table.png)

Extra options:

- **Recommended Plan ID**: ID of the plan to mark as recommended.
- **Show Details Button**: show a button that opens the plan details page. Default **No**.
- **Header Background Color** (Display Settings tab): default `#363948`.
- **Price Background Color** (Display Settings tab): default `#27ae60`.
- **Recommended Plan Price Background Color** (Display Settings tab): default `#eb5e4c`.
- **Recommended Badge Background Color** (Display Settings tab): default `#27ae60`.

To list plan features as in the demo site, edit the plan and enter this HTML in its **Short Description**:

```html
<ul>
<li class="plan-feature">1 GB RAM</li>
<li class="plan-feature">25 GB HD</li>
<li class="plan-feature">2 GHz Speed</li>
<li class="plan-feature">Unlimited upload</li>
<li class="plan-feature">Unlimited download</li>
<li class="plan-feature">24h</li>
</ul>
```

## Pricing Table Circle Layout

![Plans List Pricing Table Circle Layout](plans_list_pricing_table_circle.png)

Extra options:

- **Recommended Plan ID**: ID of the plan to mark as recommended.
- **Standard Plan Background Color**: default `#00B69C`.
- **Recommended Plan Color**: default `#F75500`.
- **Show Details Button**: show a button that opens the plan details page. Default **No**.

## Pricing Table Flat Layout

![Plans List Pricing Table Flat Layout](plans_list_pricing_table_flat.png)

This layout has the same extra options as the circle layout:

- **Recommended Plan ID**, **Standard Plan Background Color** (default `#00B69C`), **Recommended Plan Background Color** (default `#F75500`) and **Show Details Button** (default **No**).
