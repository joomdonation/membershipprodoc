---
title: 'Membership Pro - PHP Script'
taxonomy:
    category:
        - docs
media_order: membershippro-php-script.png
---

Use **Membership Pro - PHP Script** to run your own PHP code when something happens to a subscription: it is created, becomes active, expires or is updated. You can also run code when a subscriber updates their profile.

>>>>>> The code is run with PHP `eval()` and has full access to your site. Only enter code you trust, and test it on a staging site first.

## Enable the Plugin

1. Go to **System -> Plugins**, find **Membership Pro - PHP Script** and enable it.
2. Edit a plan and open the **PHP Script Settings** tab.
3. Enter the code for the events you need, then save the plan.

![PHP Script Settings tab](membershippro-php-script.png "membershippro-php-script")

## Plan Settings

The scripts are stored per plan, and run only for subscriptions to that plan.

- **Subscription Stored Script**: runs after the subscription record is saved to the database, before the payment is stored.
- **Subscription Active Script**: runs when the subscription becomes active, for example after the payment is completed or an administrator approves it.
- **Subscription Expired Script**: runs when the subscription expires.
- **Subscription Update Script**: runs after the subscription is saved from the subscription management screen in the back end.

## Plugin Settings

Open the plugin in **System -> Plugins**:

- **Show On Frontend**: shows the **PHP Script Settings** tab on the front-end add/edit plan form. Default **No**.
- **Profile Update Script**: code that runs when a user updates their profile. It applies to all plans and is set here, not on the plan.

## Writing the Code

- Do not use the opening `<?php` and closing `?>` tags.
- Use the variable `$row` to read the subscription record, for example `$row->first_name`, `$row->last_name`, `$row->email` or `$row->plan_id`. In the profile update script, `$row` is the profile record.
- The code runs inside Joomla, so you can use Joomla and Membership Pro classes.
- If the code throws an exception, an error message is shown to the user and the site continues.
