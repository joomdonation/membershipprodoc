---
title: 'Enable Account Automatically'
---

To activate user accounts automatically, create the Joomla user account only when the membership is active, and turn off the activation email. Users can then log in as soon as their payment completes, without activating their account first.

1. Go to **Membership Pro -> Configuration**, and open the **User Registration Settings** section. Set:
    - **Only Create User Account When Membership Active/Approved**: **Yes**
    - **Send Activation Email**: **No**
2. Go to **Users -> Manage**, click **Options** in the toolbar, and set **New User Account Activation** to **Self**.

With this setup, when a user signs up for a plan and completes payment, Membership Pro creates the user account and enables it automatically. The user does not need to activate the account before logging in.

>>>>>> If you turn on **Only Create User Account When Membership Active/Approved**, no user account is created until the membership is active or approved. Users who sign up for a plan that needs approval must wait for approval before they can log in.
