---
title: 'Early Renewal Discounts'
media_order: early_renewal_discount.png
---

Use early renewal discounts to reward subscribers who renew before their subscription expires. The discount is applied automatically at renewal, to the plan price or to the price of the chosen [renew option](/basic-setup/plans/renew-options).

## Set Up Discounts

1. Edit the plan and open the **Early Renewal Discounts** tab.
2. Click the **+** button to add a row for each discount level.
3. For each row, set:
   - **Number Days Left**: the number of days before expiry at which the discount starts.
   - **Discount**: the amount of the discount.
   - **Discount Type**: **%** for a percentage, or your currency symbol for a fixed amount.
4. Save the plan.

![Early renewal discounts](early_renewal_discount.png "early_renewal_discount")

In the example above:

- Renewing 30 or more days before expiry gives 10% off.
- Renewing 20 or more days before expiry gives 8% off.
- Renewing 10 or more days before expiry gives a $5 discount.

## How a Discount Is Chosen

- A row applies when the subscriber has at least **Number Days Left** days remaining. If several rows match, Membership Pro applies the one with the highest **Discount** value, whatever its type. Avoid mixing percentage and fixed discounts that could compete.
- Enter a **negative** number of days to discount renewals *after* expiry. For example, **-10** gives the discount to subscribers who renew up to 10 days after their subscription expired.
- The discount applies only when the subscriber already has a subscription to the plan that is active (or expired, for negative values).
