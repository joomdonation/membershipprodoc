---
title: 'Assign to Joomla Groups'
media_order: joomla-groups.png
---

Membership Pro can assign subscribers to Joomla user groups based on the option they select in a custom field. For example, a **Membership Option** field can put a subscriber who selects **3 Months** into the **3 Months Membership** group, and one who selects **6 Months** into the **6 Months Membership** group.

## Set Up

1. Go to **Users -> Groups** and create the Joomla user groups. This example uses **3 Months Membership**, **6 Months Membership** and **9 Months Membership**, with the IDs **10**, **11** and **15**.
2. Go to **Components -> Membership Pro -> Custom Fields** and create a field with these settings:
   - **Field Type**: **List**, **Radio** or **Checkboxes**.
   - **Values**: `3 Months`, `6 Months`, `9 Months`, one per line.
   - **Joomla Group Ids**: `10`, `11`, `15`, one per line.

![Joomla group IDs setting](joomla-groups.png "joomla-groups")

Each line of **Joomla Group Ids** matches the line of **Values** at the same position. Selecting the first option assigns group 10, the second assigns group 11, and so on. Leave a line empty for an option that shouldn't assign a group.

## How It Works

- This feature needs the **Membership Pro - Joomla Groups** plugin to be enabled (**System -> Plugins**).
- The groups are assigned when the subscription becomes active, in addition to the groups of the plan. They are removed when the subscriber no longer has an active subscription of the plan.
- When a subscriber changes the selected option on their profile, the groups of the old option are removed and the groups of the new option are added.
