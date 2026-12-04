---
title: Tools
taxonomy:
    category:
        - docs
---

Membership Pro includes maintenance tools for fixing data, converting database fields and running bulk actions. Some tools are in the **Membership Pro -> Tools** menu. Others have no menu item: you run them by opening a URL while you are logged in to the administrator area.

>>>>>> Many tools change or delete data in bulk and cannot be undone. **Back up your database (and, for file tools, your files) before you run any tool.** Tools marked **Destructive** below delete or overwrite data.

## How to Run a Tool

Tools without a menu item use this URL pattern. Replace `https://domain.com/administrator` with the administrator URL of your site:

`https://domain.com/administrator/index.php?option=com_osmembership&task=tool.<tool_name>`

Some tools take extra parameters, for example `&plan_id=3`. Most tools show a short message such as **Done** when they finish. Tools that process many records in batches reload the page by themselves until all records are processed. Wait until you see the completion message.

## Tools Menu

The **Membership Pro -> Tools** menu contains these items.

| Menu item | What it does |
|---|---|
| **Emails Log** | Lists the emails sent by Membership Pro. See [Use Email Logs](/troubleshooting/use-email-logs). |
| **Legacy Emails & Messages** | Old email message editor kept for backward compatibility. Use **Setup -> Emails & Messages** instead. |
| **Checkin Logs** | Lists the check-ins recorded for members. |
| **Download Logs** | Lists file downloads made by subscribers. |
| **Downloads Statistic** | Shows download statistics. |
| **Purge Urls** | Clears the cached URLs. See [Purge URLs](#purge-urls). |
| **Fix Database Schema** | Brings the database up to date. See [Fix Database Schema](#fix-database-schema). |
| **Share Translation** | Emails your installed non-English language files to the Membership Pro developer so they can be shared with other users. |
| **Build EU Tax Rules** | Creates tax rules for EU countries. See [Build EU Tax Rules](#build-eu-tax-rules). |
| **Download MPDF Fonts** | Downloads the fonts needed by the mPDF plugin. See [Fix PDF Fonts](/troubleshooting/pdf-fonts). |
| **Download ID** | Manages download IDs. |

## Database and Setup Tools

### Fix Database Schema

Menu: **Membership Pro -> Tools -> Fix Database Schema**.

Use it after a failed update, or after importing data from a site that runs an older version. It creates missing tables, adds missing fields, default data and indexes, and updates the multilingual fields on multilingual sites. It does not delete data.

If you cannot open Membership Pro because of an SQL error, run it by URL: `https://domain.com/administrator/index.php?option=com_osmembership&task=update.update`. See [Database error after updating](/troubleshooting/database-error-after-updating-to-latest-version).

### Purge URLs

Menu: **Membership Pro -> Tools -> Purge Urls**. URL: `task=tool.reset_urls`.

Membership Pro caches its search-friendly URLs in the `#__osmembership_sefurls` table. The cache can point to old resources, for example after you move data from another site, or delete a plan and create a new one with the same title or alias. This tool empties the cache table, and Membership Pro rebuilds the URLs when needed. It is safe to run.

### Build EU Tax Rules

Menu: **Membership Pro -> Tools -> Build EU Tax Rules**.

Creates a tax rule for every EU country, using that country's standard VAT rate, plus a rule with VIES validation for your default country.

>>>>>> **Destructive.** This deletes **all existing tax rules** before creating the EU rules. Membership Pro asks you to confirm. See [Tax Rules](/basic-setup/tax-rules).

### Support More Decimal Places

URL: `task=tool.alter_price_fields`.

By default, prices and tax rates keep two decimal places. This tool changes the database fields to hold up to 8 decimal places. It applies to the plan **Price**, **Trial Amount** and **Setup Fee**, renew option prices, upgrade option prices, tax rates and renewal discounts. Run it once, before you enter prices that need more decimals.

### Fix "Row size too large" Error

URLs: `task=tool.fix_row_size` and `task=tool.fix_row_size2`.

A multilingual site with many languages needs many extra database fields, which can cause the MySQL error **Row size too large (> 8126)**. Run the tools in this order, and stop as soon as the error is gone:

1. `task=tool.fix_row_size` changes the main tables to the `DYNAMIC` row format.
2. `task=tool.fix_row_size2` changes the language fields of your installed content languages to the `TEXT` type, which uses less row space.

### Convert Tables to utf8mb4

URL: `task=tool.convert_to_utf8mb4`.

Converts the main Membership Pro tables (plans, categories, messages, custom fields, subscriptions, field values, mass mail templates and emails) to the `utf8mb4` character set. Use it if emoji or some special characters cannot be saved.

### Update Countries and States

URL: `task=tool.update_countries_states_database`. Requires a super user.

Loads the latest country and state list included with Membership Pro and lengthens the state code fields.

>>>>>> **Destructive.** Existing countries and states are replaced by the bundled list. Changes you made in **Setup -> Countries** and **Setup -> States** may be lost.

### Sort Countries by Name

URL: `task=tool.order_countries_by_name`.

Resets the ordering of the countries so they are listed alphabetically by name. It overwrites any custom order.

## Subscription Data Tools

### Make a Custom Field Searchable and Sortable

URL: `task=tool.make_field_search_sort_able&field_id=100`.

By default, you can search and sort subscriptions only by core fields such as first name, last name and email. This tool adds a column for a custom field to the subscriptions table, copies the existing values into it, and marks the field as **searchable**. Replace `100` with the ID of the custom field (see **Setup -> Custom Fields**).

### Update State Data to State 2 Code

URL: `task=tool.fix_state_2code_data`.

Membership Pro stores each subscription's state as a 2-character code. If you imported subscriptions with full state names (for example from a CSV file), this tool converts them to the 2-character code, using the subscription's country.

### Update Recurring Payment Amount

URL: `task=tool.update_recurring_payment_amounts&plan_id=[ID_OF_PLAN]&regular_amount=[AMOUNT]`.

When you change the price of a recurring plan, only new subscriptions use the new price. If you also update existing subscriptions at your payment gateway, use this tool so the emails and records in Membership Pro show the new amount for the next payment. It works for plans with **Recurring Subscription** enabled.

1. Update the existing subscriptions at your payment gateway.
2. Run the URL, replacing `[ID_OF_PLAN]` with the plan ID and `[AMOUNT]` with the amount of each recurring payment.

Optional parameters: `regular_discount_amount`, `regular_tax_amount`, `payment_processing_fee` and `regular_gross_amount`. If you omit `regular_gross_amount`, it is calculated as `regular_amount - regular_discount_amount + regular_tax_amount + payment_processing_fee`.

>>>>>> The tool writes the values to **every** subscription record of the plan. It does not change the amount charged by the payment gateway.

### Import Joomla Users to a Plan

URL: `task=tool.add_joomla_users_to_plan&plan_id=[PLAN_ID]&user_group_ids=[GROUP_IDS]`.

Creates a subscription to the plan for every Joomla user in the given user groups who does not have one yet. Use a comma-separated list for several groups. For example, `plan_id=3&user_group_ids=8` adds the users of the group with ID 8 to the plan with ID 3. The first name and last name are taken from the user's Joomla name, and the email from the user's account. It uses the normal subscription process, so emails and plugins run for each new subscription.

### Trigger Plugin Events for Existing Subscriptions

When you install or set up an integration plugin (for example **Joomla Groups**, **Mailchimp** or **AcyMailing**) after subscribers already exist, use these tools so the plugin processes the existing subscriptions. They apply to all subscriptions, or to one plan if you add `&plan_id=[ID]`. Add `&plugin=[plugin_name]` (for example `joomlagroups`) to run a single plugin only; otherwise all enabled **Membership Pro** plugins run.

| Tool | Subscriptions processed | Event |
|---|---|---|
| `task=tool.trigger_active_event` | Active | **onMembershipActive**. Processes 100 subscriptions at a time and reloads until all are done. |
| `task=tool.trigger_active_event_for_joomlagroups` | Active | Same event, for the **Joomla Groups** plugin only. |
| `task=tool.trigger_expired_event` | Expired | **onMembershipExpire** |
| `task=tool.trigger_store_event` | All | **onAfterStoreSubscription** |

>>>>>> The plugins act on every processed subscription. For example, emails or list subscriptions may be sent again. Use the `plugin` parameter to limit the effect.

### Update Payment Made for Recurring Subscriptions

URL: `task=tool.update_payment_made_for_recurring_subscriptions`.

Sets the payment-made flag to 1 on recurring subscription records that have a subscription ID but the flag at 0 (for example after an import), so renewals are processed correctly.

### Generate Missing Subscription Codes

URL: `task=tool.generate_subscription_codes`.

Creates a unique subscription code for each subscription record that has none.

## Invoice and Membership ID Tools

### Generate Membership IDs

URL: `task=tool.generate_membership_id`.

If you enable membership IDs (**Generate Membership ID** in **Configuration -> General -> Subscription Settings**) after subscribers already exist, use this tool to give IDs to existing subscribers. It numbers every user who has a paid (or offline) subscription, starting at **Membership ID start number** (1000 if empty).

>>>>>> **Destructive.** It overwrites the membership ID of every existing subscriber, including IDs already issued. If members already use their IDs, do not run it. Afterwards, run `task=tool.generate_formatted_membership_id` to refresh the formatted IDs (with prefix).

### Generate Invoice Numbers

If you enabled invoices after subscriptions already existed:

- `task=tool.generate_missing_invoice_number` assigns invoice numbers to paid subscriptions (and offline subscriptions) that have none and need an invoice.
- `task=tool.generate_formatted_invoice_number` rebuilds the formatted invoice number of every subscription that has an invoice number, using the current invoice number format. Use it after you change the format.

## Reminder Tools

### Send Up to 6 Reminder Emails

By default, a plan can send 3 reminder emails. These tools add the database fields for extra reminders:

1. Open one of these URLs, depending on how many reminders you need:
   - 4 reminders: `task=tool.add_fourth_reminder_fields`
   - 5 reminders: `task=tool.add_fifth_reminder_fields`
   - 6 reminders: `task=tool.add_sixth_reminder_fields`
2. Edit the plan. The extra reminder options now appear in the plan's reminder settings. See [Setup Reminder](/basic-setup/setup-reminder).
3. Go to **Membership Pro -> Setup -> Emails & Messages** and enter the subject and body of each extra reminder. The items are named **Fourth Reminder Email Subject** and **Fourth Reminder Email Body**, and the same for fifth and sixth.

SMS reminders have equivalent tools (`add_sms_reminder_messages_to_plan`, `add_fourth_sms_reminder_fields`, `add_fifth_sms_reminder_fields`, `add_sixth_sms_reminder_fields`, `add_six_send_sms_reminder_fields`). See [SMS Reminders](/basic-setup/sms-reminders).

### Re-enable Reminders

URL: `task=tool.enable_reminders`.

Resets the first, second and third reminder flags to "not sent" for subscriptions that have not actually had that reminder sent, so they can be sent again.

## Cleanup Tools

These tools free disk space or delete records.

### Delete PDF Invoices

URL: `task=tool.remove_pdf_invoices`.

Deletes all PDF files in `media/com_osmembership/invoices`. The PDFs are generated again when needed, so this is safe. The page shows how many files were deleted.

### Delete PDF Member Cards

URL: `task=tool.remove_pdf_member_cards`.

Deletes all PDF files in `media/com_osmembership/membercards`. They are generated again when needed.

>>>>> You can delete these files automatically with the scheduled tasks [Delete Old Invoices](/scheduled-tasks/delete-old-invoices) and [Delete Old Member Cards](/scheduled-tasks/delete-old-member-cards).

### Delete Orphan Files

URL: `task=tool.delete_orphan_files`.

A **File** custom field uploads files to `media/com_osmembership/upload`. If a visitor uploads a file and abandons the subscription, the file stays. This tool deletes the files that do not belong to any paid or offline subscription.

>>>>>> **Destructive.** Deleted files cannot be recovered. See also the [Delete Orphan Files](/scheduled-tasks/delete-orphan-files) scheduled task.

### Delete Unpaid Online Subscriptions

URL: `task=tool.remove_ignore_payment_subscriptions`.

Deletes subscription records that are still unpaid (**Pending**, status 0), were not paid with an offline payment method, and are at least 10 days old.

>>>>>> **Destructive.** The page shows how many records were deleted. See also the [Delete Incomplete Payment Subscriptions](/scheduled-tasks/delete-incomplete-payment-subscriptions) scheduled task.

### Delete Subscriptions Without User Account

URL: `task=tool.remove_subscriptions_without_user_account`.

Deletes subscription records linked to a Joomla user ID that no longer exists in the Joomla users table.

>>>>>> **Destructive.** Deleted records cannot be recovered.

### Delete All Subscriptions

URL: `task=tool.delete_all_subscriptions`. Requires a super user.

Empties the subscriptions table and the custom field values of all subscribers. Use it to clear test data before you go live.

>>>>>> **Destructive and cannot be undone.** It deletes **every** subscription and subscriber record on the site, including real ones. It does not delete Joomla user accounts, plans or invoice files. Back up the database first and only run it on a site you are about to launch.

## Other Tools

Some other tools exist for one-off data repairs and are normally run only on the request of support, for example `fix_profile_id_data`, `fix_profile_id_for_user`, `reset_profile_id_data`, `fix_subscription_data`, `generate_subscription_ids_for_offline_payments`, `download_mpdf_font_full`, `remove_unused_language_fields`, `drop_unnecessary_multilingual_fields` and `drop_all_multilingual_fields`. Do not run them unless you know what they do. The multilingual `drop_*` tools delete data.
