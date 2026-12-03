---
title: 'Content - Subscription Form'
published: true
media_order: content-subscription-form.png
---

The **Content - Membership Pro Subscription Form** plugin embeds the subscription form of a plan in a Joomla article, or any page that supports Joomla content plugins, such as a K2 item. Visitors can sign up without leaving the page.

## Enable the Plugin

1. Go to **System -> Plugins**.
2. Find **Content - Membership Pro Subscription Form** and open it.
3. Choose the **Layout**, set **Status** to **Enabled** and click **Save**.

### Settings

- **Layout**: how the form is displayed. Options: **Default Layout**, **Columns Layout**. Default **Default Layout**.

## Insert a Form in an Article

Edit the article and enter `{mpsubscriptionform PLAN_ID}` where the form should appear. For example, `{mpsubscriptionform 2}` shows the subscription form of the plan with ID 2.

![Subscription form inside an article](content-subscription-form.png "content-subscription-form")

## Notes

- The plugin works on the frontend only.
- If the plan ID does not exist, nothing is displayed.
- Add one tag per plan. To let visitors choose between plans, use [Content - Membership Plans](/plugins/content-membership-plans) instead.
