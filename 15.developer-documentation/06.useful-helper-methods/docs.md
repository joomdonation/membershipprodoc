---
title: 'Useful Helper Methods'
published: true
---

Use these helper methods when you integrate your own code with Membership Pro. They are static methods of `OSMembershipHelperSubscription`, so you don't need to create an object.

If your code runs outside Membership Pro (for example in a module, a plugin of another extension or a standalone script), load the Membership Pro classes first:

```php
require_once JPATH_ADMINISTRATOR . '/components/com_osmembership/loader.php';
```

## Get IDs of Active Plans of a User

```php
// IDs of the active plans of the current logged-in user
$planIds = OSMembershipHelperSubscription::getActivePlanIdsForUser();

// IDs of the active plans of the user with ID 100
$planIds = OSMembershipHelperSubscription::getActivePlanIdsForUser(100);
```

Signature: `getActivePlanIdsForUser($userId = 0, $excludes = [])`. Pass an array of subscription record IDs in `$excludes` to ignore those subscriptions. It returns an array of plan IDs.

## Get Active Subscriptions of a User

```php
$subscriptions = OSMembershipHelperSubscription::getUserActiveSubscriptions(100);
```

Returns the active subscription records of the user (rows of the `#__osmembership_subscribers` table), ordered by end date.

## Get Data of a Subscription

```php
$data = OSMembershipHelperSubscription::getSubscriptionData(100);

echo $data['first_name'];
echo $data['last_name'];
echo $data['name_of_certain_field'];
```

Returns an array with the values of all core and custom fields of the subscription record.

## Get the Value of a Custom Field

### From a specific subscription

```php
$id         = 100; // ID of a subscription record
$fieldId    = 30;  // ID of the custom field (non-core field)
$fieldValue = OSMembershipHelperSubscription::getFieldValue($id, $fieldId);
```

### From the first or last subscription of a user

Core fields (such as `first_name`, `email` or `city`) are stored in the subscription record and are identified by name. Custom fields are identified by field ID.

```php
$userId = 100;
$planId = 0; // Optional. Set it to a plan ID to only look at subscriptions of that plan

// Core field, first subscription of the user
$value = OSMembershipHelperSubscription::getFirstCoreFieldValue($userId, 'first_name', $planId);

// Core field, last subscription of the user
$value = OSMembershipHelperSubscription::getLastCoreFieldValue($userId, 'first_name', $planId);

// Custom field, first subscription of the user
$fieldId = 30;
$value   = OSMembershipHelperSubscription::getFirstFieldValue($userId, $fieldId, $planId);

// Custom field, last subscription of the user
$value = OSMembershipHelperSubscription::getLastFieldValue($userId, $fieldId, $planId);
```

## Create a Subscription for a User

```php
require_once JPATH_ADMINISTRATOR . '/components/com_osmembership/loader.php';

$data = [
	'plan_id'    => $planId,
	'user_id'    => $userId,
	'first_name' => $firstName,
	'last_name'  => $lastName,
	'email'      => $email,
	// Add any other core or custom field here
];

/* @var OSMembershipModelApi $model */
$model = MPFModel::getTempInstance('Api', 'OSMembershipModel');

$row = $model->store($data);

if (is_array($row))
{
	// The data is not valid. $row contains the error messages
}
```

On success, `store()` returns the saved subscription record. If the user already has a subscription for the plan, the new subscription is treated as a renewal. By default, the subscription is created as **Active**. To create a pending subscription, pass `'published' => 0` in `$data`. See [API Basic](/developer-documentation/api-basic) for the other values you can pass, such as dates and amounts.
