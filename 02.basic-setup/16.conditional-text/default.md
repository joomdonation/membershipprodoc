---
title: 'Conditional Text'
---

Starting with version 2.23.0, Membership Pro can show a block of text only when a tag has a given value. Use it to send different wording to new subscribers and renewals, or to show a note only on pending subscriptions, without creating separate messages.

## Syntax

```
{mpShowText [TAG]=value}Text to show{/mpShowText}
```

Membership Pro replaces `[TAG]` with its real value, then compares it with the value you typed. If the condition is true, it shows the text. If not, the whole block is removed. The text can span several lines and can contain HTML.

Conditional text works in:

- Emails (the final email body)
- The subscription complete (thank you) message
- Invoices and PDF output, such as membership cards

>>>>> Use the same tags you use in [Emails & Messages](/basic-setup/emails-messages). Tags are replaced before the condition is checked.

## Operators

| Operator | Meaning |
|---|---|
| `=` | Equal |
| `~` | Not equal |
| `>` or `gt` | Greater than |
| `<` or `lt` | Less than |

The operators `>` and `<` compare numbers. Spaces around the tag and the value are ignored.

## Examples

Show text to one person:

```
{mpShowText [FIRST_NAME]=Tuan}This text is shown if the first name is Tuan.{/mpShowText}
```

Show text depending on the subscription status (`0` = Pending, `1` = Active):

```
{mpShowText [PUBLISHED]=0}Your subscription is pending until we receive your payment.{/mpShowText}
{mpShowText [PUBLISHED]=1}Your subscription is active.{/mpShowText}
```

Show text for one plan only (use the plan ID):

```
{mpShowText [PLAN_ID]=3}This text is shown only for the plan with ID 3.{/mpShowText}
```

Show text depending on the type of subscription. `[ACT]` is `subscribe` for a new subscription, `renew` for a renewal, or `upgrade` for an upgrade:

```
{mpShowText [ACT]=renew}Thank you for renewing your membership.{/mpShowText}
{mpShowText [ACT]=upgrade}Thank you for upgrading your membership.{/mpShowText}
{mpShowText [ACT]=subscribe}Welcome to our membership!{/mpShowText}
```

Use several lines:

```
{mpShowText [ACT]=renew}
Thank you for renewing your membership.
{/mpShowText}
```

Show text for everyone except one plan:

```
{mpShowText [PLAN_ID]~3}This text is hidden for the plan with ID 3.{/mpShowText}
```
