---
title: MPDF
taxonomy:
    category:
        - docs
---

By default, Membership Pro uses TCPDF to generate PDF invoices and membership cards. The **Membership Pro - MPDF** plugin is an alternative that supports CSS much better. Use it if you need more control over the layout of PDF files.

>>>>> This plugin is distributed separately from the Membership Pro package. Download the version that matches your Joomla version.

## Install and Enable

1. Download the plugin:
   - Joomla 3 or Joomla 4: [plg_osmembership_mpdf.zip](https://joomdonation.com/downloads/plg_osmembership_mpdf.zip)
   - Joomla 5 or Joomla 6: [plg_osmembership_mpdf_joomla5.zip](https://joomdonation.com/downloads/plg_osmembership_mpdf_joomla5.zip)
2. Go to **System -> Install -> Extensions** and install the downloaded file.
3. Go to **System -> Plugins**, find **Membership Pro - MPDF** and set its status to **Enabled**.
4. Go to **Membership Pro -> Tools -> Download MPDF Fonts**. The fonts are large, so they are not included in the Membership Pro package. Until you download them, Membership Pro shows a warning in the backend.

## Style the PDF With CSS

MPDF supports CSS well (see the [mPDF CSS documentation](https://mpdf.github.io/css-stylesheets/introduction.html)). You can add CSS in two ways.

### Use the PDF CSS Option

1. Make sure the **Editor - CodeMirror** plugin is enabled in **System -> Plugins**. Without it, a plain text area is used.
2. Go to **Membership Pro -> Configuration**, open the **PDF Settings** tab and enter your CSS in **PDF CSS**. This option is only shown when the MPDF plugin is enabled.

### Edit the CSS Files

- Common CSS for all PDF files: `plugins/osmembership/mpdf/css/pdf.css`
- CSS for **PDF invoices**: `plugins/osmembership/mpdf/css/invoice.css`
- CSS for **PDF member cards**: `plugins/osmembership/mpdf/css/member_card.css`

## Use a Custom Font

MPDF supports only certain fonts by default. To use your own TTF fonts:

1. Upload the font files to `plugins/osmembership/mpdf/mpdf/ttfonts`.
2. Create the file `plugins/osmembership/mpdf/config.php`. The easiest way is to rename `config.php.dist` in the same folder and adjust it:

```php
<?php
defined('_JEXEC') or die;

// Load custom fonts into MPDF, see https://mpdf.github.io/fonts-languages/fonts-in-mpdf-7-x.html
return [
	'fontdata'     => [ // lowercase letters only in font key
		'frutiger' => [
			'R' => 'Frutiger-Normal.ttf',
			'I' => 'FrutigerObl-Normal.ttf',
		],
	],
	'default_font' => 'frutiger',

	// You can also override other default settings if needed
	//	'default_font_size' => 10,
	//	'margin_left'       => 0,
	//	'margin_top'        => 0,
	//	'margin_right'      => 0,
	//	'margin_bottom'     => 0,
	//	'margin_footer'     => 0,
];
```

In this example, `frutiger` is the font family, `Frutiger-Normal.ttf` is the font file for the regular style and `FrutigerObl-Normal.ttf` is the font file for the italic style. See the [mPDF font documentation](https://mpdf.github.io/fonts-languages/fonts-in-mpdf-7-x.html) for details.

3. Optional: set the font with the CSS `font-family` property, for example in the invoice layout or in your CSS:

```css
table.invoice-container
{
 font-family: "Times New Roman";
}
```
