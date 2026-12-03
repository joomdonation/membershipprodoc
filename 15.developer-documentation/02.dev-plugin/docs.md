---
title: 'Develop Membership Pro plugin'
taxonomy:
    category:
        - docs
---

Membership Pro triggers events at key points of the subscription lifecycle. You can write a Joomla plugin in the `osmembership` plugin group to react to these events. The plugins that ship with Membership Pro (in `plugins/osmembership`) are good examples, for instance the Joomla Groups plugin.

## Plugin Structure

Membership Pro plugins are standard Joomla 4/5 plugins that belong to the `osmembership` group. They use the service provider pattern and subscribe to events by implementing `SubscriberInterface`:

```php
namespace Acme\Plugin\OSMembership\Demo\Extension;

use Joomla\CMS\Plugin\CMSPlugin;
use Joomla\Event\Event;
use Joomla\Event\SubscriberInterface;

defined('_JEXEC') or die;

class Demo extends CMSPlugin implements SubscriberInterface
{
	public static function getSubscribedEvents(): array
	{
		return [
			'onMembershipActive' => 'onMembershipActive',
		];
	}

	public function onMembershipActive(Event $event): void
	{
		/* @var \OSMembershipTableSubscriber $row */
		[$row] = array_values($event->getArguments());

		// Your code here
	}
}
```

- The plugin manifest must use `group="osmembership"` (`<extension type="plugin" group="osmembership">`).
- Each handler receives a single `Joomla\Event\Event` object. Read the arguments with `$event->getArgument('row')`, or with `array_values($event->getArguments())` as the bundled plugins do.
- Events that expect output from plugins (for example `onEditSubscriptionPlan`) collect it in the `result` argument. Add `use MPFEventResult;` to your plugin class and call `$this->addResult($event, $data)`.
- Events that can veto an action (for example `onMPCheckCanSubscribeToPlan`) are checked for a `false` entry in the `result` argument.

## Events

### Plan and category events

| Event | When it is triggered | Arguments |
|---|---|---|
| `onEditSubscriptionPlan` | The plan add/edit form is displayed (backend and frontend). | `row`: the plan (`OSMembershipTablePlan`) |
| `onAfterSaveSubscriptionPlan` | After a plan is saved to the database. | `context`, `row` (`OSMembershipTablePlan`), `data` (array of posted form data), `isNew` (bool) |
| `onPlanChangeState` | Plans are published or unpublished. | `context`, `pks` (array of plan IDs), `value` (new state) |
| `onPlansAfterDelete` | After plans are deleted. | `context`, `pks` |
| `onEditSubscriptionCategory` | The category add/edit form is displayed. | `row`: the category |

`onEditSubscriptionPlan` and `onEditSubscriptionCategory` let you add your own settings tab to the form. Return the tab with `addResult()`:

```php
$this->addResult($event, [
	'title' => 'My Plugin Settings',
	'form'  => $htmlOfTheForm,
]);
```

Save the posted values in `onAfterSaveSubscriptionPlan`, usually into the plan's `params` field:

```php
public function onAfterSaveSubscriptionPlan(Event $event): void
{
	[$context, $row, $data, $isNew] = array_values($event->getArguments());

	$params = new \Joomla\Registry\Registry($row->params);
	$params->set('my_setting', $data['my_setting'] ?? '');
	$row->params = $params->toString();
	$row->store();
}
```

### Subscription lifecycle events

For all events below, `row` is an `OSMembershipTableSubscriber` object. It has all columns of the `#__osmembership_subscribers` table as properties.

| Event | When it is triggered | Arguments |
|---|---|---|
| `onAfterStoreSubscription` | A subscription record is created, before the payment is processed. The subscription is still pending at this point. Also triggered when an admin adds a subscription in the backend, and for new group members. | `row` |
| `onMembershipActive` | A subscription becomes active: payment completes, an admin activates or adds an active subscription in the backend, a subscription is created through the API, or the scheduled task activates a subscription whose start date has arrived. | `row` |
| `onMembershipExpire` | A subscription expires or is deactivated: the scheduled task detects that the end date has passed, an admin unpublishes or deletes it, its plan or user is changed in the backend, it is refunded, or it is replaced by an upgrade. | `row` |
| `onMembershipUpdate` | An admin edits an existing subscription in the backend. | `row` |
| `onSubscriptionUpdate` | Same time as `onMembershipUpdate`, but also gives you the data before and after the change. | `row`, `oldData`, `newData` (profile data arrays) |
| `onSubscriptionAfterSave` | After the backend subscription model saves a subscription. | `context`, `row`, `data`, `isNew` |
| `onSubscriptionChangeState` | Subscriptions are published/unpublished in the backend. | `context`, `pks`, `value` |
| `onSubscriptionAfterDelete` | A subscription is deleted. | `context`, `row` |
| `onSubscriptionsAfterDelete` | Subscriptions are deleted from the backend list. | `context`, `pks` |
| `onAfterCancelRecurringSubscription` | A recurring subscription is cancelled. | `row` |
| `onMPAfterGenerateInvoice` | An invoice number is generated for a subscription. | `row`, `invoiceNumber` |
| `onGroupMemberAfterSave` | A group member is added or edited. | `row`, `data`, `isNew` |

