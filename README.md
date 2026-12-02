# Tables to Excel

Pull the tables out of Word (.docx) and PDF files, or join Excel / CSV / ODS files, into one Excel workbook, either on separate sheets or combined on one sheet.

Everything runs in your browser. Files are never uploaded anywhere.

## Use it

Open the site:

**https://YOUR-USERNAME.github.io/tables-to-excel/**

## Install it as an app

- **Chrome or Edge (Windows, Mac, Linux, Android):** click the install icon at the right of the address bar, or the **Install app** button at the bottom of the page.
- **iPhone / iPad (Safari):** tap Share, then **Add to Home Screen**.
- **Mac (Safari 17+):** File, then **Add to Dock**.

Once installed it opens in its own window and works offline. On a computer with Chrome or Edge, you can also right-click a .docx, .pdf, .xlsx or .csv file and choose **Open with > Tables to Excel**.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app |
| `manifest.webmanifest` | App name, colours and icons, which makes it installable |
| `sw.js` | Saves the app for offline use |
| `icons/` | App icons |

## Updating

Edit or replace the files on GitHub. Then, in `sw.js`, change `const VERSION = "v1";` to `"v2"` (and so on), so installed copies pick up the new version.

## Libraries

[SheetJS](https://sheetjs.com) for Excel, [JSZip](https://stuk.github.io/jszip/) for Word, and [PDF.js](https://mozilla.github.io/pdf.js/) for PDF, loaded from cdnjs.
