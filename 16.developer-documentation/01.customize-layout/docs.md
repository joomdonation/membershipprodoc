---
title: 'Customize Layouts'
taxonomy:
    category:
        - docs
---

Use template overrides and the **Custom CSS** option to change how Membership Pro pages look without losing your changes when you update the extension.

## Add CSS

Do not edit the extension's CSS files. Go to **Membership Pro -> Configuration**, open the **Custom CSS** tab and add your CSS there. Membership Pro saves it to `media/com_osmembership/assets/css/custom.css`, which an update does not overwrite.

## Override a Layout File

Membership Pro looks for layout files in your site template before it uses its own. To override a file:

1. Copy the original layout file from `components/com_osmembership/view/...` (see the table below).
2. Paste it into your template at `templates/YOUR_TEMPLATE/html/com_osmembership/...`. Create the folders if they don't exist.
3. Edit the copy.

If you use a child template, the child template's `html/com_osmembership` folder takes priority over the parent template's.

The general rule is:

| Original file | Override file |
|---|---|
| `components/com_osmembership/view/<view>/tmpl/<layout>.php` | `templates/YOUR_TEMPLATE/html/com_osmembership/<view>/<layout>.php` |
| `components/com_osmembership/view/common/tmpl/<layout>.php` | `templates/YOUR_TEMPLATE/html/com_osmembership/common/<layout>.php` |

Note that the `tmpl` folder is not part of the override path.

### Common Overrides

| Page | Original file | Override file |
|---|---|---|
| Plans list, **Plans List Default Layout** | `view/common/tmpl/default_plans.php` | `html/com_osmembership/common/default_plans.php` |
| Plans list, **Plans List Column Layout** | `view/common/tmpl/columns_plans.php` | `html/com_osmembership/common/columns_plans.php` |
| Plans list, **Pricing Table Layout** | `view/common/tmpl/pricingtable_plans.php` | `html/com_osmembership/common/pricingtable_plans.php` |
| Plans list, **Pricing Table Circle Layout** | `view/common/tmpl/pricingtable_circle_plans.php` | `html/com_osmembership/common/pricingtable_circle_plans.php` |
| Plans list, **Pricing Table Flat Layout** | `view/common/tmpl/pricingtable_flat_plans.php` | `html/com_osmembership/common/pricingtable_flat_plans.php` |
| Categories list, **Categories Accordion** | `view/common/tmpl/accordion_plans.php` | `html/com_osmembership/common/accordion_plans.php` |
| Plan detail page | `view/plan/tmpl/default.php` | `html/com_osmembership/plan/default.php` |
| Subscription form | `view/register/tmpl/default.php` | `html/com_osmembership/register/default.php` |

The plans list layouts share small building blocks that you can override in the same way, for example `buttons.php`, `plan_information.php` and `priceduration.php` in `view/common/tmpl`. The subscription form is split into several files (`default_form.php`, `default_payment_methods.php`, `default_terms_conditions.php` and so on) in `view/register/tmpl`. Override only the file you need to change.

>>>>> After you override a file, Membership Pro stops using the original, so new features added to the original in later versions won't appear in your copy. Compare your copy with the original after each major update.

## Mark a Plan as Recommended

The pricing table layouts can highlight one plan as **Recommended**. Edit the menu item that displays the plans and enter the plan's ID in the **Recommended Plan ID** option. This option is available for the **Pricing Table Layout**, **Pricing Table Circle Layout** and **Pricing Table Flat Layout** menu item types.