Frequently used `$row` properties:

- `$row->id`: ID of the subscription record.
- `$row->plan_id`: ID of the subscribed plan.
- `$row->user_id`: ID of the Joomla user (0 for guest subscriptions).
- `$row->first_name`, `$row->last_name`, `$row->email`: subscriber details.
- `$row->published`: status (0 pending, 1 active, 2 expired, 3 cancelled with refund pending, 4 cancelled and refunded).
- `$row->from_date`, `$row->to_date`: subscription period.
- `$row->payment_method`, `$row->transaction_id`: payment details.
- `$row->act`: `subscribe`, `renew` or `upgrade`.
- `$row->group_admin_id`: ID of the group admin if the record is a group member.

>>>>> `onMembershipActive` and `onMembershipExpire` can run more than once for a subscription (for example when it is renewed). Write handlers that can safely be repeated.

### Subscription form and profile events

| Event | When it is triggered | Arguments / expected result |
|---|---|---|
| `onMPCheckCanSubscribeToPlan` | Before a visitor is allowed to subscribe to a plan. Return `false` through `addResult()` to block the subscription. | `row`: the plan |
| `onMPValidateSubscriptionForm` | The subscription form is validated. Return an error message (string) or an array of messages through `addResult()`. | `data`, `plan`, `form`, `rowFields`, `input`, `act`, `userId`, `paymentMethod` |
| `onMPGetDefaultCountry` | The subscription form needs a default country. Used by the GeoIP plugin. | Event argument `result` is set by the plugin |
| `onGetProfileData` | The subscription form is pre-filled for a user. Return an array of field values (keyed by field name). | `userId`, `mappings` |
| `onProfileDisplay` | The profile page (frontend) or the subscriber edit page (backend) is displayed. Return a tab with `title` and `form`. | `row` |
| `onMBMemberDisplay` | A member's public detail page is displayed. Return a tab with `title` and `form`. | `row` |
| `onProfileUpdate` | A subscriber updates their profile (frontend) or an admin saves a subscriber (backend). | `row` |
| `onGetFields` | The custom field form builds the list of fields that can be mapped to other extensions. | none; return the fields with `addResult()` |
| `onGetNewsletterFields` | The custom field form builds the list of newsletter fields. | none; return the fields with `addResult()` |

### Email, PDF, import and export events

| Event | When it is triggered | Arguments |
|---|---|---|
| `onMPBeforeSendingEmail` | Just before Membership Pro sends an email. | `mailer`, `subject`, `body`, `sentTo`, `emailType`, `row` |
| `onBeforeSendingReminderEmails` | Before reminder emails are sent. | `rows`, `reminderType` |
| `onMembershipProSendingSMSReminder` | SMS reminders are about to be sent. | `rows` |
| `onMPBeforeGeneratePDF` | Before a PDF (invoice, member card, subscriptions list) is generated. | `pages`, `filePath`, `options` |
| `onBeforeGettingDataFromFile` | Before an import file is read. | `file`, `filename` |
| `onAfterImportSubscriptions` | After subscriptions are imported. | `ids` |
| `onBeforeExportSubscriptions` | Before subscriptions are exported. | `model` |
| `onSubscriptionsExport` | After the number of records to export is counted, before the export file is generated. | `planId`, `numberSubscriptions` |
| `onBeforeExportDataToXLSX` | Before data is written to an XLSX file. | `rows`, `fields`, `filename` |

## Get Subscription Information

Use the helper to get the data of a subscription, including custom fields:

```php
$data = OSMembershipHelperSubscription::getSubscriptionData($row->id);

echo $data['first_name'];
echo $data['last_name'];
echo $data['name_of_field']; // Value of the custom field "name_of_field"
```

## Create a Subscription from Code

```php
require_once JPATH_ADMINISTRATOR . '/components/com_osmembership/loader.php';

$data = [
	'plan_id'    => $planId,
	'user_id'    => $userId,
	'first_name' => $firstName,
	'last_name'  => $lastName,
	'email'      => $email,
];

/* @var OSMembershipModelApi $model */
$model = MPFModel::getTempInstance('Api', 'OSMembershipModel');

$row = $model->store($data);
```

`store()` returns the saved `OSMembershipTableSubscriber` object. If the data is not valid, it returns an array of error messages instead, so check `is_array($row)` before using the result.
