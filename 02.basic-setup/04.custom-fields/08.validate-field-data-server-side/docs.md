---
title: 'Validate Field Data - Server Side'
---

Besides [client-side validation](/basic-setup/custom-fields/validate-field-data-client-side), you can validate custom field data on the server with PHP. Use the built-in validators, or write your own. Server-side validation can't be bypassed by the browser. This feature is supported starting with version 2.14.0.

To use it, edit the custom field and enter the rules in **Server Validation Rules**, in the **Data Filter & Validation** section.

## Built-in Validators

Membership Pro uses the [Valitron](https://github.com/vlucas/valitron#built-in-validation-rules) library. See its documentation for all supported rules.

The syntax is `rule1|rule2:param1,param2`:

- Separate several rules with the `|` character.
- Add parameters after the rule name with `:`, separated by commas.

Examples:

- `min:10`: the value must be a number greater than or equal to 10.
- `max:10`: the value must be a number less than or equal to 10.
- `length:10`: the value must be a string of exactly 10 characters.
- `lengthMin:10`: the value must be a string of at least 10 characters.
- `lengthMax:10`: the value must be a string of at most 10 characters.
- `lengthBetween:5,15`: the value must be a string of 5 to 15 characters.
- `age:18,40`: the value must be a date that gives an age between 18 and 40. Use it for birthday fields.
- `lengthMax:20|alphaNum`: two rules together.

If the field has **Required** set to **Yes**, the `required` rule is added automatically.

## Custom Validators

To use your own logic:

1. Create a file named `validator.php` in the `components/com_osmembership/helper` folder of your site.
2. Add your rules to the file:

```php
<?php

defined('_JEXEC') or die;

Valitron\Validator::addRule('my_custom_rule', function ($field, $value, array $params, array $fields) {
    return strlen($value) === 9;
}, 'The field must have exactly 9 characters');

Valitron\Validator::addRule('my_custom_rule2', function ($field, $value, array $params, array $fields) {
    return $value == 9;
}, 'The field must have the value 9');
```

Each rule function receives:

- `$field`: the name of the field.
- `$value`: the value of the field.
- `$params`: the parameters passed to the rule in **Server Validation Rules**.
- `$fields`: the data of all fields in the form.

3. Edit the custom field and enter `my_custom_rule` in **Server Validation Rules**.

When the form is submitted, Membership Pro runs your rule. See the [Valitron documentation](https://github.com/vlucas/valitron#adding-custom-validation-rules) for more details.

## Error Messages

When validation fails, subscribers see an error message. Enter your own message in **Validation Error Message**. Use `[FIELD_NAME]` for the field title. For example:

- `[FIELD_NAME] must be a string with a maximum of 20 characters`
- `[FIELD_NAME] must be an integer between 10 and 20`

If you leave it empty, Membership Pro shows the default message of the rule.
