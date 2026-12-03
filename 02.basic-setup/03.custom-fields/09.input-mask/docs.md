---
title: 'Input Mask'
published: true
---

Use an input mask to make subscribers enter data in a specific format, such as a phone number or a postal code. Membership Pro uses the [iMask](https://imask.js.org/) library.

## Set Up

1. Go to **Components -> Membership Pro -> Custom Fields** and edit the field.
2. Enter the mask in **Input Mask**. This setting is available for **Text**, **Tel**, **Range** and **Number** fields.

Define the mask with a [Regex](https://imask.js.org/guide.html#masked-base) or a [Pattern](https://imask.js.org/guide.html#masked-pattern). For example, the pattern `+{1}(000)000-0000` formats a US phone number as the subscriber types.


To use a regular expression, wrap it in slashes, for example `/^[0-9]*$/`. Anything else is treated as a pattern.
