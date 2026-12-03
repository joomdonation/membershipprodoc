---
title: 'Add New Custom Field'
media_order: 'conditional_custom_fields.png,dependency_fields.png'
taxonomy:
    category:
        - docs
---

Add a custom field to collect extra information on the subscription form. Some settings appear only for certain field types.

To add a field, go to **Components -> Membership Pro -> Custom Fields** and click **New**. Save the field when you finish. If your site is multilingual, a **Translation** tab lets you translate the title, description, values and other texts per language.

## General Settings

- **Field Assignment**: choose **All Plans**, **All Selected Plans** or **All Except Selected Plans**.
- **Plan**: appears for the last two options. Select the plans (hold **Ctrl** to select several).
- **Name**: the unique name of the field. Use only `a-z`, `A-Z`, `0-9` and `_`. No spaces or special characters. You can't change the name of a core field.
- **Title**: the label shown on the form.
- **Description**: for most field types, shown as a tooltip when the subscriber hovers over the title. For a **Message** field, it is the message shown on the form.
- **Access**: the Joomla access level that can see the field.
- **Required**: if **Yes**, subscribers must enter a value or select an option.
- **Readonly**: for text-like fields, shows the value but doesn't let subscribers change it.
- **Published**: unpublish the field to hide it from the form.

## Field Settings

- **Field Type**: see [Supported Field Types](/basic-setup/custom-fields/field-types).
- **Values**: for **List**, **Checkboxes** and **Radio** fields. The options subscribers can choose from, one per line.
- **Default Values**: the value filled in when the form first loads. For **Checkboxes** and multiple-select **List** fields, enter each default option on its own line.
- **Multiple**: for **List** fields. Set to **Yes** for a multiple select.
- **Prompt Text**: for **List** and **SQL** fields. The first, empty option of the dropdown. Default **Select**.
- **Min**, **Max**, **Step**: for **Number** and **Range** fields.
- **Allowed File Types**: for **File** fields. Extensions separated by commas, without the dot.
- **Input Mask**: for **Text**, **Tel**, **Range** and **Number** fields. See [Input Mask](/basic-setup/custom-fields/input-mask).
- **Payment Method**: show the field only when subscribers select this payment method. Keep **All Payment Methods** unless you have a special case.
- **Filterable**: if **Yes**, you can filter subscriptions by the options of this field.

### Fees, Groups and Duration

- **Fee Field**, **Fee Values**, **Fee Formula**, **Fee Usage**, **Taxable**: add a fee to the subscription. See [Custom Fee Fields](/basic-setup/custom-fields/custom-fee-fields).
- **Joomla Group Ids**: see [Assign to Joomla Groups](/basic-setup/custom-fields/assign-to-joomla-groups).
- **Modify Subscription Duration**: see [Modify Subscription Duration](/basic-setup/custom-fields/modify-subscription-duration).

## Display Settings

- **Position**: where the field appears when it is shown with the payment information: **Above Payment Information**, **Below Payment Information** or **Below Payment Methods**.
- **Rows**, **Cols**: size of a **Textarea** field.
- **Size**, **Input Size**, **Container Size**: control the width of the field and its container.
- **Container Class**: CSS class for the element that wraps the label and the field.
- **Css Class**: CSS class for the field itself.
- **Place Holder**: placeholder text for text-like fields.
- **Max Length**: maximum number of characters for **Text** and **Textarea** fields.
- **Extra**: other HTML attributes to add to the field, for example `readonly`.

## Data Filter and Validation

- **Data Filter**: cleans the value before it is saved, for example by removing HTML, trimming spaces or changing case.
- **Data Type Validation**: choose a common rule such as **Integer Number**, **Email**, **Date** or **Min Number Characters**. Membership Pro fills in **Validation Rules** for you.
- **Validation Rules**: [client-side rules](/basic-setup/custom-fields/validate-field-data-client-side). Change them only if you know the validation library.
- **Server Validation Rules**: [server-side rules](/basic-setup/custom-fields/validate-field-data-server-side).
- **Validation Error Message**: the message shown when validation fails.

## Where the Field Is Used

- **Show On Subscription Form**: default **Yes**. Set to **No** to hide the field on the form.
- **Hide On Membership Renewal**: if **Yes**, subscribers don't see the field when they renew. The value comes from their profile. Use it for data you only need at sign-up.
- **Hide On Membership Upgrade**: the same, for upgrades.
- **Populate Data From Previous Subscription**: set to **No** if the form shouldn't prefill the field from the subscriber's last subscription.
- **Synchronize Data**: if **Yes**, when a subscriber renews, updates the membership or edits the profile, the new value is copied to all of their subscription records.
- **Show On Profile**: show the field on the subscriber's profile page.
- **Can Edit On Profile**: if **No**, subscribers can't change the value from their profile.
- **Show On Subscriptions Management**: show the field in the subscriptions management screen.
- **Show On Members List**: show the field in the frontend members list. To display members, set this to **Yes** at least for **First Name**, **Last Name** and **Organization**.
- **Show On Member Details**: show the field on the member details page.
- **Show On Subscription Payment**: set to **Yes** only for billing fields that are passed to the payment gateway when someone completes an offline payment subscription.
- **Hide On Email**: hide the field in the emails sent to the admin and subscribers.
- **Hide On Export**: leave the field out of the subscriptions export.
- **Show On Group Member Form**: show the field when a group admin adds or edits a group member.
- **Populate Data From Group Admin**: if **Yes**, new group members get this field's value from the group admin.
- **Receive Emails**: for **Text** and **Email** fields. If **Yes**, the address entered in this field also receives subscription confirmation emails, renewal emails and mass mail.

## Field Mapping

If you use Community Builder, JomSocial, a newsletter extension such as ACYMailing or the Joomla user profile plugin, matching mapping settings appear. Use them to map the field to a field of the other extension:

- **Field Mapping**: the Community Builder field name or the JomSocial field code.
- **Newsletter Field Mapping**: the newsletter extension field.
- **Joomla Profile Field Mapping**: a Joomla user field or profile field.

## Conditional Fields

Show a field only when a subscriber selects certain options in another field. The master field must be a published **List**, **Checkboxes** or **Radio** field.

- **Depend On Field**: the master field.
- **Depend On Options**: tick the options of the master field that make this field appear.

For example, you have a **Programming Languages** checkboxes field with the options **PHP**, **HTML** and **CSS**. You want a version field for each language:

1. Create a text field **PHP Version**. Set **Depend On Field** to **Programming Languages** and tick **PHP**.
2. Do the same for **HTML Version** (tick **HTML**) and **CSS Version** (tick **CSS**).

On the form, each version field appears when its checkbox is ticked and disappears when it is cleared.

![Dependency setup](dependency_fields.png "dependency_fields")

![Conditional fields on the form](conditional_custom_fields.png "conditional_custom_fields")
