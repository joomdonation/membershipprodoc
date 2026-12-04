---
title: 'Create Confirm Email Field'
visible: true
---

Add a second email field to your subscription form so that users retype their email address. This helps catch typing errors. The field must match the email field, and the form rejects the submission if the two values differ.

1. Go to **Membership Pro -> Custom Fields** and click **New**.
2. Set the following options:
    - **Name**: `confirm_email`
    - **Title**: `Confirm Email`, or any label you want, such as `Retype Email`
    - **Type**: **Text**
    - **Validation Rules**: `validate[equals[email]]`. This is the most important setting. Under **Data Filter & Validation**, set the rule so the value must equal the email field. Replace `email` with the name of your email field if it is different.
3. Save the field, and place it after the email field on the form.

>>>>>> The **Validation Rules** value is generated from the options you choose. Only edit it by hand if you know the syntax. For more about field validation, see [Validate Field Data Client Side](/basic-setup/custom-fields/validate-field-data-client-side).
