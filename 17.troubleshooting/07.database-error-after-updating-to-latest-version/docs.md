---
title: 'Database error after updating to latest version'
---

After updating Membership Pro, you see an SQL error such as an unknown column. Run **Fix Database Schema** to add the missing database changes.

## Symptom

An SQL error appears while using Membership Pro right after an update.

## Cause

Each new version can add tables, fields and indexes. If the update did not finish creating them, the code expects fields the database does not have.

## Fix

1. Log in to the administrator area of your site.
2. Go to **Membership Pro -> Tools -> Fix Database Schema**.

If you cannot open Membership Pro because of the error, run the tool directly. Open this URL while logged in to the administrator area, replacing `https://domain.com/administrator` with your administrator URL:

`https://domain.com/administrator/index.php?option=com_osmembership&task=update.update`

The tool creates missing tables, adds missing fields, default data and indexes, re-registers the update site, and (on multilingual sites) adds the fields needed for your content languages. It does not delete data. You return to the Membership Pro dashboard when it finishes.

See [Tools](/tools) for other maintenance tools.
