---
title: 'Input Mask'
published: true
---

An input mask controls what subscribers can type into a field and formats it as they type. For example, a subscriber types `5551234567` and the field shows `(555) 123-4567`. Use it for data that must always look the same, such as phone numbers, postal codes or member numbers.

## Set Up a Mask

1. Go to **Components -> Membership Pro -> Custom Fields** and edit the field.
2. Set **Field Type** to **Text** or **Tel**. The **Input Mask** setting appears only for these two types.
3. Enter the mask in **Input Mask**.
4. Optional: in **Place Holder**, enter an example such as `(555) 123-4567`, so subscribers know what to type.
5. Save the field, then test it on your subscription form.

>>>>> For a value that may contain digits only, use a **Text** or **Tel** field with a mask. If you change a masked field to another type, the mask stops applying.

There are two kinds of mask:

| Kind | Use it when | Example |
| ---- | ----------- | ------- |
| **Pattern** | The value has a fixed shape. | `(000) 000-0000` |
| **Regular expression** | The length varies, and you only want to limit which characters can be typed. | `/^\d*$/` |

Membership Pro treats the mask as a regular expression when it starts and ends with `/`. Anything else is a pattern.

## Pattern Masks

A pattern describes the value character by character.

| In the pattern | Meaning |
| -------------- | ------- |
| `0` | One digit. |
| `a` (lowercase) | One letter, uppercase or lowercase. |
| `*` | Any one character. |
| `[ ]` | The part inside is optional. |
| `\` | Treats the next character as fixed text. Use it for a literal `0`, `a` or `*`. |
| Any other character | Fixed text. It is filled in for the subscriber. |

### Pattern Examples

| Data | Input Mask | Result |
| ---- | ---------- | ------ |
| US phone number | `(000) 000-0000` | `(555) 123-4567` |
| US phone number with country code | `+{1} (000) 000-0000` | `+1 (555) 123-4567` |
| US ZIP code, optional extension | `00000[-0000]` | `12345` or `12345-6789` |
| Canadian postal code | `a0a 0a0` | `K1A 0B1` |
| Member number with a prefix | `MEM-000000` | `MEM-123456` |
| Date typed as text | `00/00/0000` | `31/12/2026` |
| Malaysian country code (contains a zero) | `+6\0 00 000 0000` | `+60 12 345 6789` |

The braces in `+{1}` mark fixed text. You see them in examples on the iMask website. In Membership Pro, the saved value is what the field shows, so `+{1}` and `+1` give the same result.

>>>>> Watch for `0` and `a` in fixed text. In `Card-000`, the `a` in "Card" waits for the subscriber to type a letter. Write `C\ard-000` instead. A zero stays a digit placeholder even inside braces.

A mask only checks the shape of the value. `00/00/0000` accepts `99/99/9999`. For real dates, use the **Date** field type.

Letters keep the case the subscriber types. A mask can't convert them to uppercase. To save the value in uppercase, set the field's **Data Filter** to **To Uppercase**.

## Regular Expression Masks

Wrap a regular expression in slashes. A character is accepted only if the value still matches the expression after it is typed. Otherwise nothing happens.

| Allow | Input Mask |
| ----- | ---------- |
| Digits only | `/^\d*$/` |
| Up to 5 digits | `/^\d{0,5}$/` |
| Letters and spaces (A to Z, no accented letters) | `/^[A-Za-z ]*$/` |
| Anything except spaces | `/^\S*$/` |
| Lowercase letters, digits and `_`, up to 15 characters | `/^[a-z0-9_]{0,15}$/` |
| An amount with up to 2 decimals | `/^(\d+(\.\d{0,2})?)?$/` |

>>>>>> The expression must also match a value that is only partly typed. `/^\d{5}$/` requires exactly 5 digits, so the first digit is already rejected and the subscriber can't type anything. Write `/^\d{0,5}$/` and check the minimum length with a validation rule.

Don't add flags after the closing slash. `/^[a-z]*$/i` is read as a pattern, not a regular expression. List both cases instead: `/^[A-Za-z]*$/`.

Test every regular expression on the form. An invalid one, such as one with a missing bracket, causes a script error that can stop other parts of the form from working.

## Require a Complete Value

A mask doesn't stop a subscriber from submitting a half-typed value such as `(555`. Add a validation rule to the field for that. Count all characters of the finished value, including spaces and brackets: `(000) 000-0000` produces 14.

| Setting | Required field | Optional field |
| ------- | -------------- | -------------- |
| **Validation Rules** | `validate[required,minSize[14]]` | `validate[minSize[14]]` |
| **Server Validation Rules** | `lengthMin:14` | `lengthMin:14` |

Changing **Required** or **Data Type Validation** rewrites **Validation Rules**, so enter your rule after you set those two. See [client-side validation](/basic-setup/custom-fields/validate-field-data-client-side) and [server-side validation](/basic-setup/custom-fields/validate-field-data-server-side).

## Where the Mask Works

The mask applies on these forms, when they show the field:

- The subscription form.
- The **Subscription Payment** page, where users pay for a pending subscription. A field appears there if **Show On Subscription Payment** is **Yes**.
- The profile edit form.
- The subscription and subscriber edit forms, on the frontend and in the backend.
- The forms for adding or editing group members, on the frontend and in the backend.
- The **Join Group Membership** form, which invited members use.

## Before You Add a Mask to an Existing Field

>>>>>> A mask also reformats values that are already saved, when a form with the field is opened. Characters that don't fit are removed. For example, with `(000) 000-0000`, the saved number `+44 20 7946 0958` appears as `(442) 079-4609`. If someone then saves the form, the wrong value replaces the original.

- Use a strict format only if all your subscribers use it. A US phone mask or a ZIP code mask doesn't work for international members.
- For fields that already contain mixed formats, leave **Input Mask** empty.

## Troubleshooting

| Problem | Likely cause |
| ------- | ------------ |
| Nothing can be typed. | The regular expression doesn't match a partly typed value, or the first character doesn't fit the mask. |
| The mask text itself appears in the field. | The regular expression doesn't both start and end with `/`, for example because of a flag. |
| A letter or digit in your fixed text is missing. | It is `a` or `0`. Put `\` in front of it. |
| The **Input Mask** setting is missing. | The field type isn't **Text** or **Tel**. |

## About the Library

Membership Pro uses the [iMask](https://imask.js.org/guide.html) library. The **Input Mask** setting accepts only a pattern or a regular expression, written as described on this page. Other features on the iMask website, such as number masks with thousands separators, need custom JavaScript and can't be entered here.
