# Slipfeed: print every new PDF in a folder by itself

Save a PDF or a picture into a folder and it prints. Labels go to the label printer, full pages go to the office printer, and each file prints once.

[**Download for Windows**](https://github.com/darjanDivkovic/slipfeed-download/releases/latest/download/Slipfeed-windows.zip) · [Website](https://slipfeed.cloudsforge.com)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/desk-dark.webp">
  <img src="images/desk.webp" alt="Slipfeed with a list of files, the printer each one went to, and the chosen file large on the right">
</picture>

## What it does

- **Watches one folder.** New PDF, PNG and JPG files print without a print window.
- **Picks the printer by page size.** One PDF with a label and a packing slip is split between two printers.
- **Listens to file names.** You can send files with a certain word in the name to a printer of your choice.
- **Keeps the real size.** A 4 x 6 inch label comes out at 4 x 6 inches. Pages shrink only if they don't fit the paper.
- **Asks when it isn't sure.** If many files arrive at once, or came while Slipfeed was closed, they wait for your click.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/pages-dark.webp">
  <img src="images/pages.webp" alt="The pages view, with one row of printed pages for each printer">
</picture>

## What it doesn't do

- It doesn't print Word, Excel or raw ZPL files.
- It watches one folder, not several at once.
- It can't see an empty tray or a paper jam. It knows that Windows accepted the page.
- It has been tested with Microsoft Print to PDF, but not with every label printer. Print one test label first.

## Start

1. Download `Slipfeed-windows.zip` from the [latest release](https://github.com/darjanDivkovic/slipfeed-download/releases/latest) and unzip it.
2. Open `Slipfeed.exe`. The app is not signed yet, so Windows may show a warning the first time.
3. Choose a printer and save a PDF into the "To print" folder in your Downloads.

Your files stay on your PC. [Privacy](https://slipfeed.cloudsforge.com/privacy/)

This repository holds the downloads, not the source code. Found a problem? [Open an issue](https://github.com/darjanDivkovic/slipfeed-download/issues).
