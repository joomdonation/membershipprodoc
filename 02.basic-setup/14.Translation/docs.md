---
title: Translation
taxonomy:
    category:
        - docs
media_order: translation.png
---

The Translation page lets you change any Membership Pro text on the frontend or backend, add new language strings and translate the extension into another language, without editing language files by hand.

## Open the Translation Page

Use any of these ways:

1. Go to **Components -> Membership Pro -> Translation**.
2. Open the Membership Pro dashboard and click the **Translation** icon.
3. On any Membership Pro page, click **Translation** in the menu.

![Translation management](translation.png "Translation management")

## Choose What to Edit

Use the two dropdowns at the top right:

- **Select Language**: the language to edit. Only languages installed on your site are listed.
- **--Select Item--**: the language file to edit.

| Item | Contains |
| ---- | -------- |
| **Membership Pro - Frontend** | Texts shown on the site. |
| **Membership Pro - Backend** | Texts shown in the administrator. |
| **Membership Pro - Common** | Texts shared by frontend and backend. |
| **Membership Pro - System** | Texts for menu items and menu item types. |

The table shows each **Key**, the **Original** English text and the **Translation**. A red asterisk marks keys that have no translation yet. Use the search box to find a key or text.

## Change an Existing Text

1. Select the language and the language file.
2. Search for the key or text you want to change.
3. Edit the value in the **Translation** column.
4. Click **Save**, or **Apply** to stay on the page.

>>>>>> Saving writes directly to the extension's language file: `language/<code>/<code>.com_osmembership.ini` for the frontend, and the same file name under `administrator/language/<code>/` for the backend. Updating the extension or a language pack can overwrite your changes, so keep a note of the keys you changed.

## Add a New Language Item

You may need this after installing a plugin that has extra language strings.

1. Select the language and the language file.
2. Click **New Item** in the toolbar. A new row appears at the top of the table.
3. Enter the language key in the first column and its text in the **Translation** column.
4. Click **Save**. Rows with an empty key or text are ignored.

## Translate Into a New Language

If no language package exists for your language, translate the files yourself.

1. Install the Joomla language pack for your language so that it appears in **Select Language**.
2. Select the language and one of the four items above, then translate the values in the **Translation** column.
3. Click **Save**.
4. Repeat for the other items.

## Other Content to Translate

Membership Pro creates its sample data (emails, messages, custom fields) in English. On a non-English site, also translate:

1. **Custom fields**: go to **Membership Pro -> Custom Fields**, edit each field and translate its title and description.
2. **Emails & messages**: go to **Membership Pro -> Emails & Messages** and translate every message.

On a multilingual site, plans, categories and countries have a **Translation** tab for each language.
