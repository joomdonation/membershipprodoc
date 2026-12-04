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

Use either of these ways:

1. Go to **Components -> Membership Pro -> Categories**.
2. On any Membership Pro page, go to **Setup -> Categories**.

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
| **Exclusive Plans** | Allows only one active subscription among the plans in this category. See [Exclusive Plans and Grouping Plans](#exclusive-plans-and-grouping-plans). |
| **Grouping Plans** | Treats the plans in this category as one plan when subscriptions are dated. See [Exclusive Plans and Grouping Plans](#exclusive-plans-and-grouping-plans). |
| **Access** | The Joomla access level allowed to see the category. Usually **Public**. |
| **Published** | Unpublished categories are not shown on the frontend. |

On a multilingual site, a **Translation** tab also appears so you can translate the title, alias and description for each language.

## Exclusive Plans and Grouping Plans

These two category settings control how the plans in a category affect each other. Both are **No** by default.

| You want | Enable |
| -------- | ------ |
| Members to hold only one plan of the category at a time, for example Bronze, Silver or Gold. | **Exclusive Plans** |
| Members to switch between plans of the category without losing paid time, for example a monthly and a yearly version of the same membership. | **Grouping Plans** |

Both settings apply only to plans assigned directly to the category. Plans in its subcategories are not included.

### Exclusive Plans

When **Exclusive Plans** is **Yes** and a member has an active subscription to a plan in the category:

- The sign up button is hidden for the other plans in the category.
- If the member opens the signup form of one of those plans through a direct link, they are redirected to the home page with the message "You can only have active subscription of one plan in the same category at a time only".
- The member can still renew their current plan, following your renewal settings.
- The member can still move to another plan in the category through an [upgrade option](/basic-setup/plans/upgrade-options). The old subscription ends when the upgrade is completed. Set up upgrade options if you want members to switch before their subscription ends.

After the subscription expires (including any **Grace Period** set in **Membership Pro -> Configuration**), the member can sign up for any plan in the category again.

>>>>> The rule has limits. It works only for logged-in members on the frontend, so it does not stop you from adding a second subscription in the backend. A pending subscription, such as an unapproved offline payment, does not count as active. A member who held the other plan before can still reach its signup form through a direct link. The category must be published.

### Grouping Plans

When **Grouping Plans** is **Yes**, Membership Pro looks at all plans in the category when a logged-in member subscribes to one of them:

- **Start date**: if the member has an active subscription to any plan in the category, the new subscription starts when that one ends. With several, the latest end date is used.
- **Expired subscriptions**: if **Always use expired date of previous subscription as start date of the renewal subscription** is **Yes** in **Membership Pro -> Configuration**, an expired subscription to any plan in the category also sets the start date.
- **Reminders**: when the new subscription becomes active, the member stops getting expiry reminder emails for their other subscriptions in the category.

For example, a member has a Monthly plan that ends on 30 June and buys the Yearly plan on 10 June. The Yearly subscription starts on 30 June, so the member keeps the remaining 20 days.

Grouping does not change the price. Buying another plan in the category is charged as a new signup, not at that plan's renewal price.

The start date rule does not apply to lifetime plans being purchased, or to plans where the customer picks the start date (**Determine By Customer**, see [Advanced Subscription Start Date](/basic-setup/plans/advanced-subscription-start-date)).

>>>>>> Do not put a lifetime plan in a grouping category with time-limited plans. A member who owns the lifetime plan and then buys another plan in the category gets a start date at the end of the lifetime subscription (year 2099).

>>>>>> Take care with upgrades between plans in a grouping category. An upgrade ends the old subscription immediately, but the new one can be dated to start on the old end date. Use an upgrade option whose **Prorated** setting is one of the **Keep Duration** choices, or leave **Grouping Plans** set to **No**.

Access can differ before the new start date. Membership Pro counts a subscription as active only from its start date, but the [Joomla Groups](/features/joomla-groups-integration) plugin can assign the new plan's user groups as soon as the subscription is activated.

### Using Both Together

You normally need only one of the two. **Exclusive Plans** stops members from buying a second plan in the category while one is active, so **Grouping Plans** then has little to act on.

## Category Emails & Messages

The **Emails & Messages** tab lets you override the global messages for all plans in the category. Use it, for example, to send a different welcome email to members of one category.

When Membership Pro needs a message, it uses the first one it finds in this order:

1. The message set on the plan.
2. The message set on the category.
3. The global message from **Membership Pro -> Emails & Messages**.

![Category emails and messages](category-messages.png "Category emails and messages")
