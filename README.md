# Financial Statement Reconciler

Turn a batch of scanned financial statements into one Excel workbook. Get typed amounts and dates, a source filename and page beside every row, and a record of which balances and totals matched.

Use it for old bank and credit-card statements, balance sheets, income and cash-flow statements, investment holdings, loan schedules, merchant settlements, invoices, and payroll summaries. A batch can contain more than one document type. Upload scanned or searchable PDFs, JPEGs, PNGs, or multipage TIFFs.

## Install in ChatGPT

1. Open **Releases** in this repository and download the packaged skill ZIP attached to the latest release. Leave it zipped.
2. In ChatGPT, open **Skills**, select **Add**, and choose **Upload from your computer**.
3. Select the ZIP. Once **Financial Statement Reconciler** appears in your skills, start a new chat and invoke it by name.

[ChatGPT Skills help](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

## Use it

Attach all the pages you want included, then send a request such as:

> Use Financial Statement Reconciler to turn these scans into one Excel workbook. Keep the original periods, currencies, and units. Put the source filename and page beside every row. Check the totals where the source gives enough information, and flag anything you can’t read or reconcile.

You can ask for a narrower export:

- **Bank statements** — “Combine these monthly statements. Include posting dates, signed amounts, and printed balances. Flag missing pages and any period that fails to reconcile.”
- **Income statements** — “Put revenue, cost of sales, and gross profit side by side by year. Keep the reporting currency and scale, and check gross profit against the source.”
- **Investment statements** — “Extract security names, quantities, and market values by statement date. Keep cash activity and holdings identifiable and preserve each currency.”

## What the workbook contains

| Worksheet | What you’ll find |
| --- | --- |
| **Periods** | Opening, calculated closing, and printed closing balances for dated ledgers, with the difference and reconciliation status. |
| **Transactions** | Dated activity with signed amounts, printed running balances when available, and the source filename and physical page. |
| **Line Items** | Financial report and schedule values, including the original period, section, currency or unit, scale, and source page. |
| **Checks** | The calculated and reported values for each supported check, with the difference and result. |
| **Review** | Unreadable figures, missing evidence, and discrepancies to trace back to the source. |
| **Pages** | An inventory of the input pages and how each was used. |

The tabs depend on the batch. A bank-only workbook uses **Periods** and **Transactions**, while a report-only workbook uses **Line Items** and **Checks**. A mixed batch can include all six tabs.

## How reconciliation works

The skill reads embedded PDF text when available and uses Tesseract OCR for image pages. It checks the source layout for signs, repeated headers, and balances carried from one page to the next. For financial reports, it uses relationships supported by the source, such as revenue less cost of sales or assets compared with liabilities plus equity. A subtotal counts once when it rolls up into a larger total.

Read **Review** first if a check differs or needs more evidence. Unreadable amounts stay blank, and a schedule without an independent total is marked **Extracted only**. A matched check means that particular calculation agrees with the source. After correcting any values, rerun the reconciliation to update the checks.

## Tutorial example

The demo combines two 1954 account pages with a 1955 statement of condition from the United States National Bank of Galveston. It shows how a small overdraft mark becomes a **−$309.43** closing balance in Excel. It also shows why adding a printed cash subtotal and its five components would count **$24,730,219.42** twice.

The resulting workbook contains **13 transactions**, **23 financial line items**, and **five matched balance-sheet checks**.

Original scans courtesy of Rosenberg Library via The Portal to Texas History. [1954 bank statement copies](https://texashistory.unt.edu/ark:/67531/metapth1321938/) · [1955 statement of condition](https://texashistory.unt.edu/ark:/67531/metapth1210052/)

## Processing and source files

When run in ChatGPT, the skill reads documents and runs OCR in the execution workspace. It uses no third-party OCR service. For documents that must stay on your device, use a local executor.

- `SKILL.md` defines the extraction and reconciliation workflow.
- `scripts/read_pages.py` reads PDFs and images and builds a page-level evidence index.
- `scripts/write_workbook.py` and `scripts/report_tables.py` validate the reviewed data, evaluate checks, and write the Excel workbook.
- `references/financial-tables.md` explains the layout and check rules for reports and schedules.

Running the scripts locally requires Python 3, PyMuPDF, Pillow, openpyxl, and Tesseract with the language data for your scans. The page reader produces text and page images for review. The workbook exporter takes the resulting page manifest and a reviewed ledger JSON prepared according to `SKILL.md`.
