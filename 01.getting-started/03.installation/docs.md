---
title: 'Installation & Upgrade'
taxonomy:
    category:
        - docs
media_order: 'dashboard.png, uinstall.png, update_notification.png, membershippro-translation-cs-CZ.zip, membershippro-translation-de-AT.zip, membershippro-translation-de-CH.zip, membershippro-translation-de-DE.zip, membershippro-translation-es-ES.zip, membershippro-translation-fr-FR.zip, membershippro-translation-it-IT.zip, membershippro-translation-nl-NL.zip, membershippro-translation-pl-PL.zip, membershippro-messages-cs-CZ.zip, membershippro-messages-de-AT.zip, membershippro-messages-de-CH.zip, membershippro-messages-de-DE.zip, membershippro-messages-es-ES.zip, membershippro-messages-fr-FR.zip, membershippro-messages-it-IT.zip, membershippro-messages-nl-NL.zip, membershippro-messages-pl-PL.zip'
---

This page explains how to install Membership Pro, update it to a new version, uninstall it, and move its data to another site. Check the [requirements](/getting-started/requirements) first.

## Installation

When you purchase **Membership Pro** from our site, you receive an email with the **membershippro_unzip_first.zip** file. Extract it. It contains the **Language Packages** folder and the **com_osmembership.zip** file. The latter holds the component, modules, and plugins. The language packages are also available for download in [Install a Language Package](#install-a-language-package).

1. Log in to the backend of your site as a super administrator.
2. Go to **System -> Install -> Extensions**.
3. Upload the **com_osmembership.zip** file.
4. Wait for the installation to finish.

After installation, Joomla redirects you to the Membership Pro dashboard, where you can configure the extension.

![Membership Pro dashboard](dashboard.png "Dashboard")

## Install a Language Package

Membership Pro ships in English. For another language, install the language package, and optionally the messages package. They are two separate downloads, and you can install either one without the other.

| Package | What it translates |
| ------- | ------------------ |
| **Translation** | Labels and texts of the component, its plugins and its modules, on the frontend and in the backend. |
| **Messages** | The default emails and messages: subscription emails, thank-you messages, reminders and similar texts, stored in **Membership Pro -> Setup -> Emails & Messages**. |

### Download

Each package works only for the language it is named after. If a newer Membership Pro version adds texts the package does not have yet, those texts show in English.

| Language | Translation package | Messages package |
| -------- | ------------------- | ---------------- |
| Czech (`cs-CZ`) | [membershippro-translation-cs-CZ.zip](membershippro-translation-cs-CZ.zip) | [membershippro-messages-cs-CZ.zip](membershippro-messages-cs-CZ.zip) |
| German (Austria) (`de-AT`) | [membershippro-translation-de-AT.zip](membershippro-translation-de-AT.zip) | [membershippro-messages-de-AT.zip](membershippro-messages-de-AT.zip) |
| German (Switzerland) (`de-CH`) | [membershippro-translation-de-CH.zip](membershippro-translation-de-CH.zip) | [membershippro-messages-de-CH.zip](membershippro-messages-de-CH.zip) |
| German (Germany) (`de-DE`) | [membershippro-translation-de-DE.zip](membershippro-translation-de-DE.zip) | [membershippro-messages-de-DE.zip](membershippro-messages-de-DE.zip) |
| Spanish (`es-ES`) | [membershippro-translation-es-ES.zip](membershippro-translation-es-ES.zip) | [membershippro-messages-es-ES.zip](membershippro-messages-es-ES.zip) |
| French (`fr-FR`) | [membershippro-translation-fr-FR.zip](membershippro-translation-fr-FR.zip) | [membershippro-messages-fr-FR.zip](membershippro-messages-fr-FR.zip) |
| Italian (`it-IT`) | [membershippro-translation-it-IT.zip](membershippro-translation-it-IT.zip) | [membershippro-messages-it-IT.zip](membershippro-messages-it-IT.zip) |
| Dutch (`nl-NL`) | [membershippro-translation-nl-NL.zip](membershippro-translation-nl-NL.zip) | [membershippro-messages-nl-NL.zip](membershippro-messages-nl-NL.zip) |
| Polish (`pl-PL`) | [membershippro-translation-pl-PL.zip](membershippro-translation-pl-PL.zip) | [membershippro-messages-pl-PL.zip](membershippro-messages-pl-PL.zip) |

>>>>> Your language is not listed? You can translate the texts yourself, see [Translation](/basic-setup/Translation).

### Install the Translation Package

1. Install the Joomla language pack for the same language first, in **System -> Install -> Languages**. The Membership Pro texts only show for languages that exist on your site.
2. Download the translation package for your language from the table above. Do not unzip it.
3. Go to **System -> Install -> Extensions** and upload the zip file.
4. Wait for the installation to finish. The language files are copied to `administrator/language/<code>` and `language/<code>`.

You can edit the installed texts later in **Membership Pro -> Translation**.

<p style="color:red"><strong>WARNING: Installing a translation package overwrites the Membership Pro language files of that language. Any text you changed in Membership Pro -> Translation or in the language files is lost. Note your changes first and apply them again after the installation.</strong></p>

### Install the Messages Package

The messages package replaces the email and message texts stored in your database.

1. Install Membership Pro first. The package refuses to install if it cannot find the Membership Pro tables.
2. Download the messages package for your language from the table above. Do not unzip it.
3. Go to **System -> Install -> Extensions** and upload the zip file.
4. Read the messages Joomla shows after the installation. They give the name of the backup table (see below) and list the messages you must edit.
5. Go to **Membership Pro -> Setup -> Emails & Messages**. Enter your own bank account details in the offline payment messages, otherwise customers receive the sample bank details from the package. These messages are:
   - `user_email_body_offline`
   - `thanks_message_offline`
   - `user_renew_email_body_offline`
   - `renew_thanks_message_offline`
   - `offline_payment_reminder_email_body`

How the package works:

- **It overwrites your messages.** Every message that the package contains is replaced with the translated text, including messages you edited. Messages that the package does not contain, and messages it leaves empty, keep their current values.
- **It makes a backup first.** Before it changes anything, it copies the messages table to a new table named `<prefix>osmembership_messages_bak_<language>_<date and time>`. Keep that name, because it is needed to restore your old messages. If the backup fails, nothing is changed.
- **It follows your language setup.** On a single-language site, or when the package language is the site's default language, the package replaces the main messages. On a multilingual site, it stores the translated messages for that language only, so install it once per language. The language must be published in **System -> Content Languages**, or the installation stops with a message.
- **Uninstalling does not restore anything.** Removing the package leaves the translated messages and the backup tables in place.

<p style="color:red"><strong>WARNING: The messages package overwrites the emails and messages stored in your database, including any you edited. Install it before you customize your emails. A backup table is created, but restoring it needs help from our support team.</strong></p>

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
