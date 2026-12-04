---
title: Categories
taxonomy:
    category:
        - docs
process:
    markdown: true
    twig: true
media_order: 'categories.png,new-category.png,category-messages.png'
---

Categories let you organize subscription plans into groups and subgroups. They are optional. Create them if you have many plans, or if you want a rule to apply to a whole group of plans, such as allowing only one active subscription per group.

## Open the Categories Page

Use any of these ways:

1. Go to **Components -> Membership Pro -> Categories**.
2. Open the Membership Pro dashboard and click the **Categories** icon.
3. On any Membership Pro page, go to **Setup -> Categories**.

The list shows each category with its number of plans (click the number to see those plans), access level, published state and ID. Subcategories appear indented under their parent. Drag the handle in the first column to reorder categories.

![Categories list](categories.png "Categories list")

## Add a Category

Click **New** in the toolbar, fill in the **General** tab, then save.

![Add New Category](new-category.png "Add New Category")

| Setting | Description |
| ------- | ----------- |
| **Title** | The category name. Visitors see it on the frontend. |
| **Alias** | Used to build the category's URL. If you leave it blank, Membership Pro generates it from the title. |
| **Parent Category** | Choose a parent to create a subcategory. Leave it empty for a top-level category. |
| **Description** | Shown on the frontend category page. |
| **Exclusive Plans** | If **Yes**, a subscriber can have an active subscription to only one plan in this category at a time. |
| **Grouping Plans** | If **Yes**, Membership Pro treats all plans in the category as one plan. Subscribing to any plan in the category counts as renewing the user's subscriptions to the other plans in it. |
| **Access** | The Joomla access level allowed to see the category. Usually **Public**. |
| **Published** | Unpublished categories are not shown on the frontend. |

On a multilingual site, a **Translation** tab also appears so you can translate the title, alias and description for each language.

## Category Emails & Messages

The **Emails & Messages** tab lets you override the global messages for all plans in the category. Use it, for example, to send a different welcome email to members of one category.

When Membership Pro needs a message, it uses the first one it finds in this order:

1. The message set on the plan.
2. The message set on the category.
3. The global message from **Membership Pro -> Emails & Messages**.

![Category emails and messages](category-messages.png "Category emails and messages")
