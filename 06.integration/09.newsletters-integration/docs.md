---
title: 'Newsletter Integration'
media_order: 'mailchimp-integration.png,acy_mailing_settings.png,active_campaign_parameters.png,activecampaign_plan_setup.png'
taxonomy:
    category:
        - docs
---

Membership Pro can add subscribers to your mailing lists automatically when their subscription becomes active, and remove them when it expires. Use it to send newsletters to members without exporting and importing contacts by hand.

Three services are supported, each through its own plugin: [ACYMailing](https://www.acymailing.com/), [Mailchimp](https://mailchimp.com/) and [ActiveCampaign](https://www.activecampaign.com/).

## How It Works

1. You enable the plugin for the service you use (**System -> Plugins**, plugin group **Membership Pro**).
2. When you add or edit a plan, the plugin adds its own tab to the plan form. There you choose the lists to join when the subscription is active and the lists to leave when it expires.
3. When a subscription becomes active (after payment, or after you approve it), the subscriber is added to the lists. When it expires, they are removed or moved. If the subscriber has renewed the same plan in the meantime, nothing is removed.

The plan tab only appears when the plugin is enabled. Settings are stored per plan, so each plan can use different lists.

### Plugin Options Shared by All Three Plugins

- **Subscribe Group Members**: for [group membership](/advanced-features/group-membership) plans. If set to **No**, members added by a group admin are not subscribed. Default **Yes**.
- **Show On Frontend**: ACYMailing and Mailchimp only. If set to **Yes**, the plan tab is also shown when plans are managed from the frontend. Default **No**.

### Let Subscribers Choose Whether to Subscribe

By default, every subscriber is added to the lists. To make it optional:

1. Go to **Membership Pro -> Configuration**, open the **Privacy Policy (GDPR) Settings** tab.
2. Set **Show Subscribe To Newsletters Checkbox** to **Yes**.

The subscription form then shows a checkbox, and subscribers are only added to the lists if they tick it. Set **Hide Newsletters Checkbox On Renewal** to **Yes** if you don't want to show the checkbox again when subscribers renew. This applies to all three plugins.

## ACYMailing

This works only if [ACYMailing](https://www.acymailing.com/) (version 6 or later) is installed on your site.

1. Go to **System -> Plugins** and enable **Membership Pro - AcyMailing**.
2. Edit a plan and open the **Acymailing Settings** tab.

![ACYMailing settings](acy_mailing_settings.png "ACYMailing settings")

**When Subscription Active**

- **Assign To Mailing Lists**: the lists subscribers are added to.
- **Remove From Mailing Lists**: the lists subscribers are removed from. Usually leave this empty. Use it only if the expired section puts subscribers into a list such as **Expired Members**: select that list here so renewing members leave it.
- **Mailing Lists Custom Field**: see below.

**When Subscription Expired**

- **Remove From Mailing Lists**: the lists subscribers leave. Usually the same lists you selected under **Assign To Mailing Lists** above.
- **Assign To Mailing Lists**: the lists subscribers join. Usually empty. Use it to collect expired members in a list such as **Expired Members**, for example to send them a renewal offer.

If the subscriber does not exist in ACYMailing yet, the plugin creates them.

### Let Subscribers Choose Their Lists

Instead of fixed lists, you can let subscribers pick lists on the subscription form.

1. Go to **Membership Pro -> Custom Fields** and create a custom field of type **Checkboxes**, **List** or **Radio**. Each option must be exactly the same as a list name in ACYMailing.
2. Edit the plan, open the **Acymailing Settings** tab and select that field in **Mailing Lists Custom Field**.

Subscribers are added to the lists they selected, in addition to any lists in **Assign To Mailing Lists**. When a subscriber later edits their profile, their list subscriptions are updated to match their new selection.

### Map Custom Fields to ACYMailing Fields

You can copy Membership Pro data into ACYMailing custom fields. Edit the Membership Pro custom field and set **Newsletter Field Mapping** (in the **Field Mapping** section) to the ACYMailing field. This setting is only shown when the ACYMailing plugin is enabled.

## Mailchimp

1. Go to **System -> Plugins** and enable **Membership Pro - Mailchimp**.
2. Open the plugin and enter your Mailchimp **API Key**. See Mailchimp's guide [About API keys](https://mailchimp.com/help/about-api-keys/) to create one.
3. Set **Double opt-in** to **Yes** if Mailchimp should send a confirmation email before the subscriber is added. Default **No**.
4. Edit a plan and open the **Mailchimp Settings** tab.

![Mailchimp plugin settings](mailchimp-integration.png "Mailchimp plugin settings")

**When Subscription Active**

- **Assign to Audiences**: the Mailchimp audiences (lists) subscribers join.
- **Add To Tags**: tags to apply to the subscriber in the audience.
- **Add To Groups**: Mailchimp groups (interests) to put the subscriber in.

**When Subscription Expired**

- **Remove From Audiences**: audiences the subscriber is removed from.
- **Remove From Tags**: tags to remove.
- **Remove From Groups**: groups to remove.

The plugin sends the subscriber's email, first name, last name and phone number. The address is sent only if address, address 2, city, state and zip are all filled in.

>>>>> On expiry, the plugin does not remove a subscriber from an audience, tag or group that another active plan of the same subscriber still assigns.

## ActiveCampaign

1. Go to **System -> Plugins** and enable **Membership Pro - ActiveCampaign**.
2. Open the plugin and fill in:
   - **API URL** and **API Key**: copy both from your ActiveCampaign account, under **Settings -> Developer**.
   - **Fields Mapping** (optional): map ActiveCampaign fields to Membership Pro fields to send extra data. First name, last name, phone and email are sent automatically.
3. Edit a plan and open the **ActiveCampaign Integration** tab.

![ActiveCampaign plugin settings](active_campaign_parameters.png "ActiveCampaign plugin settings")

**When Subscription Active**

- **Add To Lists**: lists the contact is added to.
- **Add To Tags**: tags added to the contact.

**When Subscription Expired**

- **Remove From Lists**: lists the contact is removed from.
- **Remove From Tags**: tags removed from the contact.
- **Subscription Cancel Remove Tags**: tags removed when the subscriber cancels a recurring subscription.

![ActiveCampaign plan settings](activecampaign_plan_setup.png "ActiveCampaign plan settings")
