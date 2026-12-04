---
title: 'Basic Information'
media_order: plan-basic-information.png
---

The **Basic Information** tab holds the main settings of a plan. To open it, go to **Membership Pro -> Plans** and click **New** (or open an existing plan).

![Plan basic information](plan-basic-information.png "plan-basic-information")

## Plan Detail

- **Title**: the plan's name.
- **Alias**: used to build the URL of the plan details page. Leave it blank to generate it from the title.
- **Category**: optional. Leave it empty if you don't use categories.
- **Price**: the price subscribers pay to sign up. For a free plan, enter 0.
- **Subscription Length**: how long a subscription stays active after it starts. Enter a number and choose **Minutes**, **Hours**, **Days**, **Weeks**, **Months** or **Years**. For a new plan the default is **1 Month**.
- **Payment Day**: shown only for a recurring plan with a length of 1 month. Enter a day of the month (1-31) to charge every subscriber on that day. The first payment covers the days until that day (plan price / 30 for each day), and any trial period of the plan is ignored. Leave it empty to charge on the day each subscriber signed up.
- **Fixed Expiration Date**: set it if every subscription of the plan should expire on the same day of the year. For example, with **31/12/2026**, someone who signs up on 10/05/2026 expires on 31/12/2026, and someone who signs up on 10/05/2027 expires on 31/12/2027. After you save a plan with a fixed date, two more options appear: **Prorated Signup Cost** (see [Prorated Signup Cost](/basic-setup/plans/prorated-signup-cost-explanation)) and **Overlap Period**.
- **Overlap Period**: a number of days. If a customer signs up when fewer than this many days remain before the fixed expiration date, one extra year is added, so nobody gets a very short subscription. Example: fixed date 31 March and overlap period 7 days. Signing up between 25 and 31 March gives a subscription until 31 March of the next year; signing up on 24 March or earlier expires on 31 March of this year.
- **Lifetime Membership?**: set to **Yes** to keep subscriptions active forever. Default **No**.
- **Thumbnail**: an optional image shown in the plans list and on the plan details page. JPG, PNG, GIF, WEBP and BMP files are accepted. Tick the delete box to remove the current image.
- **Enable Renewal**: set to **Yes** (the default) to let subscribers renew. Set it to **No** if subscribers must not renew, for example a one-time trial plan. See [Renew Options](/basic-setup/plans/renew-options).
- **Access**: the Joomla access level allowed to **see** the plan. This is not the access level subscribers receive after subscribing.
- **Subscribe Access**: the access level allowed to **subscribe** to the plan. Users outside it can see the plan (if **Access** allows) but can't subscribe or upgrade to it.
- **Hidden**: set to **Yes** to hide the plan from the plans list.
- **Published**: unpublished plans aren't shown on the site.
- **Short Description**: shown in the plans list.
- **Description**: shown on the plan details page. If empty, Membership Pro shows the short description.

## Reminders Settings

These fields are in the right-hand column. Each one sends a reminder email for the plan.

- **Send First Reminder** to **Send Sixth Reminder**: enter a number of days and choose **Before** or **After**. For example, **7 days Before Subscription Expired** sends the email a week before the subscription expires. Set 0 to disable a reminder.
- **Send Subscription End**: shown only when **Number Payments** is set on a recurring plan. It works the same way, relative to the subscription end date.
- **Enable SMS**: shown only when the **System - Membership Pro SMS** plugin is enabled.

Email reminders are sent by the **System - Membership Pro Reminder** plugin. The text comes from **Membership Pro -> Emails & Messages** unless you override it on the plan's **Reminder Messages** tab. See [Email Reminders](/features/setup-reminder) and [Emails & Messages](/basic-setup/emails-messages).

## Other Tabs of the Plan Form

| Tab | Purpose |
| --- | ------- |
| **Recurring Settings** (right column) | See [Recurring Settings](/basic-setup/plans/recurring-settings). |
| **Advanced Settings** (right column) | See [Advanced Settings](/basic-setup/plans/advanced-settings). |
| **Meta Data** (right column) | **Page Title**, **Page Heading**, **Keywords** and **Meta Description** for the plan details page. |
| **Custom Fields** | Appears only when plan custom fields are enabled. See [Plan Custom Fields](/basic-setup/plans/plan-custom-fields). |
| **Renew Options**, **Upgrade Options**, **Early Renewal Discounts** | See the pages of the same names in this chapter. |
| **Member Card Settings** | Appears when the member card feature is activated in Configuration. See [Membership Card](/features/membership-card). |
| **Emails & Messages**, **Reminder Messages** | Messages used only for this plan. Leave them empty to use the global ones. |
| **SMS Reminder Settings**, **SMS Reminder Messages** | Appear when SMS reminders are installed. |
| **Translation** | Appears on multilingual sites. |
