---
title: 'Coupon is not available on subscription form'
visible: true
---

You created a coupon, but the subscription form has no field for entering a coupon code.

## Symptom

The **Coupon** field does not appear on the subscription form.

## Cause

Membership Pro shows the coupon field only when coupons are enabled and at least one coupon is currently usable for the plan.

## Fix

1. Go to **Membership Pro -> Configuration**. On the **General** tab, under **Subscription Settings**, set **Enable Coupon** to **Yes** and save.
2. Edit your coupon (**Membership Pro -> Coupons**) and check that at least one coupon meets all of these conditions for the current visitor:
   - **Published** is **Yes**.
   - **Coupon Assignment** includes the plan (**All Plans**, or the plan is selected in **Plans**, or it is not excluded by **All Except Selected Plans**).
   - Today is within **Valid From Date** and **Valid To Date**. Leave both empty if the coupon has no time limit.
   - **Times** is 0 (unlimited), or the coupon has not been used that many times yet.
   - **User** is empty, or is the visitor who is subscribing.
   - **Access** is a level the visitor belongs to.
   - **Subscription Type** is empty, or matches the action (new subscription, renewal or upgrade).
3. Reload the subscription form.

See [Coupons](/basic-setup/coupons) for all coupon settings.
