---
title: 'Export Expired Subscribers'
media_order: export_expired_subscribers.png
---

Use **Export Expired Subscribers** to download a list of members who have lapsed, for example to send them a "come back" offer.

From any Membership Pro page, click **Subscriptions -> Export Expired Subscribers**. Your browser downloads a file named `expired_subscribers_list` (Excel XLSX, or CSV if **Export Data Format** is **CSV** in the configuration).

![export_expired_subscribers](export_expired_subscribers.png "export_expired_subscribers")

## Who Is Included

A subscriber is listed only when all of these are true:

- The subscriber has a Joomla user account.
- The subscriber has an **Expired** subscription.
- The subscriber has no **Active** subscription in any plan. Someone who expired in one plan but is active in another is not listed.

Each row shows the username, the plan of the expired subscription, the profile fields which apply to all plans, the created date, the end date of the expired subscription, and the membership ID. Fields with **Hide On Export** set to **Yes** are left out.

If nobody matches, you see "There are no expired subscribers to export".

>>>>> This export always covers the whole site. It does not use the filters of the Subscriptions screen.
