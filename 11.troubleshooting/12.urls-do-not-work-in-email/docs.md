---
title: 'URLs do not work in email'
media_order: tiny-mce-parameters.png
---

A link you typed into an email message does not work when subscribers receive the email.

## Symptom

Links in emails sent by Membership Pro are broken because they have no domain name.

## Cause

When you save the message, your editor converts an **absolute URL** (`https://domain.com/page`) to a **relative URL** (`/page`). Email programs cannot resolve a relative URL.

## Fix

1. Go to **System -> Plugins** and open the editor plugin you use, for example **Editor - TinyMCE**.
2. Set the **URLs** option to **Absolute** (the default is **Relative**) and save.
3. Edit the email message in **Membership Pro -> Setup -> Emails & Messages**, retype the links, and save it again.

![Tiny MCE parameters](tiny-mce-parameters.png "TinyMCE URLs option set to Absolute")

Other editors, such as JCE, have a similar option.

>>>>> The screenshot shows the TinyMCE plugin. Its layout may differ in your Joomla version.
