---
title: 'Schedule (Drip-Feed) Content plugin'
---

Drip-feed content releases articles, pages or files to subscribers gradually, based on how long they have been subscribed to a plan. For example, a new subscriber can read the first three articles on day 0, two more articles after 7 days, and so on.

Membership Pro has four scheduling plugins, one for each type of content. Enable the ones you need.

| Plugin | Schedules |
|--------|-----------|
| **System - Membership Schedule Content** | Joomla articles |
| **System - Membership Schedule Documents** | Downloadable files |
| **System - Membership Schedule K2 Items** | K2 items (requires K2) |
| **System - Membership Schedule SPPageBuilder** | SP Page Builder pages (requires SP Page Builder) |

## How It Works

- Each scheduled item has a **Number Days** value: the number of days after the subscription start date on which the item becomes available. Use **0** to release it immediately.
- The count starts at the start date of the user's earliest subscription to the plan. If the user renews, the count continues from the original start date.
- Items stay available after the subscription expires, once their release day has passed.
- An article, K2 item or page that is scheduled for a plan is locked for everyone who is not eligible, including users who are not subscribed. Administrators with the **core.admin** permission are never locked out. Guests are sent to the login page.
- Content that is not scheduled in any plan is not affected.

## Set Up Scheduled Articles

1. Go to **System -> Plugins**, find **System - Membership Schedule Content** and enable it.
2. Go to **Membership Pro -> Subscription Plans** and edit a plan. Open the **Schedule Content Manager** tab.
3. For each row, select an **Article** and enter its **Number Days**. Rows with no article are ignored, and rows you remove are deleted when you save.
4. Save the plan.

![Schedule content tab of a plan](schedule_content_setup.png "Schedule content setup")

Subscribers see the schedule in the **My Schedule Content** tab of their [user profile](/frontend-items/user-profile). Articles they can already read are links. Articles not yet released show a **Locked** label, and the **Accessible From** column shows the date they unlock.

![My Schedule Content tab](profile-schedule-content.png "My Schedule Content in the profile")

If a user opens a locked article directly, the plugin shows the error "This is a schedule content article and locked at the moment" (HTTP 403), or redirects the user to the page you set in **Redirect Menu Item**.

### Settings of the Schedule Content Plugin

- **Number New Articles Each Time**: how many empty rows the plan form shows for adding new articles. Default **5**.
- **Release Articles Older Than X Days**: articles whose publish date (or creation date, if there is no publish date) is older than this number of days are free for everyone. Default **0**, which disables the option. Use it to release your back catalogue and schedule only new articles.
- **Open The Article**: whether links in the profile open in a **new Window** or the **same Window**. Default **On new Window**.
- **Redirect Menu Item**: the menu item to redirect users to when they open a locked article. Leave it empty to show the error instead. The redirect applies to multilingual sites.
- **Show On Frontend**: if **Yes**, the tab is also available on the frontend plan add/edit form. Default **No**.

## Set Up Scheduled Documents

1. Enable **System - Membership Schedule Documents**.
2. Upload the files to the folder `media/com_osmembership/scheduledocuments` on your server, for example by FTP.
3. Edit the plan and open the **Schedule Documents** tab. Select a **Document** and enter its **Number Days** for each row. Save the plan.

Subscribers see the files in a **Schedule Documents** tab in their profile, and can download a file once its release day has passed.

The plugin has two settings: **Number New Documents Each Time** (default **5**) and **Show On Frontend** (default **No**).

## Set Up Scheduled K2 Items and SP Page Builder Pages

Enable **System - Membership Schedule K2 Items** or **System - Membership Schedule SPPageBuilder**, then edit the plan. The plan form gets a **Schedule K2 Items Manage** or **Schedule SP Page Builder Pages Manager** tab, which works like the article tab. Their settings are:

- **K2 Items plugin**: **Number New K2 Items Each Time** (default **10**), **Release K2 Items Older Than X Days** (default **0**) and **Show On Frontend**.
- **SP Page Builder plugin**: **Number New Pages Each Time** (default **5**), **Release Pages Older Than X Days** (default **0**), **Open The Page** (new or same window) and **Show On Frontend**.
