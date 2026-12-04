---
title: 'Fix PDF Fonts'
media_order: greek-fonts.zip
---

Some characters, such as Greek, Cyrillic or Asian letters, may not render in PDF invoices and member cards with the default font. Switch to a font that supports your language.

## Symptom

Letters appear as question marks, squares or blanks in PDF files.

## Cause

The default PDF font does not contain the characters of your language.

## Fix

1. Log in to the administrator area of your site.
2. Download the available PDF fonts to your site by opening this URL (replace `https://domain.com/administrator` with your administrator URL):

   `https://domain.com/administrator/index.php?option=com_osmembership&task=tool.download_and_set_font`

   The tool downloads a font package and extracts it into `components/com_osmembership/tcpdf/fonts`. You can add `&font=freesans` to the URL to also set that font as the **PDF Font** option.
3. Go to **Membership Pro -> Configuration** and open the **PDF Settings** tab. Choose another font in **PDF Font** until the text renders correctly.
4. Generate the PDF again. Invoices already generated are stored in `media/com_osmembership/invoices`, so delete the old file or use [Delete PDF Invoices](/tools#delete-pdf-invoices).

- Try **freesans**, **dejavuserif** or **freeserif** first. These Unicode fonts support many languages.
- If none works, search for a TCPDF font for your language (for example "TCPDF font Greek"). Upload its font files to `components/com_osmembership/tcpdf/fonts` and select it in **PDF Font**.
- For Greek you can also extract [greek-fonts.zip](greek-fonts.zip) into `components/com_osmembership/tcpdf/fonts`.

>>>>> Leave **PDF Font** at its default unless characters are not rendered correctly. The setting is meant for this problem only.

## If You Use the mPDF Plugin

If the **mPDF** Membership Pro plugin is enabled, PDFs use mPDF instead of the setting above. mPDF needs its own fonts. Go to **Membership Pro -> Tools -> Download MPDF Fonts**. The fonts are extracted into `plugins/osmembership/mpdf/mpdf`, and Membership Pro shows a warning in the backend until they are present.
