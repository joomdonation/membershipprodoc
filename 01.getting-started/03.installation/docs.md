---
title: 'Installation & Upgrade'
taxonomy:
    category:
        - docs
---

This page explains how to install Membership Pro, update it to a new version, uninstall it, and move its data to another site. Check the [requirements](/getting-started/requirements) first.

## Installation

When you purchase **Membership Pro** from our site, you receive an email with the **membershippro_unzip_first.zip** file. Extract it. It contains the **Language Packages** folder and the **com_osmembership.zip** file. The latter holds the component, modules, and plugins.

1. Log in to the backend of your site as a super administrator.
2. Go to **System -> Install -> Extensions**.
3. Upload the **com_osmembership.zip** file.
4. Wait for the installation to finish.

After installation, Joomla redirects you to the Membership Pro dashboard, where you can configure the extension.

![Membership Pro dashboard](dashboard.png "Dashboard")

## Check for a New Version

Open **Membership Pro -> Dashboard**. If a new version is available, a notice appears at the top, such as **Update Available: Membership Pro Version 4.8.0. Update Now !**. Update with Joomla Update or manually, as described below.

![Update notification icon](update_notification.png "Update notification")

## Update

Update Membership Pro the same way you install it, with these precautions:

1. Back up your site before you update, so you can restore it if anything goes wrong. We recommend [Akeeba Backup](https://www.akeebabackup.com/products/akeeba-backup.html).
2. Install the new version over the old one. You do not need to uninstall the old version before updating.

>>>>> You can only update from Membership Pro 2.7.0 or later. For an older version, contact support.

### Use Joomla Update

Joomla Update can update Membership Pro whenever a new version is released.

1. Go to [https://joomdonation.com/download-ids.html](https://joomdonation.com/download-ids.html) and get the **Download ID** of your account.
2. Go to **Membership Pro -> Configuration**. On the **General** tab, enter the ID in the **Download ID** option under **Subscription Settings**, then save.

When a new version is released, Joomla shows a notification in the backend and on the Membership Pro dashboard. Follow the link in the notification to update from your site.

Generate a unique **Download ID** for each site. One **Download ID** works for all our products on that site.

### Update Manually

If Joomla Update fails, update manually. Log in to your account at [https://joomdonation.com](https://joomdonation.com), open [My Downloads](https://joomdonation.com/my-downloads.html), and download the latest version. Then follow the installation steps above.

If the update fails, see [Update does not work](/troubleshooting/update-does-not-work).

## Uninstall

1. Log in to the backend of your site as a super administrator.
2. Go to **System -> Manage -> Extensions**.
3. Search for **Membership Pro Package**. It should appear in the results.
4. Select the checkbox next to the item
5. Click **Actions -> Uninstall** button in the toolbar.

![Uninstall](uinstall.png "Uninstall")

>>>>> Uninstalling does not delete the database tables. If you reinstall later, your old data is still there. To remove the data completely, open your site database in phpMyAdmin and drop all tables whose names contain **osmembership**.

## Move Data to a New Site

To move Membership Pro data to another site, copy the database tables with phpMyAdmin or a similar tool.

1. Export all Membership Pro tables (those with **osmembership** in the name) from the old site database and import them into the new site database.
2. Export the Joomla user tables the same way, so subscribers keep their accounts. Use your own table prefix in place of **jos**:
   - **jos_usergroups**
   - **jos_users**
   - **jos_user_keys**
   - **jos_user_notes**
   - **jos_user_profiles**
   - **jos_user_usergroup_map**
   - **jos_viewlevels**
3. If the two sites use different table prefixes, open the exported SQL file in a text editor such as Notepad++ before importing. Replace the old prefix with the new one, then run the import.
### Copy Uploaded Files

Copy these folders from the old site to the same paths on the new site:

- `media/com_osmembership/upload`
- `media/com_osmembership/avatars`
- `media/com_osmembership/documents`
- `media/com_osmembership/scheduledocuments`
- `media/com_osmembership/userfiles`

Some folders may not exist if you have not used the matching features. Copy only the folders that exist on the old site. Plan thumbnail images are stored as files directly in `media/com_osmembership/`, so copy them too if you use plan images.

>>>>> Install the same Membership Pro version on the new site first, before you copy any files.

## Migrate From Another Extension

To move membership data from AEC or Akeeba Subscriptions, see [Migrate From Third Party Extensions](/migrate-from-third-party-extensions).
