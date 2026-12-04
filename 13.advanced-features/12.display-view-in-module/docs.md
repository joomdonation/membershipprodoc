---
title: 'Display View In Module'
---

Membership Pro normally shows its pages through menu items. The **Membership Pro View** module lets you show one of those pages inside a module position instead, for example the plans list in a sidebar or the subscription form on your home page. You can display any Membership Pro view that has a menu item type, such as Categories, Plans List, Subscription Form, User Profile, Members List, Subscription History, Renew Membership and Upgrade Membership.

## Set Up the Module

1. Create a menu item for the view you want to display and configure its options. If you do not want it in your site navigation, put it in a menu that is not shown on the site, or use a hidden menu item.
2. Go to **Content -> Site Modules**, click **New**, and select **Membership Pro View**.
3. In **Menu Item**, select the menu item you created. The list shows only the menu items of Membership Pro.
4. Choose a position, set the menu assignment and publish the module.

The module renders the view using the options of the selected menu item. It also has the usual **Module Class Suffix** setting.

>>>>> The module shows nothing if no menu item is selected, or if Membership Pro is not installed. Pagination links inside the module use the `start` and `limitstart` URL parameters.
