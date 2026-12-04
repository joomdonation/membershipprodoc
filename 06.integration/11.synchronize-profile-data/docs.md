---
title: 'Synchronize Profile Data'
media_order: plug_cbmembershippro.zip
taxonomy:
    category:
        - docs
---

Membership Pro can copy the details subscribers enter on the subscription form into their Joomla user profile, or into the profile of a community extension. Use it so members don't have to enter the same data twice, and so your profile pages always show current information.

Supported targets: **Joomla User Profile**, **Joomla User Custom Fields**, **Community Builder**, **JomSocial**, **EasySocial** and **Easy Profile**. Each has its own plugin in the **Membership Pro** plugin group.

## How It Works

1. When an existing user signs up, Membership Pro fills in the form from their profile. If they change a value, the change is saved back to the profile.
2. When a new user signs up, Membership Pro creates the Joomla account and writes the form data to the profile.
3. When subscribers edit their details on the Membership Pro profile page, the changes are saved to the profile.

>>>>> The synchronization is one way. Changes made in the Joomla or third-party profile are not copied back to Membership Pro, except with the two-way Community Builder plugin described below.

## Map Custom Fields to Profile Fields

Synchronization is controlled per custom field:

1. Enable the plugin for your profile extension (see the sections below).
2. Go to **Membership Pro -> Custom Fields** and edit the field you want to synchronize.
3. In the **Field Mapping** section, select the matching profile field. The label depends on the target (see below).
4. Save. Repeat for every field you want to synchronize.

Fields that are not mapped are not synchronized. The **Field Mapping** section only appears when at least one of these plugins is enabled.

>>>>> Only one third-party profile plugin should be enabled at a time. If several are enabled, only the field list of the first one is shown in the **Field Mapping** setting.

## Joomla User Profile

1. Go to **System -> Plugins** and enable **Membership Pro - Userprofile**. The Joomla core plugin **User - Profile** must also be enabled.
2. On each custom field, select the Joomla profile field in **Joomla Profile Field Mappping** (spelling as shown in the admin).

The plugin options are:

- **Update User Profile When Admin Update A Subscription**: if **Yes**, editing a subscription in the backend also updates the user's profile. Default **No**.
- **Update Name Of User**: if **Yes**, the Joomla user's name is set to first name plus last name from the subscription. Default **Yes**.

If **Only Create User Account When Membership Active/Approved** is enabled in the configuration (the account is created only after payment or approval), the profile is written when the subscription becomes active.

## Joomla User Custom Fields

You can also map to fields created in **Users -> Fields**. Use the same plugin (**Membership Pro - Userprofile**) and the same **Joomla Profile Field Mappping** setting: custom user fields appear in the same list.

New subscribers have no account yet, so they are treated as guests. In **Users -> Manage**, click **Options**, open the **Permissions** tab, select the **Public** group and set **Edit Custom Field Value** to **Allowed**. Without this, Joomla refuses to save the values.

## Community Builder

Works only if [Community Builder](https://extensions.joomla.org/extension/community-builder/) is installed.

1. Enable **Membership Pro - CB** in **System -> Plugins**.
2. On each custom field, set **Field Mapping** to the Community Builder field.

The plugin creates or updates the user's Community Builder profile when they subscribe and when they edit their profile. Plugin options:

- **Block User When Membership Expired**: if **Yes**, the user is blocked in Community Builder when the subscription expires and they have no other active plan. Default **No**.
- **Synchronize Data For Pending Subscriptions**: if **Yes**, data is also synchronized for subscriptions paid with offline payment that are still **Pending**. Default **No**.

For two-way synchronization (changes made in Community Builder are written to all the user's subscription records), install the Community Builder plugin [plug_cbmembershippro.zip](plug_cbmembershippro.zip).

## JomSocial

Works only if [JomSocial](https://www.jomsocial.com/) is installed.

1. Enable **Membership Pro - Joomsocial**.
2. On each custom field, set **Field Mapping** to the JomSocial field.

The plugin also adds a **Jomsocial Settings** tab to the plan form. **Assign To Jomsocial Groups** adds subscribers to JomSocial groups when the subscription is active. **Remove From Jomsocial Groups** removes them when it expires.

## EasySocial

Works only if [EasySocial](https://stackideas.com/easysocial) is installed.

1. Enable **Membership Pro - Easysocial**.
2. On each custom field, set **Field Mapping** to the EasySocial field.

The plugin adds an **Easysocial Settings** tab to the plan form with **Assign To Easysocial Groups** and **Remove From Easysocial Groups**, which work like the JomSocial options.

## Easy Profile

Works only if [Easy Profile](https://www.easy-profile.com/) is installed.

1. Enable **Membership Pro - Easy Profile**.
2. On each custom field, set **Field Mapping** to the Easy Profile field.
