---
title: 'Manage Subscriptions'
media_order: subscriptions.png
taxonomy:
    category:
        - docs
---

Use the Subscriptions screen in the administrator area to see every subscription record, change its status, contact subscribers, and export data. Open it in either of these ways.

1. Go to **Components -> Membership Pro -> Subscriptions**.
2. From any Membership Pro page, open **Subscriptions -> Subscriptions** in the menu.
![Subscriptions Management](subscriptions.png)

Each row is one subscription record. A subscriber who renews or upgrades gets a new record each time, so the same person can appear several times. To see one row per person, use [Manage Subscribers](/subscriptions-management/manage-subscribers) or the [Report](/subscriptions-management/report).

## Toolbar

- **New**, **Edit**, **Delete**, **Publish**, and **Unpublish** manage individual records. See [Add New Subscription](/subscriptions-management/add-new-subscription) and the status table below.
- **Actions** contains operations on the selected records: **Renew Subscription**, **Request Payment**, **Resend Email**, **Enable Reminders**, **Disable Reminders**, **Batch Subscriptions**, and **Mass Mail**. **Batch SMS** also appears when the **System - Membership Pro** plugin is enabled. Select at least one record first.
- **Export** creates **Export Excel**, **Export PDF**, and (when the invoice feature is enabled) **Export Invoices**. See [Export Subscriptions](/subscriptions-management/export-subscriptions).
- **Options** opens the component configuration. It only appears if you have permission to change it.

## Search and Filter

- **Search** looks in first name, last name, organization, email, subscription ID, membership ID, transaction ID, invoice number, username and name, plus any custom field marked as searchable.
- **Select Category** and **Select Plan** limit the list to one plan category or plan. If you choose a category, the plan list only shows plans from it.
- The **Type** filter (default **All Subscriptions**) shows only **New Subscriptions**, **Subscription Renewal**, or **Subscription Upgrade** records.
- The **Status** filter shows only one status (see the table below).
- **Duration** is a quick filter on the created date: today, yesterday, this week, last week, last 7 days, this month, last month, last 30 days, this year, or last year.
- Choose **Created Date**, **Start Date**, or **End Date**, then enter a **From** and/or **To** date and time to filter by a date range.
- Custom fields marked as **Filterable** add their own drop-down filters.

Group members are not listed here. They are managed with their group, see [Group Membership](/features/group-membership).

>>>>> If you are not a Super User, you only see plans whose **Subscriptions Manage User** setting is empty or set to your user.

## Subscription Status

| Status | Meaning |
| --- | --- |
| Pending | The subscription is waiting for payment or approval, for example an offline payment. |
| Active | The subscription is paid and valid. |
| Expired | The end date has passed. |
| Cancelled-Refund Pending | The subscription was cancelled and a refund is still to be made. Membership Pro does not set this status itself. You can choose it manually in the edit form. |
| Cancelled-Refunded | The payment was refunded. See [Refund a Subscription](/subscriptions-management/refund-subscription). |

In the list, **Pending** and **Active** are clickable icons, so you can switch a record with one click. A [cancelled recurring subscription](/subscriptions-management/cancel-recurring-subscription) also shows **[Recurring Cancelled]**.

## What Happens When You Change a Status

Membership Pro runs its plugins when a record becomes active or stops being active. This is where Joomla user groups, newsletter lists, and similar integrations are updated.

| Action | What happens |
| --- | --- |
| **Publish** a **Pending** record | The record becomes **Active** and the payment date is set to now. If the payment method is **Offline Payment** and the plan has no fixed expiration date, the start and end dates move forward by the number of days since the record was created, so the subscriber does not lose days. Plugins run (for example [Joomla Groups](/features/joomla-groups-integration) assigns the subscriber to the plan's user groups). A new invoice number and membership ID are generated if needed. The subscriber and the administrators receive the **Subscription Approved** emails. |
| **Publish** an **Expired** record | The status changes to **Active**. No plugin runs and no email is sent, so user groups are not re-assigned. To bring an expired member back with groups, use **Renew Subscription**, [Batch Subscriptions](/subscriptions-management/batch-subscriptions), or edit the end date and status in the record. |
| **Unpublish** an **Active** record | The record becomes **Pending**. The expiration plugins run: the subscriber is removed from the plan's Joomla groups, and the account is blocked if **Block account when subscription expired** is on in the [System - Membership Pro](/plugins/system-membership-pro) plugin and the subscriber has no other active subscription. No email is sent. |
| **Delete** a record | The expiration plugins run for the record, then the record and its custom field data are deleted. The user's Joomla account is kept, unless the [Delete User Account](/plugins/delete-user-account) plugin is enabled and it was the last subscription. |

If a plan starts in the future and the [Trigger Active Event](/scheduled-tasks/trigger-active-event) scheduled task is enabled, the plugins run on the start date instead of immediately. See [Add New Subscription](/subscriptions-management/add-new-subscription) for the emails sent when you change the status inside the edit form.

## Screen Settings

### Show More Columns
Some columns only appear when the related feature is on.

- **Last Name** appears if the plan's form has a Last Name field.
- **Coupon** appears when **Enable Coupon** is set to **Yes** in **Membership Pro -> Configuration**.
- **Membership ID** appears when **Generate Membership ID** is set to **Yes**.
- **Invoice Number** appears when **Activate Invoice Feature** is set to **Yes**. The number is a link which downloads the invoice.
- **Member Card** appears when **Show Download Member Card For Admin** is set to **Yes**. The icon downloads the card of plans with the member card feature.

To show another field, go to **Membership Pro -> Setup -> Custom Fields**, edit the field, and set **Show On Subscriptions Management** to **Yes**. To add a drop-down filter for a field, set **Filterable** to **Yes**.

### Show Incomplete Payment Subscriptions
Pending records of subscribers who chose an online payment method but did not complete the payment are shown by default. To hide them, set **Show Incomplete Payment Subscriptions** to **No** in **Membership Pro -> Configuration**. Offline payment records and free subscriptions are still listed.

### Change Default Ordering
The newest records appear first (ordered by created date, descending). Click a column heading to sort by it.

## In This Chapter

- [Add New Subscription](/subscriptions-management/add-new-subscription). Add or edit a record by hand.
- [Manage Subscribers](/subscriptions-management/manage-subscribers). Work with subscriber profiles.
- [Renew Subscription](/subscriptions-management/renew-subscription). Create renewal records for selected subscriptions.
- [Request Payment](/subscriptions-management/request-payment). Email a payment link to subscribers who have not paid.
- [Resend Emails](/subscriptions-management/resend-emails). Send the confirmation emails again.
- [Mass Mail Subscriptions](/subscriptions-management/mass-mail-subscriptions). Email the selected subscribers.
- [Enable/Disable Reminders](/subscriptions-management/enable-disable-reminders). Control renewal reminders for selected records.
- [Batch Subscriptions](/subscriptions-management/batch-subscriptions). Extend several subscriptions at once.
- [Import Subscribers](/subscriptions-management/import-subscribers). Import subscribers from a file.
- [Export Subscriptions](/subscriptions-management/export-subscriptions). Export to Excel, CSV, or PDF, and create export templates.
- [Export Expired Subscribers](/subscriptions-management/export-expired-subscribers). Download a list of lapsed members.
- [Report](/subscriptions-management/report). One row per subscriber and plan.
- [Cancel a Recurring Subscription](/subscriptions-management/cancel-recurring-subscription). Stop future payments.
- [Refund a Subscription](/subscriptions-management/refund-subscription). Return a payment through the gateway.
