---
title: 'Import Subscribers'
taxonomy:
    category:
        - docs
---

Use **Import Subscribers** to load existing members into Membership Pro from a spreadsheet. This is how you migrate from another membership extension or system. Each row of the file becomes one subscription record.

## Prepare the File

1. Go to **Membership Pro -> Subscriptions -> Import Template** to download a sample file. It has one column for each field of your site, so it matches your setup. The file formats accepted are CSV, XLS, and XLSX.
2. Replace the sample row with your data, one subscription per row. Do not rename the column headings.
3. Save the file.

The columns are: `plan`, `username`, `password`, your profile fields (for example `first_name`, `last_name`, `email`), `created_date`, `payment_date`, `from_date`, `to_date`, `published`, `amount`, `tax_amount`, `discount_amount`, `gross_amount`, `payment_method`, `transaction_id`, and `membership_id`. You can delete columns you do not need.

### Rules for the Data

- **plan** and **email** are required. Rows without a valid email address, or with a plan which does not exist, are skipped. For **plan**, enter the plan title or the plan ID.
- **Dates** (`created_date`, `payment_date`, `from_date`, `to_date`): use the format **YYYY-MM-DD**, for example `2026-12-31`. If you enter only a date, the start and created dates get the time 00:00:00, and the end and payment dates get 23:59:59.
- **published** is the status: `0` Pending, `1` Active, `2` Expired, `3` Cancelled-Refund Pending, `4` Cancelled-Refunded. If you leave the `published` column out, the subscriptions are imported as Active with the payment date set to now.
- If `from_date` and `to_date` are empty, Membership Pro calculates them from the plan. If the amount columns are empty, it calculates the fees from the plan.
- A **Checkboxes** field (or a multi-select **List**) takes the selected options separated by commas.
- Add an `id` column with the ID of an existing subscription to update that record instead of creating a new one.

### Users and Accounts

For each row, Membership Pro looks for the Joomla user in this order: the `user_id` column, then a user with the same username or email address, then a user with the same email.

- If it finds a user, the subscription is attached to that account.
- If it finds none and the row has a **username**, it creates a new Joomla account (enabled, in the default new user group) with the **password** from the file. If the password is empty, a random one is generated. Joomla's password rules apply.
- If the row has no username and **Use Email As Username** and **Registration Integration** are both **Yes**, the email address is used as the username.
- If there is no username and no existing user, the subscription is created without a Joomla account.

>>>>> When Joomla creates an account, the **User - Joomla!** plugin can email the new user. To avoid this during an import, go to **System -> Plugins**, edit **User - Joomla!**, and set **Notification Mail to User** to **No**. Set it back to **Yes** when the import is done.

## Run the Import

1. Go to **Membership Pro -> Subscriptions -> Import**.
2. Click **Choose File** next to **Subscribers File** and select your file.
3. Click **Save** in the toolbar.

When the import finishes, you see how many subscribers were imported. Rows which could not be imported show a warning. Problems with plan or email are also written to the log file `membershippro_subscriptions_import.php` in your site's log folder.

For a CSV file, the column separator is set by **CSV Delimiter** in **Membership Pro -> Configuration** (**General** tab, **Other Settings**).

## What the Import Does and Does Not Do

- Imported **Active** subscriptions run the same plugins as a normal activation, so users get the Joomla groups of their plan.
- No confirmation or notification emails are sent to the subscribers or administrators.
- An **Active** row with a `to_date` in the past will be marked **Expired** soon after the import, when the status is next updated. See [Update Subscriptions Status](/scheduled-tasks/update-subscriptions-status).
