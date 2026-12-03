---
title: 'Custom Fee Fields'
media_order: 'radio-custom-fee-field.png,radio-custom-field-display.png,checkboxes-list-custom-fee-field.png,checkbox-display.png,textbox-custom-fee-field.png'
taxonomy:
    category:
        - docs
---

A custom fee field adds an extra fee to the plan price, based on what the subscriber enters or selects on the subscription form. Use it for options such as membership levels, add-ons or donations.

## How It Works

- Only fields with **Fee Field** set to **Yes** add a fee.
- Fee fields work with these field types: **List** (single and multiple select), **Checkboxes**, **Radio**, **Text**, **Number** and **Range**.
- A form can have several fee fields. The subscriber pays the plan price plus the sum of all fee fields.
- A field that is hidden by a [conditional dependency](/basic-setup/custom-fields/add-new-custom-field) adds no fee.

These settings appear when **Fee Field** is **Yes**:

- **Fee Values**: for **List**, **Checkboxes** and **Radio** fields. The fee of each option, one per line, in the same order as **Values**. Line 1 is the fee of the first option, and so on.
- **Fee Formula**: a formula to calculate the fee. See [Fee Formula](#fee-formula).
- **Fee Usage**: for plans with a trial period or recurring payments. Choose whether the fee applies to the **Trial Payment Only**, the **Recurring Payment Only**, or **Both**.
- **Taxable**: set to **No** to exclude the fee from tax.

## Radio and Single Select Fields

Say you want subscribers to choose a membership type. Create a field with these settings:

1. **Field Type**: **Radio**.
2. **Values**: `Basic Member (Free)`, `Silver Member (+10$)`, `Gold Member (+20$)`, one per line.
3. **Default Values**: `Silver Member (+10$)`.
4. **Fee Field**: **Yes**.
5. **Fee Values**: `0`, `10`, `20`, one per line.

![Radio custom fee field](radio-custom-fee-field.png "radio-custom-fee-field")

The form shows three options.

![Radio custom fee field on the form](radio-custom-field-display.png "radio-custom-field-display")

- **Basic Member** adds no fee.
- **Silver Member** adds 10$.
- **Gold Member** adds 20$.

>>>>> Each line of **Fee Values** matches the line of **Values** at the same position. Keep both lists in the same order.

## Checkboxes and Multiple Select Fields

These work the same way, but the subscriber can select several options and pays the sum of the fees of all selected options. With the setup above as **Checkboxes**, a subscriber who selects both **Silver Member** and **Gold Member** pays 30$ extra.

![Checkboxes custom fee field](checkboxes-list-custom-fee-field.png "checkboxes-list-custom-fee-field")

![Checkboxes on the form](checkbox-display.png "checkbox-display")

## Text Fields

Say you want subscribers to add a donation. Create a field with these settings:

1. **Name**: `osm_donation_amount`
2. **Title**: `Donation Amount`
3. **Field Type**: **Text**
4. **Fee Field**: **Yes**
5. **Fee Formula**: `[FIELD_VALUE]` (you can leave it empty for **Text**, **Number**, **Range** and **Hidden** fields: the value is used as the fee)

![Textbox custom fee field](textbox-custom-fee-field.png "textbox-custom-fee-field")

If the subscriber enters 10, 10$ is added to the total. If they leave the field empty, no fee is added.

## Fee Formula

Use a formula when the fee isn't simply the entered or selected value. In the formula you can use:

- The operators `+`, `-`, `*` and `/`, and brackets.
- `[FIELD_VALUE]`: the value of this field.
  - **Text**, **Number**, **Range**: the number the subscriber entered.
  - **Radio** and single **List**: the fee of the selected option.
  - **Checkboxes** and multiple **List**: the total fee of all selected options.
- `[FIELD_NAME]`: the value of another fee field, with its name in uppercase. For example, if a text field named `osm_quantity` collects a quantity, `[OSM_QUANTITY]` returns the quantity in any other field's formula. It follows the same rules as `[FIELD_VALUE]`.
- `[PLAN_PRICE]` and `[SETUP_FEE]`: the price and the setup fee of the plan.

Examples:

- `[FIELD_VALUE] * 5`: 5 per unit entered.
- `[FIELD_VALUE] * [OSM_QUANTITY]`: the field's value multiplied by the quantity.

You can also use these tags in a **Fee Values** line, for example `[OSM_QUANTITY] * 2` for an option that costs 2 per unit.

>>>>> A fee field with a **Fee Formula** is used for all field types listed above. Without a formula, **List**, **Checkboxes** and **Radio** fields use **Fee Values**.
