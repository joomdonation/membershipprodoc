---
title: 'Validate Field Data - Client Side'
media_order: client-validator.png
---

Membership Pro uses the [jQuery Validation Engine](http://posabsolute.github.io/jQuery-Validation-Engine/) to check field data in the browser. When a subscriber leaves a field that has **Validation Rules**, the engine checks the value and shows an error message if it isn't valid.

## Set Up Rules

1. Go to **Components -> Membership Pro -> Custom Fields** and edit the field.
2. Enter the rules in **Validation Rules**, in the **Data Filter & Validation** section.

Examples:

- `validate[required,custom[email]]`: the field is required and must be a valid email address.
- `validate[required,custom[integer],min[10]]`: the field is required and must be an integer greater than or equal to 10.

See the [list of validators](https://github.com/posabsolute/jQuery-Validation-Engine?tab=readme-ov-file#validators) for all rules the library supports.

## Automatic Rules

Membership Pro fills in **Validation Rules** for you, based on two settings:

- **Required**: if **Yes**, it adds `validate[required]`.
- **Data Type Validation**: when you choose an option, it adds the matching rules. For example, **Min Integer** adds `validate[required,custom[integer],min[-5]]`. Change `-5` to the value you need.

>>>>> Client-side validation can be bypassed. To enforce rules reliably, also use [server-side validation](/basic-setup/custom-fields/validate-field-data-server-side).

![Client side validation](client-validator.png "client-validator")
