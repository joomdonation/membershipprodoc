---
title: Configuration
media_order: mp-configuration.png
---

Membership Pro creates default settings during installation. Review them and adjust them for your site before you start selling plans. This page gives an overview of the **Configuration** screen and links to the detailed pages for each feature.

Go to **Membership Pro -> Configuration**. Settings are grouped in tabs. Click **Save** when you finish.

>>>>> Hover over an option name to see a short description.

## Frontend Framework

These options are on the **General** tab, under **Theme Settings**. They control the CSS framework Membership Pro uses to render its pages, so set them to match your site template.

- **Frontend Framework**: **Bootstrap 4**, **Bootstrap 5**, or **UIKIT 3**. Default **Bootstrap 5**. Choose **UIKIT 3** for UIkit-based templates, for example YOOtheme. If you are unsure, keep **Bootstrap 5**.
- **Load Bootstrap CSS**: shown only when the framework is Bootstrap 5. Default **No**. Set it to **Yes** only if your template does not load Bootstrap itself. If it does, keep **No** to avoid loading Bootstrap twice.

## General Tab

### Subscription Settings

- **Download ID**: enter the ID from your joomdonation.com account to update Membership Pro with Joomla Update. See [Installation & Upgrade](/getting-started/installation).
- **Grace Period**: extra time after a subscription's end date during which the subscription stays active.
- **Allow Membership Renewal**: leave it empty to let subscribers renew at any time. Enter a number of days to allow renewal only that many days before the subscription expires. This stops subscribers from signing up for the same plan repeatedly.
- **Always use expired date of previous subscription as start date of the renewal subscription**: when set to **Yes**, a late renewal starts right after the previous end date instead of on the renewal date.
- **Subscription Renewal Behavior**: **Create new subscription** creates a new record for each renewal and keeps the subscription history. **Update subscription** only extends the end date of the existing record.
- **Allow Upgrade From Expired Subscriptions** and **Apply Setup Fee on Upgrade**: control upgrades. See [Upgrade Membership](/frontend-items/upgrade-membership).
- **Enable Captcha**: shows a captcha on the subscription form. It uses the Joomla captcha plugin, so configure that plugin too. See [Enable Captcha](/basic-setup/enable-captcha).
- **Enable Coupon**: shows a coupon field on the subscription form. See [Coupons](/features/coupons).
- **Generate Membership ID**: gives each subscriber a unique, auto-incremented membership ID. When you enable it, also review **Membership ID Prefix**, **Reset Membership ID Every Year**, **Membership ID start number**, and **Membership ID Length**.
- **Enable Subscription Payment**: lets users pay for a pending subscription (failed payment or offline payment) from their subscription history.
- **Enable User Cancel Recurring Subscription**: lets users cancel their own recurring subscription from their profile. Default **Yes**. Set it to **No** if only administrators and staff should cancel. See [Cancel a Recurring Subscription](/subscriptions-management/cancel-recurring-subscription#let-members-cancel-themselves).
- **Enable Select Show/Hide On Members List** and **Collect IP Address**: control the members list privacy choice and IP logging.

### User Registration Settings

- **Registration Integration**: lets new subscribers choose a username and password so a Joomla account is created when they sign up. The account lets them log in, see restricted content, renew, and upgrade. Set it to **Yes** in most cases. Leave it at **No** if you only use Membership Pro to collect payments.
- **Use Email As Username**, **Auto Generate Password**: simplify the sign-up form. These options appear when **Registration Integration** is enabled.
- **Send Activation Email**: sends an activation link so users verify their email address. Set it to **No** to activate accounts automatically after payment.
- **Only Create User Account When Membership Active/Approved**: by default Membership Pro creates the account when the form is submitted, before payment. If the payment fails, the blocked account stays and blocks a new sign-up with the same details. Set this option to **Yes** to create the account only after payment or administrator approval. We recommend it.
- **Auto Login**: logs subscribers in after payment so they can reach restricted content immediately.
- **Use CB API**: use Community Builder to create the account, for example to let CB send its own confirmation email.

### Theme Settings

Besides the framework options above:

- **Show Login Box On Subscription Page**: lets existing members log in from the subscription form. Set it to **Yes** when **Registration Integration** is on.
- **Show Price Including Tax**: plan prices are shown without tax by default. Set to **Yes** to show them with tax, which some countries require. **Setup Price Including Tax** controls whether the prices you enter in plans are already tax-inclusive. See [Tax Rules](/basic-setup/tax-rules).
- **Date Format**: the PHP date format used across the system. See the [PHP date manual](https://www.php.net/manual/en/function.date.php).
- **Date Picker Format**: the format used by date custom fields.
- **Currency Symbol**, **Number Of Decimal**, **Decimal Point**, **Thousands Separator**, **Currency Position**: control how amounts are shown. Plans can also have their own currency.
- **Hide Active Plans**, **Hide Details Button**, **Show Upgrade Button**: adjust the plans list.

### Mail Settings

- **From Name** and **From Email**: sender of all emails sent to subscribers and administrators. If empty, the values from the Joomla **Global Configuration** are used.
- **Reply To Email**: reply address for these emails.
- **Notification emails**: addresses that receive a notification when someone subscribes. Separate several addresses with commas.
- **Log Emails**: logs sent emails so you can review them in **Membership Pro -> Tools -> Emails Logs**.
- **Use Joomla Mail Template**: only on Joomla 6 or later with Joomla mail templates enabled.

To edit the email messages themselves, see [Emails & Messages](/basic-setup/emails-messages).

### Privacy Policy (GDPR) Settings

Show a privacy policy checkbox and a newsletter checkbox on the subscription form. See [GDPR](/basic-setup/gdpr).

### Other Settings

- **Term And Condition Article**: select a Joomla article to show a required "I agree" checkbox that links to it on the subscription form.
- **Default Country**, **Allowed File Types**, upload limits, tracking codes for checkout and conversion, **Export Data Format**, and multilingual options.

## Other Tabs

| Tab | Purpose | More information |
| --- | --- | --- |
| **PDF Settings** | Font, margins, and CSS for generated PDFs (invoices, member cards). | [PDF Fonts](/troubleshooting/pdf-fonts) |
| **Invoice Settings** | Enable invoices, email them to subscribers and administrators, set the start number and prefix, and edit the invoice layout. | [Invoices](/features/invoice-integration) |
| **Member Card Settings** | Enable member cards and design the card layout. | [Membership Card](/features/membership-card) |
| **EU VAT Settings** | Select the VAT number custom field and validation provider. Valid VAT numbers remove tax for EU customers. | [Tax Rules](/basic-setup/tax-rules) |
| **Export Settings** | Choose the columns included when you export subscriptions. | |
| **API Settings** | Enable the API and set the API key for third-party apps. | [Web Services](/developer-documentation/web-services) |
| **Invoice Translation** | Translate the invoice layout. Shown only on multilingual sites. | [Translation](/basic-setup/Translation) |
| **Css Class Mapping** | Map the CSS classes used by Membership Pro to those of a custom framework. | |
| **Custom CSS** | Add your own CSS to the Membership Pro pages. | |
| **Common Tags** | Tags you can use in emails and invoices. | |
| **Anti-Spam Settings** | Honeypot field, minimum form time, and maximum submissions per session. | |

## Invoice Settings

If you sell paid plans and want to send invoices:

1. Open the **Invoice Settings** tab and set **Activate Invoice Feature** to **Yes**.
2. Set **Send invoice to subscribers** to **Yes** to attach the PDF invoice to the confirmation email. Otherwise subscribers download it from their subscription history.
3. Set **Send copy of invoice to administrators** to **Yes** if you want a copy.
4. Enter an **Invoice Start Number** if numbering should not start at 1.
5. Review the **Invoice Format** and change at least the logo.

See [Invoices](/features/invoice-integration) for details.

![Membership Pro configuration](mp-configuration.png "Configuration screen")
