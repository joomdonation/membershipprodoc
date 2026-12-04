---
title: Report
media_order: report.png
---

Membership Pro creates a new subscription record for each renewal, so a subscriber can have many records for the same plan. This makes it hard to see when their membership starts and ends. The **Report** shows one row for each subscriber and plan, with the overall status and dates.

Go to **Membership Pro -> Report** to open it. The screen title is **Subscribers Report**.

![report](report.png "report")

## What the Report Shows

Each row is one plan of one subscriber. The records of renewals are combined.

- **First Name**, **Last Name** and the username. Click the first name to open the subscription record.
- **Plan**.
- **Start Date / End Date**: the dates of the subscriber's membership in that plan. The end date is the end date of the latest active subscription, or of the latest expired one if none is active.
- **Created Date**.
- **Status**: the overall status for that plan. It is **Active** if the subscriber has at least one active record. Otherwise it is **Pending** if a record is waiting for payment, and **Expired** if all records have expired.
- **Membership ID**: appears when **Generate Membership ID** is **Yes**.
- **ID**.

Group members are not included.

## Search and Filter

- **Search** looks in first name, last name, email, subscription ID, membership ID, username, name, and custom fields marked as searchable.
- **Select Plan** limits the report to one plan.
- The status filter shows only subscribers with that status: **Pending**, **Active**, **Expired**, or **Cancelled-Refund Pending**.
- **Upcoming Expired** shows subscribers whose membership ends soon and who will not renew automatically (non-recurring plans). **Upcoming Renewal** shows the same for recurring plans. When you choose either, an **In** drop-down appears. Pick 5 to 60 days, in steps of 5, to list subscriptions ending within that time. With no value selected, all subscriptions which have not yet ended are listed, soonest first.

>>>>> Use **Upcoming Expired** to see who you should contact to renew, and **Upcoming Renewal** to see who is about to be charged for a recurring plan.

If **Show Incomplete Payment Subscriptions** is **No** in the configuration, pending records of unpaid online payments are left out.

## Export the Report

Click **Export** in the toolbar. Membership Pro downloads an Excel (XLSX) or CSV file (depending on **Export Data Format** in the configuration) named `subscribers_report_` followed by the date and time. It contains the rows that match your current filters, with the plan, username, all profile fields, start date, end date, status, and membership ID.
