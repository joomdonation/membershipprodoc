---
title: 'QRCODE Scanner'
published: true
---

The QRCODE Scanner menu item type opens a built-in scanner. Staff scan the QR code on a member's card to check the member's subscription status.

## Set Up

1. Enable the [Member Card](/basic-setup/membership-card) feature.
2. In the member card layout, insert the `[QRCODE]` tag where the QR code should appear.
3. Create a menu item with the type **Membership Pro -> QRCODE Scanner**.
4. On a mobile device, log in with an account that has the **Manage Subscriptions** permission.
5. Open the menu item and scan a member's card.

The scanner shows the subscription status: pending, active, expired, or cancelled (refund pending or refunded). Each scan is logged as a check-in. Without the permission, the user sees an error message.

## Menu Item Options

- **Checkin Interval**: the time in seconds between two scans. Default **15**.

## Customize the Status Messages

To change the messages, go to **Membership Pro -> Translation** and edit these language items:

- `OSM_CHECK_MEMBERSHIP_STATUS_PENDING`
- `OSM_CHECK_MEMBERSHIP_STATUS_ACTIVE`
- `OSM_CHECK_MEMBERSHIP_STATUS_EXPIRED`
- `OSM_CHECK_MEMBERSHIP_STATUS_CANCELLED_PENDING`
- `OSM_CHECK_MEMBERSHIP_STATUS_CANCELLED_REFUNDED`

You can use tags such as `[FIRST_NAME]`, `[LAST_NAME]`, `[EMAIL]`, `[PLAN_TITLE]`, `[FROM_DATE]` and `[TO_DATE]`. The pending, active and expired messages include name and plan by default.
