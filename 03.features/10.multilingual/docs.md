---
title: Multilingual
taxonomy:
    category:
        - docs
media_order: 'membershippro-translation.png,translate-category.png,translate-field.png,translate-message-item.png,translate-plan.png'
---

Membership Pro supports multilingual sites. Unlike Joomla articles, where you create one record per language, you create each plan, category or field once and add its translations on a **Translation** tab in the same record.

## Before You Start

Set up Joomla multilingual support first: install the content languages, add them in **System -> Content Languages**, and enable the **System - Language Filter** plugin.

The **Translation** tab only appears on Membership Pro edit forms when the Language Filter plugin is enabled and at least one content language exists. The tab has one sub-tab for each language. Translate into every language except your default language, whose text is the main form.

## Translate Language Items

The labels, buttons and messages built into Membership Pro come from language files. To change or translate them, go to **Membership Pro -> Translation**. Choose the language, find the item and enter your translation. See [Translation](/basic-setup/Translation) for the details.

![Language items translation](membershippro-translation.png "Language items translation")

## Translate Categories

Edit a category (**Membership Pro -> Categories**) and open the **Translation** tab. You can translate the **Title**, **Alias** and **Description**.

![Translate categories](translate-category.png "Translate categories")

## Translate Plans

Edit a plan (**Membership Pro -> Subscription Plans**) and open the **Translation** tab. You can translate the title, alias, short description, description, page title and heading, meta keywords and description, the subscription form message, and the subject and body of the user and admin notification emails for this plan.

![Translate plans](translate-plan.png "Translate plans")

## Translate Custom Fields

Edit a custom field (**Membership Pro -> Custom Fields**) and open the **Translation** tab. You can translate the **Title**, **Place Holder**, **Prompt Text**, **Description** and **Values**.

For fields with options (**List**, **Radio**, **Checkboxes**), translate **Values** as one option per line, in the same order as the default language. Keep the number of lines the same.

![Translate custom fields](translate-field.png "Translate custom fields")

## Translate Emails & Messages

Go to **Membership Pro -> Emails & Messages** and open each message. On the **Translation** tab, translate it into each language. See [Emails & Messages](/basic-setup/emails-messages).

![Translate Emails & Messages](translate-message-item.png "Translate Emails & Messages")

## Other Translatable Items

- **Countries**: edit a country in **Membership Pro -> Countries** and use its **Translation** tab.
- **Invoice**: in **Membership Pro -> Configuration**, the **Invoice Translation** tab holds the invoice format for each language.

>>>>>> On a multilingual site, an SQL error can occur if the database tables are missing the columns used for translations. If this happens, run **Tools -> Fix Database Schema** (see [Tools](/tools)).
