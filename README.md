<img src="assets/invoices.svg" width="100%" alt="NyuERP™ · Local invoice processing for restaurants">

<h1>Check a supplier invoice before it reaches the books</h1>

<p>NyuERP reads receipts and invoices on the restaurant’s Windows PC. Staff compare the proposed figures with the original and decide what to file. The documents stay on site.</p>

<p><strong>Invoices module</strong> · Microsoft Store, private group · Version 0.3.10</p>

<h2>Screens</h2>

<p>Try the review below. The supplier charged <strong>€280.40</strong> before VAT. At 10% VAT, does the total on the invoice match the figure on the right?</p>

<a href="assets/review.png"><img src="assets/review.png" width="100%" alt="Sample invoice on the left and supplier, date, tax base, VAT and total proposed on the right"></a>

<details>
<summary><strong>Check the figures</strong></summary>
<p>Yes. The VAT is €28.04, bringing the total to <strong>€308.44</strong>. The invoice and the proposed fields both show <code>308,44</code> in Spanish notation. The reviewer can still change the business or category before selecting <em>Confirmar y archivar</em>.</p>
</details>

<p><sub>All examples use fictional data. Screens captured in v0.3.4. The interface is available in Spanish and Catalan. Select any screenshot to view it at full size.</sub></p>

<h2>From the inbox to the accountant</h2>

<details>
<summary><strong>01 &nbsp; Find the next document to review</strong></summary>
<p>Each business has its own drop folder. Save a PDF or a photo there and the receipt appears in the review queue, grouped by business. NyuERP flags likely duplicates, documents addressed to another company and scans that may contain several receipts.</p>
<a href="assets/review-queue.png"><img src="assets/review-queue.png" width="100%" alt="Review queue grouped by business"></a>
</details>

<details>
<summary><strong>02 &nbsp; Retrieve the original when a supplier calls</strong></summary>
<p>After approval, the archive stores each document by business, year, month and type. Filter by supplier or category to find the original. The accountant’s Excel workbooks update as documents are filed.</p>
<a href="assets/archive.png"><img src="assets/archive.png" width="100%" alt="Archive of confirmed documents with date and supplier filters"></a>
</details>

<details>
<summary><strong>03 &nbsp; Compare spending across locations</strong></summary>
<p>Split a shared expense between businesses. Compare each location with the previous month or the same period last year, and check VAT paid by quarter.</p>
<a href="assets/spending.png"><img src="assets/spending.png" width="100%" alt="Spending by business compared with previous periods"></a>
</details>

<h2>What happens on the office PC?</h2>

<table>
<tr><th>Input</th><th>How NyuERP handles it</th></tr>
<tr><td>PDF, JPG, PNG or HEIC</td><td>Local OCR reads the document. A local language model proposes fields for review.</td></tr>
<tr><td>VeriFactu or TicketBAI QR code</td><td>The tax ID, document number, date and total come from the fiscal QR code.</td></tr>
<tr><td>Spanish XML e-invoice</td><td>The app accepts the electronic invoice directly.</td></tr>
</table>

<p>The app runs without a dedicated graphics card. It makes a daily backup to a folder chosen by the business.</p>

<details>
<summary><strong>Technical details</strong></summary>
<p>A Python 3.12 and FastAPI service runs locally with SQLite. RapidOCR reads the page and llama.cpp runs the bundled Qwen3-4B-Instruct text model. The React and TypeScript interface runs inside pywebview. PyInstaller and MSIX package the Windows app.</p>
</details>

<h2>What’s next</h2>

<p>Planned work includes importing invoices from a mailbox and sharing access through an on-site server with user roles and a mobile web interface. Further modules cover staff scheduling, profit and loss, alerts and maintenance.</p>

<hr>
<p><sub>Public product showcase · Source code is private. All rights reserved. The screenshots and logo may not be reused.</sub></p>
