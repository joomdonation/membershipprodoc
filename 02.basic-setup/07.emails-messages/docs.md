---
title: 'Emails & Messages'
taxonomy:
    category:
        - docs
media_order: emails-messages.png
---

Membership Pro sends emails and shows messages at every step of the subscription process: the subscription form, the thank you page, confirmation emails, reminders and more. The **Emails & Messages** screen is where you edit all of them. Default English text is created when you install the extension. Review it and adapt it to your site, especially if your site is not in English.

## Open the Screen

Go to **Components -> Membership Pro -> Emails & Messages**, or use **Setup -> Emails & Messages** in the Membership Pro menu.

![Emails and messages list](emails-messages.png "Emails and messages list")

The list shows the name and title of each message. To work with it:

- Use the group filter to show one group only (General, Renewal, Upgrade, Recurring, Reminder, Group Membership, Subscription Payment, SMS or Custom Messages).
- Use the search box to find a message by its name, its English title or its content. To find a message you see on your site, search for a few words from it.
- Click a message to edit it. The edit page lists the **Available Tags** for that message. If your site is multilingual, a **Translation** tab lets you enter the text for each language.

>>>>> The old single-page editor is still available at **Tools -> Legacy Emails & Messages**.

## Tags

Tags are placeholders replaced with real data when the email or message is sent. Write them in square brackets, for example `[FIRST_NAME]`. In emails, tags are not case sensitive.

The edit page of each message lists the tags that work in it. Most subscription emails support the tags below.

| Tag | Replaced with |
|---|---|
| `[FIRST_NAME]`, `[LAST_NAME]`, `[EMAIL]` | Profile data entered by the subscriber. Every custom field also works as a tag, using the field name. |
| `[PLAN_TITLE]`, `[PLAN_ID]`, `[PLAN_DESCRIPTION]`, `[PLAN_SHORT_DESCRIPTION]`, `[PLAN_PRICE]`, `[PLAN_DURATION]`, `[CATEGORY]`, `[PLAN_URL]` | Details of the plan. |
| `[SUBSCRIPTION_DETAIL]` | A full summary of the subscription (plan, dates, amounts, payment details). |
| `[ID]`, `[MEMBERSHIP_ID]`, `[INVOICE_NUMBER]`, `[TRANSACTION_ID]` | Subscription record ID, membership ID, invoice number and payment transaction ID. |
| `[AMOUNT]`, `[DISCOUNT_AMOUNT]`, `[TAX_AMOUNT]`, `[GROSS_AMOUNT]`, `[PAYMENT_PROCESSING_FEE]` | Amounts. Each also has a `_WITH_CURRENCY` version, for example `[GROSS_AMOUNT_WITH_CURRENCY]`. |
| `[FROM_DATE]`, `[TO_DATE]`, `[END_DATE]`, `[CREATED_DATE]`, `[DATE]` | Subscription start and end dates, the date it was created, and today's date. |
| `[PAYMENT_METHOD]`, `[PAYMENT_LINK]` | Title of the payment method, and a link to complete a pending payment. |
| `[COUPON_CODE]`, `[USERNAME]`, `[SUBSCRIPTION_STATUS]`, `[PAYMENT_STATUS]` | The coupon used, the Joomla username and the current statuses. |

Some messages add their own tags:

- Renewal emails and reminders: `[NUMBER_DAYS]`. Reminders also have `[EXPIRE_DATE]`.
- Upgrade emails: `[TO_PLAN_TITLE]`. The upgrade form message also has `[FROM_PLAN_TITLE]`.
- Renewal form message: `[RENEW_OPTION]`.
- Content Restricted Message: `[PLAN_TITLES]` and `[SUBSCRIPTION_URL]`.
- Admin approval emails: `[APPROVAL_USERNAME]`, `[APPROVAL_NAME]`, `[APPROVAL_EMAIL]`.
- New group member email: `[GROUP_ADMIN_NAME]` and `[PASSWORD]`.

### Common Tags

To define your own tags, for example `[COMPANY_NAME]`, go to **Membership Pro -> Configuration -> Common Tags**. They can be used in all emails and messages.

### Show Text Conditionally

You can show a block of text only when a tag has a given value. See [Conditional Text](/basic-setup/conditional-text).

## Which Message Is Used When

The table lists the main emails. Each email has a subject and a body message.

| Email | Sent to | Sent when |
|---|---|---|
| **User Email** | Subscriber | A new subscription is completed (payment successful), or created with offline payment. |
| **User Email (Offline Payment)** | Subscriber | A new subscription is created with an offline payment method and is still pending. |
| **Admin Email** | Notification emails | A new subscription is created. |
| **Subscription Renewal User / Admin Email** | Subscriber / Notification emails | A subscriber renews. There is also an offline payment version for the subscriber. |
| **Subscription Upgrade User / Admin Email** | Subscriber / Notification emails | A subscriber upgrades. There is also an offline payment version for the subscriber. |
| **Subscription Approved** | Subscriber | A pending subscription becomes active, for example when you approve an offline payment. |
| **Admin Subscription Approved** | Notification emails | The same event, as a notification to administrators. |
| **Profile Update Email** | Notification emails | A subscriber updates their profile. Leave the subject empty to turn this email off. |
| **First / Second / Third Reminder** | Subscriber | The number of days you set on the plan before or after expiry is reached. See [Setup Reminder](/basic-setup/setup-reminder). |
| **Recurring Subscription End Email** | Subscriber | A recurring subscription reaches its end. Set the timing with **Send Subscription End** on the plan. |
| **Recurring Subscription Cancel Email** (user and admin) | Subscriber / Notification emails | A subscriber cancels a recurring subscription. |
| **Offline Recurring Email** | Subscriber | A payment is due for an offline recurring subscription. |
| **Subscription Payment** (user and admin) | Subscriber / Notification emails | A payment is made for an existing subscription, for example from a payment request. |
| **Request Payment Email** | Subscriber | You use the request payment action on a subscription. It contains `[PAYMENT_LINK]`. |
| **New Group Member Email** | New group member | A group admin adds a member to the group. |
| **Join Group** emails | Subscriber / group admin | A user joins a group using an invitation. |

The **Notification Emails** are the addresses set in **Membership Pro -> Configuration**. A plan can use its own notification emails instead.

## Messages Shown on the Website

These messages are shown on pages, not emailed:

- **Subscription Form Message**: above the subscription form. Renewal, upgrade and group forms have their own versions.
- **Thank You Message**: after a successful subscription. The renewal and upgrade versions are used for those actions. Each also has an **Offline Payment** version.
- **Payment Cancel Message** and **Payment Failure Message**: shown if the subscriber cancels the payment, or the payment fails.
- **Recurring Subscription Cancel Message**: shown after a subscriber cancels a recurring subscription.
- **Content Restricted Message**: shown when someone opens an article restricted to subscribers, by the content restriction plugin.

## Override Messages per Plan or Category

The messages here are global. To use different text for one plan, edit the plan and use its **Emails & Messages** tab (reminders have their own **Reminder Messages** tab). To do it for all plans in a category, use the category's **Emails & Messages** tab. A plan message has priority over the category, and the category over the global message here. If a plan or category message is empty, the global one is used.

## Tips

- Send a test subscription after editing messages, to see exactly how each email looks.
- Emails are sent in the language of the subscription. If you use several languages, fill in the **Translation** tab for each message.
- Enable **Log Emails** in **Membership Pro -> Configuration**, then check **Tools -> Emails Log** if a subscriber says they did not get an email.
