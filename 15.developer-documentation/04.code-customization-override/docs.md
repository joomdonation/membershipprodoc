---
title: 'Code Customization (override)'
---

Starting with version 2.6.4, Membership Pro lets you override its helper methods and its controller, model and view classes. Your overrides are stored in separate `override` folders, so updating the extension does not remove them.

The override class name is the original class name with `Override` inserted after the class prefix (`OSMembershipHelper`, `OSMembershipController`, `OSMembershipModel`, `OSMembershipView`). Membership Pro finds the class through its autoloader and uses it instead of the original, so you only need to create the file.

>>>>> After you override a method, you maintain it. When you update Membership Pro, compare the original method with your copy to pick up fixes and changes.

## Override Static Methods (Helper Classes)

Helper classes are in `components/com_osmembership/helper`. A static helper method can be overridden if Membership Pro calls it through `OSMembershipHelper::callOverridableHelperMethod()` or checks it with `OSMembershipHelper::isMethodOverridden()`. These methods can be overridden:

| Helper class | Override class | Override file | Overridable methods |
|---|---|---|---|
| `OSMembershipHelper` | `OSMembershipHelperOverrideHelper` | `helper/override/helper.php` | `buildTags`, `calculateSubscriptionFee`, `calculateTaxRate`, `canSubscribe`, `convertAmountToUSD`, `formatInvoiceNumber`, `generateInvoicePDF`, `generateSubscriptionsInvoices`, `generateSubscriptionsPDF`, `getContentRestrictedMessages`, `getFieldSuffix`, `getLanguages`, `getMembershipId`, `getRestrictionRedirectUrl`, `getSubscriptionInvoiceOutput`, `needToCreateInvoice`, `setupMultilingual` |
| `OSMembershipHelperMail` | `OSMembershipHelperOverrideMail` | `helper/override/mail.php` | `sendEmails`, `sendMembershipRenewalEmails`, `sendMembershipUpgradeEmails`, `sendMembershipApprovedEmail`, `sendSubscriptionPaymentEmail`, `sendSubscriptionCancelEmail`, `sendProfileUpdateEmail`, `sendNewGroupMemberEmail`, `sendOfflineRecurringEmail`, `sendReminderEmails`, `sendRequestPaymentEmail`, `sendSubscriptionEndEmails`, `sendJoinGroupMembershipInvite` |
| `OSMembershipHelperSubscription` | `OSMembershipHelperOverrideSubscription` | `helper/override/subscription.php` | `calculateOnetimeSubscriptionFee`, `calculateRecurringSubscriptionFee`, `calculateSubscriptionTaxRate`, `calculateProratedUpgradePrice`, `disableFreeTrialForPlan`, `generateMemberCard`, `generatePlanMemberCard`, `getDurationText`, `getRenewOptions`, `getSubscriptionCoupon`, `getUpgradeRules`, `getUserSubscriptionsInfo`, `processUpgradeMembership` |
| `OSMembershipHelperJquery` | `OSMembershipHelperOverrideJquery` | `helper/override/jquery.php` | `validateForm` |
| `OSMembershipHelperData` | `OSMembershipHelperOverrideData` | `helper/override/data.php` | `excelExport` |

>>>>> Other helper methods are not overridable. To customize them, override the method that calls them, or use a plugin event instead (see [Develop Membership Pro plugin](/developer-documentation/dev-plugin)).

To override a method:

1. Create the folder `override` inside `components/com_osmembership/helper`.
2. Create a PHP file in that folder with the same name as the helper file: `helper.php`, `mail.php`, `subscription.php`, `jquery.php` or `data.php`.
3. Add a class to the file. The class name is the original class name with `Override` inserted after `OSMembershipHelper`, and it extends the original class:

```php
defined('_JEXEC') or die;

class OSMembershipHelperOverrideHelper extends OSMembershipHelper
{
}

class OSMembershipHelperOverrideMail extends OSMembershipHelperMail
{
}

class OSMembershipHelperOverrideSubscription extends OSMembershipHelperSubscription
{
}
```

Each class goes in its own file. They are shown together here for brevity.

4. Copy the original code of the method you want to change into your class, keeping the same signature (`public static function`), and customize it. Your class extends the original class, so you can call its public and protected methods.

See the skeleton at [https://github.com/joomdonation/osmembership-override-skeleton/tree/master/helper/override](https://github.com/joomdonation/osmembership-override-skeleton/tree/master/helper/override).

## Override a Controller Method

1. Create the folder `override` inside `components/com_osmembership/controller` (or inside `administrator/components/com_osmembership/controller` to override a backend controller).
2. Create a PHP file in that folder with the same name as the original controller file, for example `register.php`, `coupon.php` or `subscription.php`.
3. Add a class that extends the original class. The class name is the original name with `Override` inserted after `OSMembershipController`:

```php
/**
 * OSMembershipControllerOverrideRegister class
 *
 * This class is used to show you how to override a controller class in Membership Pro.
 */
class OSMembershipControllerOverrideRegister extends OSMembershipControllerRegister
{

}
```
4. Copy the original code of the method you want to change into your class and customize it. Your class extends the original, so you can call its public and protected methods.

See [https://github.com/joomdonation/membershippro-override-skeleton/blob/master/controller/override/register.php](https://github.com/joomdonation/membershippro-override-skeleton/blob/master/controller/override/register.php) for a sample controller override.

## Override a Model Method

1. Create the folder `override` inside `components/com_osmembership/model` (or inside `administrator/components/com_osmembership/model` to override a backend model).
2. Create a PHP file in that folder with the same name as the original model file, for example `register.php`, `plans.php` or `categories.php`.
3. Add a class that extends the original class. The class name is the original name with `Override` inserted after `OSMembershipModel`:

```php
/**
 * OSMembershipModelOverrideRegister class
 *
 * This class is used to show you how to override a model class in Membership Pro.
 */
class OSMembershipModelOverrideRegister extends OSMembershipModelRegister
{

}
```
4. Copy the original code of the method you want to change into your class and customize it. Your class extends the original, so you can call its public and protected methods.

See [https://github.com/joomdonation/osmembership-override-skeleton/blob/master/model/override/register.php](https://github.com/joomdonation/osmembership-override-skeleton/blob/master/model/override/register.php) for a sample model override.

## Override a View Class

This overrides the PHP class of a view (usually `html.php`). To change the HTML output only, use a [template override](/developer-documentation/customize-layout) instead.

1. Create the folder `override` inside `components/com_osmembership/view` (or inside `administrator/components/com_osmembership/view` to override a backend view).
2. Inside it, create a folder named after the view, for example `register`, `subscriptions` or `profile`.
3. Create a PHP file in that folder with the same name as the original view file, usually `html.php`.
4. Add a class that extends the original class. The class name is the original name with `Override` inserted after `OSMembershipView`:

```php
/**
 * Class OSMembershipViewOverrideRegisterHtml
 *
 * This class is used to show you how to override a view class in Membership Pro.
 */
class OSMembershipViewOverrideRegisterHtml extends OSMembershipViewRegisterHtml
{
}
```
5. Copy the original code of the method you want to change into your class and customize it. Your class extends the original, so you can call its public and protected methods.

See [https://github.com/joomdonation/osmembership-override-skeleton/blob/master/view/override/register/html.php](https://github.com/joomdonation/osmembership-override-skeleton/blob/master/view/override/register/html.php) for a sample view override.
