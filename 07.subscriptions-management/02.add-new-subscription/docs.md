---
title: 'Add New Subscription'
media_order: new-subscription.png
---

Add a subscription record by hand, for example when someone asks you by phone to subscribe them. You can also edit any existing record from the same form.

## Add a New Subscription

1. Open **Membership Pro -> Subscriptions**.
2. Optionally, select the plan in the **Select Plan** filter. If **Force Select Plan To Add New Subscription** is set to **Yes** in **Membership Pro -> Configuration**, this step is required.
3. Click **New** in the toolbar, fill in the form, and click **Save**.

![new-subscription](new-subscription.png "new-subscription")

### Account Information

- **Plan**: required. The custom fields below depend on the plan you choose.
- **Existing User**: pick a Joomla user to attach the subscription to. Membership Pro fills in the form from the profile data of that user's earlier subscription.
- **Username** and **Password**: to create a new Joomla account, leave **Existing User** empty and enter a username, a password, and the email address. These boxes only appear when **Registration Integration** is **Yes**. The password box is hidden when **Auto Generate Password** is **Yes**. In that case a password is generated for you.
- **Membership ID**: appears when **Generate Membership ID** is **Yes**. Leave it empty to let Membership Pro generate it when the subscription becomes active.
- The profile fields of the plan (first name, last name, email and your custom fields).

>>>>> A new account is created enabled, in the Joomla **New User Registration Group** (set in **Users -> Options**). The **User - Joomla!** plugin sends the new account email when its **Notification Mail to User** option is **Yes**.

### Subscription Information

- **Subscription Start Date**, **Subscription End Date**, and **Created Date**: leave them empty to let Membership Pro calculate the dates from the plan. For a lifetime plan, leave the end date empty to get a lifetime subscription.
- **Payment Date**: shown for records which already have a payment date. It is set automatically when you save a record with the **Active** status.

### Payment Information

- **Amount**, **Discount Amount**, **Tax Amount**, **Payment Fee**, and **Total Amount**: leave **Amount** empty and Membership Pro calculates all of them from the plan, your tax rules, and the payment method. If you enter the amounts yourself, also enter **Total Amount**. It is not calculated for you in that case.
- **Setup Fee**: for plans with a setup fee.
- **Payment Method**: the payment method used. For a subscription which still needs to be paid online, choose **Offline Payment** or send a [payment request](/subscriptions-management/request-payment) later.
- **Transaction ID**: leave it empty to get a generated ID.
- **Subscription ID**: shown for recurring plans. Enter the gateway's subscription ID if the subscription is managed there.
- **Subscribe to newsletter?**: shown if the checkbox is enabled in your configuration.
- **Status**: **Pending**, **Active**, **Expired**, **Cancelled-Refund Pending**, or **Cancelled-Refunded**.

If you do not want to fill in every required profile field when adding records from the backend, set **Validate Backend Subscription Form Data** to **No** in **Membership Pro -> Configuration**.

### Emails Sent When You Add a Record

Saving a new record always sends the registration emails, whatever status you choose. The subscriber receives the new subscription email and the administrators receive the notification email. If the user already has a subscription for the same plan, the record is treated as a renewal and the renewal emails are sent instead. If the status is **Pending** and the payment method is offline, the subscriber receives the offline payment version of the email.

If the status is **Active**, Membership Pro also runs the activation plugins. For example, the user is assigned to the plan's Joomla groups. You can change the email text in **Membership Pro -> Emails & Messages**. See [Emails & Messages](/basic-setup/emails-messages).

## Edit a Subscription

Click a subscription in the list, or select its checkbox and click **Edit**. The form is the same, with these differences.

- Changing the **Email** also updates the email of the Joomla user.
- If you change the **Plan** or the **User**, the old subscription is expired (its plugins run) and the new one is activated.
- Edit the **Subscription End Date** to extend or shorten a subscription.
- If the plan sends reminders, the form shows **Reminder Emails Information**, which tells you whether each reminder was sent or will not be sent. Use [Enable/Disable Reminders](/subscriptions-management/enable-disable-reminders) to reset it.
- **Group Members** appears in the toolbar for group subscriptions which have members.
- **Save as Copy** saves a new record with the same data and resets its reminder flags.

### Changing the Status

| Change | What happens |
| --- | --- |
| **Pending** to **Active** | The payment date is set to now and the plugins run (user groups, newsletters and so on). For offline payments, the start and end dates move forward by the number of days since the record was created (unless the plan has a fixed expiration date). The subscriber and the administrators receive the **Subscription Approved** emails. |
| **Expired** (or other) to **Active** | The plugins run and the payment date is set if empty. No approved email is sent. |
| **Active** to any other status | The expiration plugins run. For example, the user is removed from the plan's Joomla groups, or the account is blocked if you enabled that in the [System - Membership Pro](/plugins/system-membership-pro) plugin. No email is sent. |

### Refund or Cancel a Recurring Subscription

Two more buttons can appear in the toolbar of a saved record. Both depend on the payment plugin of the record.

- **Cancel subscription** stops future payments of a recurring subscription at the payment gateway. See [Cancel a Recurring Subscription](/subscriptions-management/cancel-recurring-subscription).
- **Refund** returns the payment through the gateway and sets the status to **Cancelled-Refunded**. See [Refund a Subscription](/subscriptions-management/refund-subscription).

### Recurring Payment Amounts

If you change the amount of a recurring payment at your gateway, you can store the new amount on the subscription so that later renewal records show it.

1. Go to **Membership Pro -> Configuration**, **General** tab, **Subscription Settings**, and set **Enable Editing Recurring Payment Amount** to **Yes**. The default is **No**.
2. Open a saved record of a recurring plan. Use the first record of the recurring payment. For Offline Payment, use the member's most recent record.
3. In **Recurring Payment Amounts**, enter **Regular Amount**, **Regular Discount Amount**, **Regular Tax Amount**, and **Regular Gross Amount**. **Regular Payment Processing Fee** is also shown if the subscription has such a fee. If you leave **Regular Gross Amount** empty, it is calculated from the other amounts.
4. Click **Save**.

Membership Pro uses these amounts for the next renewal records when **Regular Amount** is greater than zero.

>>>>>> This does not change what the payment gateway charges. Change the amount at the gateway first. To update all subscriptions of a plan at once, see [Update Recurring Payment Amount](/tools#update-recurring-payment-amount).

## Delete a Subscription

Select the records on the [Subscriptions](/subscriptions-management/manage-subscriptions) screen and click **Delete**. The subscriber's Joomla account is not deleted unless the [Delete User Account](/plugins/delete-user-account) plugin is enabled.
