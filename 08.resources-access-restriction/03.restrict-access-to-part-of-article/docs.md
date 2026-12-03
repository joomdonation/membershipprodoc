---
title: 'Restrict access to part of article'
---

Use this method to show part of an article to everyone (for example the introduction) and hide the rest from visitors who do not have the right subscription. The hidden part is replaced by a message that invites them to subscribe.

You can also use it to show text only to people who are **not** subscribed, for example a promotional text.

## How It Works

1. Subscribers with an active subscription to one of the plans you choose see the whole article.
2. Everyone else sees the unprotected part of the article. The protected part is replaced by the **Content Restricted Message**.

## Set Up

1. Go to **System -> Plugins**, find **Content - Membership Pro Content Restriction** and enable it.
2. Edit the article and wrap the text you want to protect in the tag below:

```
{mprestriction ids="1"}The text you want to protect{/mprestriction}
```

The `ids` value decides who can see the text:

| `ids` value | Who can see the text |
|-------------|----------------------|
| `ids="1"` | Subscribers with an active subscription to the plan with ID 1. |
| `ids="1,3"` | Subscribers with an active subscription to plan 1 **or** plan 3. |
| `ids="*"` | Subscribers with an active subscription to any plan. |
| `ids="!1"` | Everyone who does **not** have an active subscription to plan 1. |
| `ids="!1,2,3"` | Everyone who has no active subscription to plan 1, 2 or 3. |
| `ids="!*"` | Everyone who has no active subscription to any plan. |

Plan IDs are shown in the **ID** column of **Membership Pro -> Plans**.

## Plugin Settings

- **Redirect URL**: the page used for the `[SUBSCRIPTION_URL]` link in the restriction message. Leave it empty and Membership Pro picks the plans page automatically.

## Change the Restriction Message

The text that replaces the hidden part is the **Content Restricted Message**. Go to **Membership Pro -> Emails & Messages**, open the **General Messages** tab and edit **Content Restricted Message**. You can use these tags:

- `[SUBSCRIPTION_URL]`: link to the plans page, or to the page set in **Redirect URL**.
- `[PLAN_TITLES]`: titles of the plans listed in `ids`.

To list the plans in the message, enable the [Content - Membership Plans](/plugins/content-membership-plans) plugin and add a tag such as `{membershipplans ids="1,3"}` to the message. Use the actual plan IDs: the `[PLAN_IDS]` tag is not replaced by this plugin.

## Notes

- Super administrators always see the whole article.
- Text protected with a `!` rule is simply hidden when the visitor does not match. No message is shown.
- The plugin processes the tag wherever Joomla content plugins run on the frontend, not only in articles.
