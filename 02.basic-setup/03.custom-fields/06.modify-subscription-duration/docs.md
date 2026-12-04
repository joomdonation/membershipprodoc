---
title: 'Modify Subscription Duration'
media_order: modify_subscription_duration.png
---

Use **Modify Subscription Duration** to offer different subscription lengths for the same plan. For example, you create a **3 Months** plan, and subscribers can choose to subscribe for 6 or 9 months instead. This feature is supported from version 2.7.0.

## Set Up

Create a custom field in **Components -> Membership Pro -> Custom Fields** with these settings:

1. **Name**: `osm_subscription_option` (or any name you like).
2. **Title**: `Subscription Option`.
3. **Field Type**: **List** or **Radio**. The setting is available for these two types only.
4. **Values**: `3 Months`, `6 Months`, `9 Months`, one per line.
5. **Modify Subscription Duration**: a single space on the first line, then `+3 months` and `+6 months`, one per line.
6. **Fee Field**: **Yes**, with **Fee Values** such as `0`, `30`, `60`. See [Custom Fee Fields](/basic-setup/custom-fields/custom-fee-fields).

![Modify subscription duration setting](modify_subscription_duration.png "modify_subscription_duration")

Each line of **Modify Subscription Duration** matches the line of **Values** at the same position, and is added to the length of the plan:

- **3 Months**: the plan is already 3 months long, so the line contains only a space and the end date doesn't change. An empty line works too.
- **6 Months**: add 3 months to the plan's length, so the line is `+3 months`.
- **9 Months**: add 6 months to the plan's length, so the line is `+6 months`.

## Notes

- Write each line in a format PHP understands, such as `+3 days`, `+5 weeks`, `+1 year` or `+2 years`. If a line is invalid, a warning is shown and the end date doesn't change.
- Make the field a fee field. Otherwise subscribers get a longer subscription for the same price.
