---
title: 'Plan Custom Fields'
published: true
media_order: 'custom_fields.png,edit_custom_fields.png'
---

Plan custom fields store extra information about a plan, such as a feature list or a link, and show it on the plan details page and in the plans list. You define the fields in an XML file. This is different from the [custom fields](/basic-setup/custom-fields) of the subscription form, which collect data from subscribers.

## Enable Plan Custom Fields

1. In your Joomla site folder, open `components/com_osmembership`. You will find `fields.xml.txt`, which contains sample fields. Rename it to `fields.xml`.
2. Edit any plan. A new **Custom Fields** tab appears where you enter the values for each field.

![Custom Fields tab in a plan](custom_fields.png "custom_fields")

3. Fill in the values and save the plan. They are shown on the plan details page and in the plans list (default and accordion layouts).

## Change the Fields

To add, rename or remove fields, edit `components/com_osmembership/fields.xml`. Or go to **Membership Pro -> Configuration**, open the **Custom Fields** tab (it appears once `fields.xml` exists) and edit the XML there.

![Editing fields.xml in Configuration](edit_custom_fields.png "edit_custom_fields")

Keep this structure. Fields must be inside the `basic` fieldset:

```xml
<config>
    <fields name="fields">
        <fieldset name="basic">
            <field name="field_text" type="text" label="Text" size="50"></field>
        </fieldset>
    </fields>
</config>
```

- Use a unique `name` for each field and don't rename a field that already holds data, or the saved values are lost.
- You can use any Joomla field type. See [Standard form field types](https://manual.joomla.org/docs/general-concepts/forms-fields/standard-fields/).
- Add `hide="1"` to a field to show it only in the plan form and hide it on the frontend.
