---
title: 'Invoice Logo not shown'
---

The logo is missing from the PDF invoice, although it appears in the invoice layout.

## Symptom

The generated PDF invoice has an empty space (or a broken image) where the logo should be.

## Cause

The logo is an image inserted in the **Invoice Format** editor and drawn into the PDF by the PDF library. Some PNG files, for example those with transparency or unusual color profiles, cannot be processed by the library.

## Fix

1. Convert the logo from PNG to **JPG** (JPEG) with an image editor.
2. Go to **Membership Pro -> Configuration** and open the **Invoice Settings** tab.
3. In **Invoice Format**, replace the logo image with the JPG file and save.
4. Generate the invoice again. Invoices already generated are stored as PDF files in `media/com_osmembership/invoices`. Delete the old file, or use [Delete PDF Invoices](/tools#delete-pdf-invoices), so the invoice is rebuilt with the new logo.

>>>>> If a logo still does not show, check that the image URL in **Invoice Format** is correct and that the file exists on the server.
