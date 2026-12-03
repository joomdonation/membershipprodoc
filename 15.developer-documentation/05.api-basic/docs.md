---
title: 'API Basic'
---

Membership Pro has two ways for external applications, such as mobile apps or other websites, to work with subscriptions:

- The **Basic API**: a few `task=api.*` URLs protected by an API key. It adds and updates subscriptions and returns subscription details.
- The **Joomla Web Services API**: REST routes under `/api/index.php/v1/membershippro/` that use Joomla's own API authentication. It manages categories, plans and subscriptions.

## Basic API

### Enable the API

1. Go to **Membership Pro -> Configuration**, open the **API Settings** tab.
2. Set **Enable API** to **Yes**.
3. Enter a secret in **Api Key**. Applications must send this key with every request, so use a long random value.

If the API is disabled, or the key is missing or wrong, the request fails with an error.

### Requests and Responses

Send requests to `index.php?option=com_osmembership&task=api.<method>&api_key=[API_KEY]` on your site. Replace `[API_KEY]` with the key you set. Request data is passed as normal request parameters (GET or POST).

Every response is JSON in this format:

```json
{"success": true, "data": {}}
```

When the request fails validation, `success` is `false` and the response contains an `errors` array with the messages instead of `data`.

### Add a New Subscription

**URL**: `https://domain.com/index.php?option=com_osmembership&task=api.add&api_key=[API_KEY]`

Request data:

- `plan_id`: **Required.** ID of the plan.
- `user_id`: ID of an existing Joomla user if the subscription is for an existing user.
- `username`, `password`: to create a new Joomla account for the subscription. If you pass a `username` without a `password`, a random password is generated.
- `email`, `first_name`, `last_name`, `organization` and any other core or custom field of the plan, using the field name.
- `published`: `0` Pending, `1` Active, `2` Expired. Default is Active (`1`) if you don't pass it.
- `from_date`, `to_date`: start and end dates of the subscription. If you don't pass them, Membership Pro calculates them from the plan.
- `amount`, `discount_amount`, `tax_amount`, `payment_processing_fee`, `gross_amount`, `tax_rate`: the amounts of the subscription.

If you pass a `user_id` and that user already has a subscription to the plan, the new record is treated as a renewal.

Response: the data of the new subscription (core and custom field values) plus its record `id`.

### Update an Existing Subscription

**URL**: `https://domain.com/index.php?option=com_osmembership&task=api.update&api_key=[API_KEY]`

Request data: the same as **Add a New Subscription**, plus:

- `id`: **Required.** ID of the subscription record to update.

### Get Subscription Details

**URL**: `https://domain.com/index.php?option=com_osmembership&task=api.get&api_key=[API_KEY]`

Request data:

- `id`: ID of the subscription record.

Response: JSON containing all the data of the subscription. If the ID is invalid, `success` is `false`.

### Get Active Plan IDs of a User

**URL**: `https://domain.com/index.php?option=com_osmembership&task=api.get_active_plan_ids&api_key=[API_KEY]`

Request data (send one of them; `user_id` has priority if you send more than one):

- `user_id`: ID of the Joomla user.
- `username`: username of the Joomla user.
- `download_id`: a published Download ID of the user.

Response: array of the plan IDs the user has an active subscription for.

### Get Active Subscriptions of a User

**URL**: `https://domain.com/index.php?option=com_osmembership&task=api.get_user_active_subscriptions&api_key=[API_KEY]`

Request data: the same as **Get Active Plan IDs of a User**.

Response: the active subscription records of the user.

### Add Your Own Basic API Methods

The built-in methods are limited. To add methods, override the API controller and model (see [Code Customization (override)](/developer-documentation/code-customization-override#override-a-controller-method)). The controller methods are called with `task=api.your_api_method`:

`components/com_osmembership/controller/override/api.php`:

```php
class OSMembershipControllerOverrideApi extends OSMembershipControllerApi
{
    public function your_api_method()
    {
        // Always validate the request first
        $this->validateAPIRequest();

        // Do your work, then send the response
        $this->sendResponse(true, $data);
    }
}
```

`components/com_osmembership/model/override/api.php`:

```php
class OSMembershipModelOverrideApi extends OSMembershipModelApi
{
    public function yourApiMethod()
    {
    }
}
```

## Joomla Web Services API

This API uses Joomla's built-in web services. To use it:

1. Enable the **Web Services - Membership Pro** plugin in **System -> Plugins**, together with Joomla's web services and API authentication plugins (for example **API Authentication - Token**).
2. Create a Joomla API token for a user who has permission to manage Membership Pro. Each route checks the user's Membership Pro permissions (`core.manage` to read, `core.create`, `core.edit` and `core.delete` to change data).
3. Send the token in the `X-Joomla-Token` header or as `Authorization: Bearer <token>`.

Responses use the JSON:API format that Joomla web services use.

| Method and URL | Description |
|---|---|
| `GET /api/index.php/v1/membershippro/categories` | List categories. Also `GET` with `/:id`, `POST`, `PATCH /:id` and `DELETE /:id` to read, create, update and delete a category. |
| `GET /api/index.php/v1/membershippro/plans` | List plans. Filters: `filter[search]`, `filter[published]`, `filter[access]`, `filter[language]`, `filter[category_id]`. Also `GET`, `POST`, `PATCH` and `DELETE` on `/:id`. |
| `GET /api/index.php/v1/membershippro/subscriptions` | List subscriptions. Filters: `filter[plan_id]`, `filter[category_id]`, `filter[published]`, `filter[subscription_type]`, `filter[from_date]`, `filter[to_date]` and `filter[search]`. Also `GET`, `POST`, `PATCH` and `DELETE` on `/:id`. `plan_id` is required when creating a subscription. |
| `PATCH /api/index.php/v1/membershippro/subscriptions/:id/publish` | Mark a subscription as active. |
| `PATCH /api/index.php/v1/membershippro/subscriptions/:id/unpublish` | Mark a subscription as pending. |
| `PATCH /api/index.php/v1/membershippro/subscriptions/:id/cancel_subscription` | Cancel a recurring subscription at the payment gateway. |
| `PATCH /api/index.php/v1/membershippro/subscriptions/:id/refund` | Refund a subscription, if the payment plugin supports refunds. |
| `GET /api/index.php/v1/membershippro/subscriber/:user_id/activePlanIds` | IDs of the plans the user has an active subscription for. |
| `GET /api/index.php/v1/membershippro/subscriber/:user_id/subscriptions` | All subscription records of the user. |
| `GET /api/index.php/v1/membershippro/subscriber/:user_id/mysubscriptions` | The plans the user subscribed to, with the user's subscription records for each plan. |
| `GET /api/index.php/v1/membershippro/subscriber/:user_id/activesubscriptions` | Active subscription records of the user. |

>>>>> The Joomla Web Services API does not use the **Enable API** and **Api Key** settings. Those settings only protect the Basic API.
