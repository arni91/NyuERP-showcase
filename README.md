<p align="center">
  <img src="assets/nyu-full.svg" alt="Nyu" width="240">
</p>

# NyuERP™

A modular back office for small restaurants, bars and food workshops: each business turns on the modules it needs.
The first module, **Invoices**, reads supplier receipts and invoices with OCR and an AI model that run on the office PC itself, so no document leaves the business.

This repository is the public showcase. The code is private.

## Screens

The interface is in Spanish and Catalan. Every company, business, supplier and amount below is invented.

![Receipts waiting for review, grouped by business](assets/review-queue.png)
*Receipts and invoices dropped into each business's folder are read on their own and wait here for review.*

![A supplier invoice next to the data read from it](assets/review.png)
*Review: the document on the left, the fields already filled in on the right. Nothing is archived until a person confirms it.*

![Spending per business compared with previous periods](assets/spending.png)
*Spending summary: each business against the previous month and the same months of last year.*

![Archive of reviewed documents with filters](assets/archive.png)
*Archive: everything reviewed, filtered by year, month, business, supplier and category, with the original document one click away.*

Screens from version 0.3.4.

## What the Invoices module does

- Watches a drop folder per business and reads PDFs, photos (JPG, PNG, HEIC) and Spanish e-invoices in XML. When a receipt carries the fiscal QR code (VeriFactu, TicketBAI), its tax ID, number, date and total come from the code.
- Proposes supplier, type, number, date, tax base, VAT, total, business and category. The AI never corrects anything: it warns, and a person confirms.
- Warns about likely duplicates (same tax ID and number, or same supplier, day and total), invoices addressed to another company, and scanned PDFs that may hold several receipts.
- Files each confirmed document by business, year, month and type, and keeps Excel workbooks for the accountant up to date.
- Splits one expense across several businesses, reports VAT paid per quarter, and backs up all its data every day to a folder the customer picks.

## How it is built

A desktop app for Windows, installed from the Microsoft Store. A local web server and the AI engine run on the PC; the window is the web interface.

| Part | Technology |
|---|---|
| Backend | Python 3.12, FastAPI, SQLite |
| Reading documents | RapidOCR, and llama.cpp running Qwen3-4B-Instruct (text only, bundled with the app, works on an office PC without a graphics card) |
| Interface | React and TypeScript, Vite, Tailwind |
| Desktop window and packaging | pywebview, PyInstaller and MSIX |

Each module plugs into a common core (company, businesses, suppliers, categories, alerts, backups) without changing it. Every change starts from a written spec, and tests, lint and type checks run before each commit and in CI. It is built with AI coding agents, with every change reviewed by me.

## Status and roadmap

- **Done:** the Invoices module, published on the Microsoft Store for a private group of users (version 0.3.10).
- **Next:** invoices fetched from a mailbox, a server mode on a PC or mini PC at the business with users and roles and a mobile web, and new modules: staff schedules, profit and loss, alerts and maintenance.

No dates are promised.

## License

All rights reserved. The code is not public, and the screenshots and logo may not be reused.
