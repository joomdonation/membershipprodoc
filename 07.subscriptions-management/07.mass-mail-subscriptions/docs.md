---
title: 'Mass Mail Subscriptions'
media_order: batch-mails.png
---

Use **Mass Mail** to write one email and send it to the subscribers of the subscriptions you select. For example, to announce maintenance, a new benefit, or an event.

1. Go to **Membership Pro -> Subscriptions**. Use the filters to find the subscriptions, for example all **Active** subscriptions of one plan.
2. Select the checkbox of each subscription. To select all rows on the page, use the checkbox in the table header.
3. Click **Actions -> Mass Mail**. A popup window opens.
4. Fill in the form and click **Process**.

![batch-mails](batch-mails.png "batch-mails")

## Form Fields

- **Reply To Email**: optional. When subscribers reply, the reply goes to this address.
- **BCC Email**: optional. Receives a blind copy of every email sent.
- **First Attachment** to **Fourth Attachment**: optional files. The file type must be in the list of allowed file types in the configuration. The default list is doc, docx, ppt, pptx, pdf, zip, rar, bmp, gif, jpg, jpeg, png, swf and zipx.
- **Email Subject**: required.
- **Mass Mail Template**: shown only if you created templates in **Membership Pro -> Setup -> Mass Mail Templates**. Choosing one loads its text into the message editor.
- **Email Message**: required. It starts with the default text from **Mass Mail Template** in the **General Messages** tab of **Membership Pro -> Emails & Messages**.

## Tags

Use tags in the subject and in the message. Membership Pro replaces them with the data of each subscription. Tags are written in uppercase between square brackets, for example `[FIRST_NAME]`.

- `[PLAN_TITLE]`, `[FROM_DATE]`, `[TO_DATE]`, `[CREATED_DATE]`
- The name of any profile field, for example `[FIRST_NAME]`, `[LAST_NAME]`, `[ORGANIZATION]`, `[ADDRESS]`, `[EMAIL]` or the name of your own custom fields.

## Good to Know

- Each subscription gets its own email. If a subscriber appears in several selected records, they receive several emails.
- Records without a valid email address are skipped.
- If a custom field has **Receive Emails** set to **Yes**, the email is also sent to the address entered in that field.
- The emails are sent right away. For a very large list, send in smaller groups to stay within your host's email limits.
- You need at least one record selected, a subject, and a message. Otherwise Membership Pro shows an error.

## Send a Batch SMS

To text the subscribers instead, use **Batch SMS** in the same **Actions** menu. It appears when the **System - Membership Pro** plugin is enabled. To actually send messages, you also need an SMS gateway plugin (**Membership Pro SMS - ...**) installed, enabled, and configured. See [SMS Reminders](/features/sms-reminders).

1. Select the subscriptions.
2. Click **Actions -> Batch SMS**.
3. Enter the **SMS Message** and click **Process**.

You can use tags such as `[PLAN_TITLE]`, `[FIRST_NAME]`, `[LAST_NAME]`, `[FROM_DATE]`, and `[TO_DATE]`. The popup lists all available tags. Records without a phone number cannot receive a message.

>>>>> A success message does not prove delivery. Check the sending log of your SMS provider, especially the first time.
