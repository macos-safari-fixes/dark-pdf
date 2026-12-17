# Dark PDF margins for Safari

A small user stylesheet for [Dark Reader](https://darkreader.org/) on macOS. If PDF pages go dark but the surrounding area turns bright, this stylesheet asks WebKit to start with a light canvas before Dark Reader inverts the viewer.

## Install

1. Download [Safari-PDF-Margins.css](https://raw.githubusercontent.com/macos-safari-fixes/dark-pdf/main/Safari-PDF-Margins.css) and keep it in a permanent folder. If it opens as text, save the file with the `.css` extension.
2. In **Safari → Settings → Advanced → Style sheet**, note the current selection. Select **Other…** and choose the CSS file. If you already use a custom stylesheet, you can append these rules to your existing file.
3. Keep PDF inversion on in Dark Reader. Reopen a PDF in Safari and check the margins at a zoom level where the full page is visible.

To undo the change, restore your previous stylesheet or remove these rules.

## What it changes

The stylesheet sets `color-scheme: only light` on the first direct PDF embed in the body and its containing document. It does not invert the PDF itself. It has no JavaScript or network requests.

Safari applies a user stylesheet across sites. A webpage with a matching direct PDF embed can also be affected. Custom JavaScript viewers and PDFs opened in Preview are outside its scope. On Safari versions that draw the viewer canvas using a native macOS color, the margin may stay bright.

[MIT license](LICENSE)
