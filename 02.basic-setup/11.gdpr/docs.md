---
title: GDPR
media_order: 'gdpr_subscription_form.png,gdpr_settings.png'
---

Membership Pro includes settings that help your site meet [GDPR](https://en.wikipedia.org/wiki/General_Data_Protection_Regulation) requirements: a privacy policy checkbox, an optional newsletter opt-in checkbox, and removal of subscription data when a user account is deleted.

## Configure the Settings

Go to **Membership Pro -> Configuration**. On the **General** tab, find the **Privacy Policy (GDPR) Settings** section.

![GDPR settings](gdpr_settings.png "Privacy Policy (GDPR) Settings")

- **Show Privacy Policy Checkbox**: if **Yes**, the subscription form shows a required **Privacy Policy** checkbox, and visitors cannot sign up until they tick it. Default **No**.
- **Privacy Policy Article**: the Joomla article that holds your privacy policy. The **Privacy Policy** label links to it and opens it in a popup.
- **Privacy URL**: use this instead of an article if your policy is on another page. The link opens in a new tab and takes priority over the article.
- **Show Subscribe To Newsletters Checkbox**: if **Yes**, the form shows an **I want to subscribe to your newsletters** checkbox. Subscribers are added to your newsletter only if they tick it. This applies to newsletter plugins such as ACYMailing or Mailchimp. Default **No**.
- **Hide Newsletters Checkbox On Renewal**: shown when the previous option is **Yes**. If **Yes**, subscribers who renew do not see the checkbox.

If the Joomla **System - Privacy Consent** plugin is enabled and **Show Privacy Policy Checkbox** is **Yes**, Membership Pro records the consent for logged-in subscribers, so Joomla does not ask them to accept it again.

![Subscription form with GDPR checkboxes](gdpr_subscription_form.png "Subscription form with GDPR checkboxes")

## Change the Privacy Text

The short text next to the checkbox is **By signing up to this subscription plan and agreeing to the Privacy Policy you agree to this web site storing your information.** To change it, go to **Membership Pro -> Translation**, select **Membership Pro - Frontend**, search for the key `OSM_AGREE_PRIVACY_POLICY_MESSAGE` and edit it. See [Translation](/basic-setup/Translation).

## Delete Subscriptions With the User Account

On the same **General** tab, in **Subscription Settings**, set **Delete user's subscriptions when account deleted** to **Yes**. When a Joomla user account is deleted, by an administrator or by the user, Membership Pro also deletes all subscription records of that user.

>>>>>> The data is deleted permanently. Enable this option only if you need it. It requires the **System - Membership Pro** plugin to be enabled.
