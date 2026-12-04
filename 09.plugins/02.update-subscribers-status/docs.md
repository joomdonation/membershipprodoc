---
title: 'Update Subscribers Status'
taxonomy:
    category:
        - docs
media_order: 'system-update-status-plugin.png,curl.png'
published: true
---

This plugin changes subscriptions from **Active** to **Expired** after their **Subscription End Date** has passed (plus the grace period, if you set one in the configuration). It also triggers the expiration events, so other plugins (for example [Subscription Control](/plugins/subscription-control)) can act on the expired subscription.

Membership Pro enables the plugin during installation. Lifetime plans are never expired.

>>>>> Instead of this plugin, you can use the [Update Subscriptions Status](/scheduled-tasks/update-subscriptions-status) scheduled task. If you use the scheduled task, disable this plugin so the work is not done twice.

## Settings

Go to **System -> Plugins**, find **System - Membership Pro Update Subscribers Status** and open it.

- **Cache Time (Hours)**: the minimum number of hours between two runs of the plugin. Default **1**. The plugin runs at the end of a page request, only when this time has passed since the last run.
- **Secret Code (Empty Unless Using Cronjob)**: leave empty to let visitors' requests trigger the plugin. Enter a secret string to run the plugin only from a cron job (see below).
- **Last Run Time**: a hidden field where the plugin stores when it last ran.

![Update Subscribers Status plugin settings](system-update-status-plugin.png "system-update-status-plugin")

Each run processes up to 100 subscriptions. If more are due, the rest are processed on the next run.

## Use a Cron Job

By default, the plugin runs when someone visits the site (search engine bots count). If your site has little traffic, subscriptions may expire late. To avoid this, trigger the plugin from a cron job on your hosting account.

1. Edit the plugin and enter a secret string in **Secret Code (Empty Unless Using Cronjob)**. Save.
2. Create a cron job that requests this URL with `curl`, so the parameter is passed in the request:

   `https://domain.com/index.php?secret_code=SECRETCODE`

   Replace `https://domain.com/` with your site URL and `SECRETCODE` with your secret string.

![Cron job using curl](curl.png "curl")

When a secret code is set, the plugin ignores **Cache Time (Hours)** and normal visits. It runs only for requests that include the correct `secret_code`. Keep the URL private. Run the cron job as often as you need, for example every hour.
