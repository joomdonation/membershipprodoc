---
title: 'Display Members List'
media_order: 'view_members_permission.png,members_list_default.png,members_list_columns.png,members-map.png'
taxonomy:
    category:
        - docs
---

Membership Pro can display subscribers from one or all plans on the frontend. You control which user groups can see the list and which fields are shown.

## Set the Permission

1. Go to **Membership Pro -> Configuration** (or any Membership Pro screen) and click **Options** in the toolbar.
2. Select the user group that may view the list, for example **Public**.
3. Set **View Members** to **Allowed**, then save.

Joomla permissions are inherited: child groups of the group you allow (Registered, Editor and so on) get the permission too.

![View Members Permission](view_members_permission.png)

## Create the Menu Item

1. Go to **Menus**, open your menu and click **New**.
2. Click **Select** next to **Menu Item Type**, then choose **Membership Pro -> Members List** or **Members List Columns Layout**.
3. Set the options below, then save.

Users who do not have the **View Members** permission cannot open the page.

![Members List Default Layout](members_list_default.png)

![Members List Columns Layout](members_list_columns.png)

## Menu Item Options

Besides the common Joomla menu item options, both menu item types have these options:

- **Select Plan**: show members of this plan only. If empty, members of all plans are shown.
- **Plans**: show members of the plans you select.
- **Exclude Plans**: do not show members of these plans.
- **Member Type**: **Both** (default), **Group Admins Only** or **Group Members Only**. This applies to group membership plans.
- **Show Plan Filter**: show a plan dropdown so visitors can filter the list. Default **No**.
- **Show Link To Member Detail Page**: link member names to a page with the member's details. Default **No**.
- **Show Username**: default **No**.
- **Show Membership ID**: default **No**.
- **Show Profile Avatar**: default **No**. Use it only if you enable avatars in **Membership Pro -> Configuration** (**Enable Profile Avatar**).
- **Show Plan Column**: show the member's plan. Default **Yes**.
- **Show Subscription Date Column**: show the date the member signed up. Default **Yes**.
- **Show Subscription End Date**: show the expiry date. Default **No**.
- **Subscription Status**: show only members with this status: **All** (default), **Pending**, **Active** or **Expired**.
- **Hide Empty Fields**: do not show fields the member left empty. Default **No**.
- **Sort By**: a profile field, **Register Date** (default), **Membership ID** or **Random**.
- **Sort Direction**: **ASC** or **DESC** (default).
- **Number Members**: members per page. Leave empty to show all.
- **Intro Text**: text shown at the top of the page.

The columns layout also has:

- **Number Columns**: default **3**.
- **Min Height**: minimum height of each member box.

### Members Data SQL Filter

- **Filter Fields**: fields visitors can use to filter the list.
- **SQL Command**: an SQL condition that limits the members shown, for example `tbl.id IN (SELECT subscriber_id FROM #__osmembership_field_value WHERE field_id=20 AND field_value='ABC')`. Use it only if you know SQL.

## Choose Which Fields Are Shown

To show a custom field in the list, go to **Membership Pro -> Custom Fields**, edit the field and set **Show On Members List** to **Yes**.

Members can hide themselves from the list if you enable **Enable Select Show/Hide On Members List** in **Membership Pro -> Configuration**.

## Display Members on a Map

You can show members on a map above the list.

1. In the menu item, open the **Members Map Options** tab and set **Show Members Map** to **Yes**.
2. Edit the **System - Membership Pro** plugin and set **Calculate Coordinates** to **Yes**. Coordinates are then calculated when a subscription is created or updated.
3. Existing subscriptions have no coordinates. Create and enable the [Calculate Subscribers Coordinates](/scheduled-tasks/calculate-subscribers-coordinates) scheduled task to fill them in.

Only members with coordinates appear on the map. Map options (all shown when **Show Members Map** is **Yes**):

- **Map Provider**: **OpenStreetMap**.
- **Map Height**: default `400px`.
- **Map Max Zoom**: 1 to 19, default **12**.
- **Zoom With Mouse Wheel**: default **Yes**.
- **Map Tile URL**: optional HTTPS tile server URL. Leave empty to use OpenStreetMap.
- **Enable Marker Clustering**: group nearby markers. Default **No**.
- **Show Home Control**, **Show Fullscreen Control** (default **Yes**) and **Show Scale Control** (default **No**).
- **Custom Marker Icon**, **Marker Icon Width** and **Marker Icon Height** (default 32 each).
- **Popup Max Width**: default **300**.

![Members map](members-map.png "Members map")
