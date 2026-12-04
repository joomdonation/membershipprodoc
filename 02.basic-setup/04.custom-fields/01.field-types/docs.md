---
title: 'Supported Field Types'
taxonomy:
    category:
        - docs
---

Choose the field type in the **Field Type** setting when you [add a custom field](/basic-setup/custom-fields/add-new-custom-field). Membership Pro supports these types.

| Type | What it shows |
|------|---------------|
| **Text** | A single-line text box. |
| **Url** | A text box for a web address. |
| **Email** | A text box for an email address. |
| **Number** | A number input. Use **Min**, **Max** and **Step** to limit the value. |
| **Tel** | A phone number input. |
| **Range** | A slider. Use **Min**, **Max** and **Step** to set its limits. |
| **Password** | A password input. |
| **Textarea** | A multi-line text box. Use **Rows** and **Cols** to set its size. |
| **List** | A dropdown. Set **Multiple** to **Yes** for a multiple select. |
| **Checkboxes** | A group of checkboxes. |
| **Radio** | A group of radio buttons. |
| **Date** | A text box with a calendar to pick a date. |
| **Heading** | Shows the **Title** of the field as a heading on the form. It collects no data. |
| **Message** | Shows the **Description** of the field as a text message on the form. It collects no data. |
| **File** | Lets subscribers upload a file. Enter the extensions they may upload in **Allowed File Types**, for example `pdf,zip,doc`. |
| **Signature** | Lets subscribers draw their signature with a mouse, touch screen or stylus. |
| **Countries** | A dropdown of the published countries. |
| **State** | A dropdown of the states of the selected country. It updates when the subscriber changes the country. |
| **SQL** | A dropdown filled by an SQL query. |
| **Hidden** | A hidden input. Enter its value in **Default Values**. |
| **Editor** | A rich text editor. |

If you add your own field class to the `libraries/mpf/form/field` folder of the component, it also appears in the **Field Type** list.

## SQL Fields

Enter the query in **Default Values**. It must return two columns named `value` and `text`. For example:

```sql
SELECT name AS value, name AS text FROM #__osmembership_countries WHERE published = 1 ORDER BY name
```

## Country and State Fields

>>>>> The form supports only one **Countries** field and one **State** field, so that they can work together.

If the form has a **State** field but no **Countries** field, the state list comes from the **Default Country** you set in **Membership Pro -> Configuration**.
