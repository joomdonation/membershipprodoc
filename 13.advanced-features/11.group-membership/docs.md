---
title: 'Group Membership'
taxonomy:
    category:
        - docs
---

Group Membership lets one person buy a plan and then add other people to it. The buyer becomes the **group admin** and manages the **group members** from the front end. Use it for teams, families, schools or companies that buy several seats at once.

## How It Works

- Group members get the same access as the group admin: the same Joomla user groups, so they see the same restricted content. Only the group admin can add and remove members.
- When the group admin's subscription is activated or renewed, the subscriptions of all group members are activated and given the same end date.
- When the group admin's subscription expires, the subscriptions of all group members expire too.
- When the group admin upgrades to another group plan, the members move to the new plan.
- The number of members a group admin can add is either fixed by the plan or chosen by the group admin when they subscribe (see below).

## Enable Group Membership for a Plan

The maximum number of members is either fixed or taken from a custom field the group admin fills in. Edit the plan. In the **Basic Information** tab, the **Group Membership** section (right-hand column) has these settings:

- **Number Members Type**: choose **Fixed Number** or **From Custom Field**.
- **Max Number Of Group Members**: shown for **Fixed Number**. The maximum number of members the group admin can add.
- **Number Members Field**: shown for **From Custom Field**. The custom field that holds the maximum number of members.

### Let the Group Admin Choose the Number of Members

1. Create a custom field in which the subscriber chooses or enters the number of members. Usually this is a custom fee field, so that the price depends on the group size. Use a **List** or **Text/Number** field. See [custom fee fields](/basic-setup/custom-fields/custom-fee-fields).
2. Edit the plan, set **Number Members Type** to **From Custom Field**, and select the field in **Number Members Field**.
3. Save the plan.

## Enable the Plugin and Set Its Options

Group Membership needs the plugin **Membership Pro - Group Membership Plugin**. Enable it in **System -> Plugins**, then open it to set:

- **Exclude User Groups**: Joomla user groups that group members must not receive. By default, group members get the same user groups as the group admin, except the groups selected here. Default **Administrator** and **Super Users** (IDs 7 and 8), as a safeguard.
- **Show Group Members On Profile Page**: if **Yes**, the group admin sees a list of their group members in the user profile. Default **No**.

## Let the Group Admin Manage Members

Create a menu item of type **Manage Group Members** (Membership Pro). A group admin who logs in and opens it can:

- **Add** a member by entering their details.
- **Edit** and **Delete** members.
- **Export members** to a file.
- **Invite members** by email (see below).

The menu item has two options: **Intro Text**, and **Show button to allow group admin to click on to invite members**.

### Show the Menu Item Only to Group Admins

To keep the menu item hidden from other users, use a Joomla access level.

1. Create a Joomla user group named **Group Admin**, as a child of **Registered**. Note its ID.
2. Create an access level named **Group Admin** that contains only that group.
3. Edit the plan and add the **Group Admin** user group to the groups assigned when a user subscribes.
4. Edit the **Membership Pro - Group Membership Plugin** and add the **Group Admin** group to **Exclude User Groups**. This stops group members from being added to that group, so they cannot see the menu item.
5. Edit the **Manage Group Members** menu item and set its **Access** to **Group Admin**.

## Invite Members by Email

On the Manage Group Members page, the group admin clicks **Invite Members**, enters the email addresses (one per line) and sends an invitation. The message text is pre-filled from the invitation message you set in **Membership Pro -> Emails & Messages**, in the **Group Membership Message** tab (subject: **Default Join Group Invitation Email Subject**, body: **Default Join Group Invitation Email Message**). The body must contain the `[JOIN_GROUP_LINK]` tag, which becomes the link members click to join the group. `[PLAN_TITLE]` is also available.

## Let Members Join with a Link

Since version 2.22.1, instead of adding every member, the group admin can send a join link and let each member fill in their own details.

1. Create a hidden menu item of type **Join Group**. It is used only to build the link, so do not show it to visitors.
2. Insert the `[JOIN_GROUP_LINK]` tag into the email sent to subscribers when they sign up for the plan. The tag is replaced with the join link.
3. Optional: in **Membership Pro -> Configuration**, **General** tab, **Group Membership** section, enable **Show Join Group Link**, so group admins see the **Join Link** for their group plans in the **My Subscriptions** tab of the user profile.
4. Adjust the group emails in **Membership Pro -> Emails & Messages** if needed: the new group member email, the email sent to a user who joins, and the notification sent to the group admin when someone joins.

When a group admin subscribes, they receive an email with the join link, which they can forward to their members.
