---
title: 'Export/Import doesn''t work'
visible: true
---

Export or import fails with a PHP error. Excel files (XLSX) need the PHP **Zip** extension, which some hosting accounts do not enable.

## Symptom

Exporting subscriptions to Excel, or importing an Excel file, shows a PHP error or a blank page.

## Cause

Membership Pro reads and writes Excel (XLSX) files with a library that requires the PHP Zip extension. The extension is missing or disabled on your hosting account.

## Fix

**To export only**, switch the export to CSV, which does not need the Zip extension:

1. Go to **Membership Pro -> Configuration**.
2. On the **General** tab, find **Export Data Format** under **Other Settings** and select **CSV**.
3. Save, then export again.

**To use Excel for export or import**, enable the Zip extension:

1. Ask your hosting provider to enable the PHP Zip extension for your account. You can send them the [PHP Zip installation instructions](https://www.php.net/manual/en/zip.installation.php).
2. When they confirm, try the export or import again.
