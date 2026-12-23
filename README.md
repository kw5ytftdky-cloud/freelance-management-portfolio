# Client and payment tracker

A small Python application for freelancers who want to keep track of their clients, services and payments without managing several disconnected spreadsheets.

[French version](README.fr.md) · [Download an example report](demo/freelance_report_demo.xlsx) · [Full demonstration](DEMO.md)

![Project overview and recorded sample results: 160 EUR ordered, 90 EUR received and 70 EUR remaining](assets/overview.png)

*The illustration presents actual results from a fictional dataset. The application itself runs in a terminal; it does not have a graphical interface.*

## What it helps you do

- Keep client names and contact details together, and search or update them when needed.
- Record service orders and payments, including payments made in installments.
- See how much has been received and how much is still outstanding, separately for EUR and USD.
- Export the records and financial summary to a four-sheet Excel-format workbook.

## A practical example

A freelancer has two clients. One requests spreadsheet automation for €100. The other requests PDF data extraction for €60 and a separate data-cleaning service for $80. The application records confirmed and pending payments and produces the following summary:

| Currency | Services ordered | Payments received | Remaining |
|---|---:|---:|---:|
| EUR | €160.00 | €90.00 | €70.00 |
| USD | $80.00 | $20.00 | $60.00 |

The pending €9 payment is not included in the amount received. The currencies are kept separate, and multiple payments on one order do not duplicate its original value.

[Download the generated example workbook (.xlsx)](demo/freelance_report_demo.xlsx)

The report contains separate sheets for clients, orders, payments and financial statistics. In the actual workbook, money values are recorded in cents. All names and amounts in this demonstration are fictional.

## Tested results

| Environment | Result |
|---|---|
| Windows 11 | 9 tests passed, 0 failed |
| Linux | 9 tests passed, 0 failed |

The program was tested with fictional records on an HP EliteBook running Windows 11 and separately on Linux. Tests confirmed that invalid inputs are rejected, data survives a restart, linked client records are protected, and the exported workbook matches the stored records. Native Microsoft Excel opening has not been verified; the workbook was read and checked using openpyxl.

[Detailed results and limits](VALIDATION.md) · [Actual terminal results](demo/02-restart-report.txt) · [Test output](demo/tests-linux.txt)

## About the project

The project demonstrates Python automation with SQLite and openpyxl. The underlying application is local and single-user, not a hosted CRM or payment platform. It is not accounting software. A real client deployment would require agreed business rules, security and backup requirements and additional acceptance tests.

[Software architecture](ARCHITECTURE.md) · [Complete demo walkthrough](DEMO.md)

## Interested in a similar workflow?

This approach can be adapted to a small business that needs a local client tracker, structured records or Excel report automation. The exact scope and validation would be agreed before delivery.

[GitHub profile](https://github.com/kw5ytftdky-cloud)

---

*This repository is a portfolio showcase. It contains documentation and fictional evidence, not the private source code or a real client database.*

**Offline presentation:** download this repository as a ZIP and open `index.html` in a browser to see the same case study with its own HTML/CSS layout. The GitHub README is intentionally kept in native Markdown.
