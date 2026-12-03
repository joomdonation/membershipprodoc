---
title: 'Update Does Not Work'
---

Joomla cannot download the Membership Pro update and shows an error.

## Symptom

Updating from **System -> Update -> Extensions** fails with a message like this:

> Failed to download package. Download it and install manually from https://www.joomdonation.com/index.php?option=com_dms&task=download_update_package&document_id=97.

## Cause

The download server refuses the request. The usual reasons are an expired subscription, a missing **Download ID**, or a **Download ID** already used on another site.

## Fix

1. **Check your subscription.** Your subscription is valid for one year from purchase. If it has expired, renew it.
2. **Check the Download ID.** Go to **Membership Pro -> Configuration**. On the **General** tab, the **Download ID** option under **Subscription Settings** must contain your ID. See [Use Joomla Update](/getting-started/installation#use-joomla-update).
3. **Generate a new Download ID.** If the ID is already configured, it may have been used on another site (for example a development copy). Log in to your account at [joomdonation.com](https://joomdonation.com/download-ids.html), generate a new **Download ID** for this site, and enter it in the configuration.
4. **Update manually.** Download the package from your account and install it over the existing version. See [Update Manually](/getting-started/installation#update-manually).

If the update stops with a file deletion error instead, see [Fix Error Deleting Inaccessible File](/troubleshooting/fix-error-deleting-inaccessible-file).
