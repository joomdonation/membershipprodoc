---
title: 'Migrate from Akeeba Subscription to Membership Pro'
media_order: 'os_osm_paypal.zip,com_aks2membershippro.zip,plug_system_osmembershipakeeba.zip'
published: true
---

Use the Akeeba Subscription migrator to copy your level groups, levels and subscriptions from **Akeeba Subscriptions** into Membership Pro. Akeeba Subscriptions is now a developer product only and is no longer supported for end users, so this migrator is the way to move your existing members to Membership Pro.

The migrator copies the following data:

1. Level groups, as Membership Pro categories
2. Subscription levels, as Membership Pro subscription plans
3. Subscriptions

If you use recurring subscriptions in **Akeeba Subscriptions**, they keep working in Membership Pro. When PayPal sends a recurring payment notification to Akeeba Subscriptions, the Akeeba routing plugin (step 4) passes it to Membership Pro, which extends the related recurring subscription.

>>>>>> The migrator can clear your existing Membership Pro data, including coupons. Back up your site before you start. Read step 2 before you click any button.

## Migration Steps

1. Go to **Extensions -> Manager**, and install the component **com_aks2membershippro.zip**. You can download it here: [com_aks2membershippro.zip](com_aks2membershippro.zip)
2. Go to **Components -> Akeeba Subscription to Membership Pro** and run the migration:
    - To start from scratch, click **CLEAR EXISTING DATA**. This deletes all categories, plans, coupons and subscriptions in Membership Pro. Only use this button if you want to reset the data and run the migration again.
    - Click **Start The Migration**. The migrator copies categories first, then plans, then subscriptions. Wait until the process completes.
3. Go to **Membership Pro** and check the categories, plans and subscriptions. Make sure they are correct.
4. If your Akeeba Subscriptions setup has recurring subscriptions, install and publish the routing plugin:
    - Go to **Extensions -> Manager**, install the system plugin **plug_system_osmembershipakeeba.zip**, and publish it. You can download it here: [plug_system_osmembershipakeeba.zip](plug_system_osmembershipakeeba.zip)
    - This plugin is named **OS Membership AkeebaSubscription**. It catches Akeeba Subscriptions PayPal notifications and sends them to Membership Pro.

Coupons are not migrated. Create your coupons again in Membership Pro if you need them. See [Coupons](/basic-setup/coupons).

Once the migration is complete and checked, you can disable the Akeeba Subscriptions extension on your Joomla site.
