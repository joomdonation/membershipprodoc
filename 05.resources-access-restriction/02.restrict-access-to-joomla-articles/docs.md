---
title: 'Restrict access to Joomla articles'
media_order: 'restrict_messages.png,article-restrictions-setup.png'
visible: true
---

Use this method to restrict Joomla articles, or whole article categories, to subscribers of selected plans. It suits a page that lists many articles (for example a blog or category list showing only the intro text), where only subscribers can open the full article.

## How It Works

When a visitor opens a restricted article:

1. If the visitor has an active subscription to one of the plans allowed to access the article, the article is shown.
2. Otherwise, what happens depends on the **Protection Method** you choose:
   - **Prevent Access to Article Detail Page**: the visitor is redirected to the plans page with a message asking them to subscribe. After subscribing or logging in, they are returned to the article.
   - **Hide fulltext from none subscribers**: the visitor stays on the article page. Only the intro text is shown, followed by the **Content Restricted Message**.

Super administrators are never restricted.

## Set Up

1. Go to **System -> Plugins**, find **System - Membership Pro Articles Restriction** and enable it.
2. Edit a plan. A new tab called **Articles Restriction Settings** appears.
3. In the **Categories** section, select the categories you want. All articles in these categories are restricted to subscribers of this plan.
4. In the **Articles** section, select individual articles to restrict to subscribers of this plan. The form gives you empty rows; use the **+** button to add more.
5. Save the plan.

![Articles restriction settings on the plan form](article-restrictions-setup.png "Articles Restriction Settings tab")

If an article is selected for several plans (directly, or through its category), subscribers of any of these plans can access it.

>>>>> You can also choose the plans from the article itself. Enable the **Content - Membership Restriction** plugin and a **Membership Restriction** tab with a **Plans** field appears on the article edit form. It saves the same restriction data as the **Articles** section of the plan form.

## Plugin Settings

Open **System - Membership Pro Articles Restriction** in **System -> Plugins**.

- **Redirect URL**: the page non-subscribers are sent to. It should list your subscription plans. Leave it empty and Membership Pro finds the best page automatically (the plan page when a single plan gives access, otherwise the plans or categories menu item, filtered to the required plans).
- **Protection Method**: **Prevent Access to Article Detail Page** (redirect) or **Hide fulltext from none subscribers** (show intro text and message). Default **Prevent Access to Article Detail Page**.
- **Display Articles in Profile**: when **Yes**, the [User Profile](/frontend-items/user-profile) shows a **My Articles** tab with the articles the subscriber can access. Default **No**.
- **Allow Search Engine**: **No**, **Yes** or **Show teaser**. **Yes** lets search engine bots see the full content so it can be indexed. **Show teaser** shows the teaser (intro text and message) to the crawlers listed in **Teaser Crawlers** and the normal restriction to everyone else. Default **No**.
- **Teaser Crawlers**: comma separated user-agent names, used when **Allow Search Engine** is **Show teaser**. The default list includes Googlebot, bingbot and the main social network crawlers.
- **Intro Text Limit**: with **Hide fulltext from none subscribers**, if the article has no read more break, only this number of characters of the text is shown. Default **60**.
- **Release Articles Older Than X Days**: articles whose publish date (or created date) is older than this number of days become free for everyone. Enter **0** (default) to disable.
- **Setup Method**: **Advanced** (default) lets you pick articles one by one with an article selector. **Default** lists all published articles grouped by category, with checkboxes (slow on sites with many articles).
- **Show On Frontend**: when **Yes**, the tab also appears on the frontend plan add/edit form. Default **No**.

## Change the Restriction Message

With **Hide fulltext from none subscribers**, the hidden text is replaced by the **Content Restricted Message**. Go to **Membership Pro -> Emails & Messages**, open the **General Messages** tab and edit **Content Restricted Message**. You can use these tags:

- `[SUBSCRIPTION_URL]`: link to the plans page (the **Redirect URL**).
- `[LOGIN_URL]`: link to the Joomla login page, which returns the visitor to the article after login.
- `[PLAN_TITLES]`: titles of the plans that give access, separated by "OR".
- `[PLAN_IDS]`: IDs of the plans that give access, separated by commas.

![Content Restricted Message](restrict_messages.png "Content Restricted Message")

With **Prevent Access to Article Detail Page**, the message shown after the redirect is a fixed text from the language file (you can change it with a Joomla language override of `OS_MEMBERSHIP_ARTICLE_ACCESS_RESITRICTED`).

## Show the Plans in the Message

To list the plans inside the message:

1. Enable the [Content - Membership Plans](/plugins/content-membership-plans) plugin and choose a layout.
2. Add `{membershipplans ids="[PLAN_IDS]"}` to the **Content Restricted Message** where you want the plans to appear.
