---
title: 'Subscription Form'
media_order: onetime_subscription_form.png
---

The Subscription Form page lets users enter their details and pay to sign up for a plan. Users normally reach it by clicking **Sign Up** in a plans list or on the plan details page. You can also link to it directly from a menu item.

![Subscription Form](onetime_subscription_form.png)

## Create the Menu Item

1. Go to **Menus**, open your menu and click **New**.
2. Click **Select** next to **Menu Item Type**, then choose **Membership Pro -> Subscription Form** (or **Subscription Form Columns Layout** to show the form fields in columns).
3. Set **Select Plan**, then save.

Besides the common Joomla menu item options, both menu item types have one option:

- **Select Plan** (required): the plan users sign up for when they open the menu item. Choose a published plan.

## Customize the Subscription Form

- **Let users create an account**: go to **Membership Pro -> Configuration**, open the User Registration Settings tab and set **Registration Integration** to **Yes**. Users then enter a username and password when they sign up.
- **Let existing users log in first**: in **Membership Pro -> Configuration**, set **Show Login Box On Subscription Page** to **Yes**. The subscription is then assigned to the account the user logs in with. Set it to **Yes** if you allow registration.
- **Forgot username/password links**: set **Show Forgot Username/Password Options** to **Yes** in the same screen. It is available when the login box is shown.
- **Show, hide or require fields**: go to **Membership Pro -> Custom Fields**, then publish, unpublish or mark the field as required.
- **Rename a field**: edit the custom field and change its **Title**, for example from Organization to Company.
- **Collect more information**: create your own fields in **Membership Pro -> Custom Fields**. Membership Pro creates a set of core fields (such as **First Name** and **Last Name**) at install. Fee fields can also change the subscription price based on the user's choices.
