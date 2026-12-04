---
title: 'Use Joomla ACL'
visible: true
---

Every Joomla item that supports access control (menu items, modules, categories, articles, EDocman documents and many more) has an **Access** field that decides which user groups can see it. You can use this with Membership Pro: put subscribers of a plan in a Joomla user group, then restrict items to that group. Public visitors and ordinary registered users cannot see them.

This is the most flexible method because it works for anything that has an **Access** field, not only articles.

## Set Up

1. Log in to the administrator area with a super administrator account.
2. Go to **Users -> Groups -> New** and create a group called **Subscribers**, as a child of **Registered**.
3. Go to **Users -> Access Levels -> New** and create an access level called **Subscribers**. Tick only the **Subscribers** user group for it.
4. Enable the **Membership Pro - Joomla Groups** plugin, then edit the plan and assign its subscribers to the **Subscribers** group. See [Joomla User Groups](/features/joomla-groups-integration) for the full steps.
5. Edit each item you want to restrict (menu item, module, article...) and set its **Access** to **Subscribers**.

## How It Works

- When a user's subscription becomes active, the user is added to the **Subscribers** group and gets the **Subscribers** access level. The user can now see the restricted items.
- When the subscription expires, the user is removed from the group, loses the access level and can no longer see the items.
- Create a separate group and access level for each plan (or set of plans) if you want to give different plans access to different items.

>>>>> With this method, visitors without access are not redirected to the plans page. Joomla hides the item, or shows its own login or "not authorised" page. If you want a redirect to your plans with an explanation, use one of the other methods in this chapter.
