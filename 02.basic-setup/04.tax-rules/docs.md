---
title: 'Tax Rules'
taxonomy:
    category:
        - docs
media_order: 'tax-rules.png,new-tax-rule.png'
---

Tax rules define the tax rate Membership Pro adds to a subscription. You can set different rates by plan, country and state. If no tax rule matches, no tax is charged.

## Open the Tax Rules Page

Use any of these ways:

1. Go to **Components -> Membership Pro -> Tax Rules**.
2. Open the Membership Pro dashboard and click the **Tax Rules** icon.
3. On any Membership Pro page, go to **Setup -> Tax Rules**.

![Tax Rules list](tax-rules.png "Tax Rules list")

## Add a Tax Rule

Click **New** in the toolbar, fill in the form and save.

![Add New Tax Rule](new-tax-rule.png "Add New Tax Rule")

| Setting | Description |
| ------- | ----------- |
| **Plan** | The plan the rule applies to, or **All Plans**. |
| **Country** | The country the rule applies to, or **All**. |
| **State** | The state the rule applies to, or **N/A**. The list offers states only for the United States, Canada, India and Spain, and only if those countries are published in **Countries** and have states in **States**. |
| **Tax Rate** | The tax rate as a percentage, for example `20` for 20%. Enter `0` to charge no tax. |
| **VIES Reg** | Shown only when your **Default Country** (in **Membership Pro -> Configuration**) is an EU country and an **EU VAT Number Field** is selected. **Yes**: the rule applies to subscribers who entered a valid EU VAT number. **No**: the rule applies to subscribers who did not enter one, or entered an invalid one. |
| **Published** | Only published rules are used. |

## How Membership Pro Picks a Rule

When a visitor selects a plan, country and state on the subscription form, Membership Pro looks for a published rule like this:

1. **Rules for the selected plan** are checked first. If none of them matches the subscriber's country and state, rules set to **All Plans** are checked.
2. Within a group of rules, a rule matches if its country is the subscriber's country or **All**, and its state is the subscriber's state or **N/A**. The most specific match wins: a rule with the subscriber's state beats one with **N/A**, and a rule with the subscriber's country beats one with **All**.
3. If nothing matches, the tax rate is 0.

If the subscriber has not chosen a country, Membership Pro uses the **Default Country** from the configuration. If the subscriber has not chosen a state, only rules with state **N/A** are considered.

## Common Setups

- **No tax**: unpublish or delete all tax rules.
- **One flat rate**: create one rule with **Plan** = **All Plans**, **Country** = **All**, **State** = **N/A** and your rate.
- **A different rate for one plan**: create a rule for **All Plans** with the standard rate, and a second rule for that plan with its own rate.
- **A different rate for one country**: create a rule with **Country** = **All** and the standard rate, and a second rule for that country.
- **Different rates by state**: create a rule for the country with **State** = **N/A**, and one rule for each state that has its own rate.

## EU VAT Rules

For EU sellers, Membership Pro can create the tax rules for all EU countries and remove VAT for subscribers with a valid VAT number.

1. Go to **Membership Pro -> Configuration** and set **Default Country** (General tab) to your country.
2. Go to **Membership Pro -> Custom Fields**, create a text field where subscribers enter their VAT number, and publish it.
3. In **Membership Pro -> Configuration**, open the **EU VAT Settings** tab and select that field in **EU VAT Number Field**.
4. Go to **Tools -> Build EU Tax Rules** and confirm.

>>>>>> **Build EU Tax Rules** deletes all existing tax rules before it creates the new ones. Note down any custom rules first.

The tool creates one rule per EU country for all plans, using that country's standard VAT rate, with **VIES Reg** set to **No**. For your own country it also creates a rule with **VIES Reg** set to **Yes**. The result:

- A subscriber without a valid VAT number pays the VAT rate of their own country.
- A subscriber from your country pays your local VAT even with a valid VAT number.
- A subscriber from another EU country with a valid VAT number matches no rule, so pays no tax (reverse charge).

Membership Pro checks the VAT number online. If the VAT number does not start with the country code, Membership Pro adds the code of the selected country before checking it. The **EU VAT Settings** tab has these options:

- **EU VAT Number Validation Provider**: the service used to validate numbers. The EU web service is the default. Switch to the vatcomply.com API if the EU service is down.
- **Always Show VAT Number Field**: show the field whatever country is selected. By default it is shown only for EU countries.
- **Hide VAT Number Field For Home Country**: hide the field for subscribers from your **Default Country**.
- **Block Subscription If VAT Number Is Invalid**: refuse the subscription when the entered VAT number is invalid.
