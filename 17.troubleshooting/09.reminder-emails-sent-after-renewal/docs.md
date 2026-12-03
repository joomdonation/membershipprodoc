---
title: 'Subscriber still receive reminder emails after renewing the subscription'
---

A subscriber renewed, but still receives emails asking them to renew.

## Symptom

Subscribers who have already renewed keep receiving expiry reminder emails.

## Cause

Membership Pro does not send reminders to subscribers who have renewed. If the emails keep arriving, they are sent by a different site, usually a copy of your site (for example a development or staging copy) that has its own, older data and the same reminder settings.

## Fix

1. Find the other site that sends the emails. The email headers, or the links inside the email, show which domain sent it.
2. Log in to the administrator area of that site.
3. Go to **System -> Plugins**, find **System - Membership Pro Reminder** and disable it.

See [Setup Reminder](/basic-setup/setup-reminder) for how reminders work.
