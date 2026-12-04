---
title: 'Migrate from AEC to Membership Pro'
published: true
media_order: 'com_aec2membershippro.zip,os_osm_paypal.zip,plug_system_aec2osmembership.zip'
---

Use the AEC migrator to copy your categories, plans and subscriptions from **AEC** (Account Expiration Control) into Membership Pro. AEC is no longer developed or supported, so this migrator is the way to move your existing members to Membership Pro.

The migrator copies the following data:

1. Categories
2. Plans
3. Subscriptions

If you use recurring subscriptions in **AEC**, they keep working in Membership Pro. When PayPal sends a recurring payment notification to AEC, the AEC routing plugin (step 4) passes it to Membership Pro, which extends the related recurring subscription.

>>>>>> The migrator can clear your existing Membership Pro data. Back up your site before you start. Read step 2 before you click any button.

## Migration Steps

1. Go to **Extensions -> Manager**, and install the component **com_aec2membershippro.zip**. You can download it here: [com_aec2membershippro.zip](com_aec2membershippro.zip)
2. Go to **Components -> AEC to Membership Pro** and run the migration:
    - To start from scratch, click **CLEAR EXISTING DATA**. This deletes all categories, plans and subscriptions in Membership Pro. Only use this button if you want to reset the data and run the migration again.
    - Click **Start The Migration**. The migrator copies categories first, then plans, then subscriptions. Wait until the process completes.
3. Go to **Membership Pro** and check the categories, plans and subscriptions. Make sure they are correct.
4. If your AEC setup has recurring subscriptions, install and publish the routing plugin:
    - Go to **Extensions -> Manager**, install the system plugin **plug_system_aec2osmembership.zip**, and publish it. You can download it here: [plug_system_aec2osmembership.zip](plug_system_aec2osmembership.zip)
    - This plugin is named **AEC To OS Membership routing**. It catches AEC PayPal IPN messages and sends them to Membership Pro.

Once the migration is complete and checked, you can disable the AEC extension on your Joomla site.
