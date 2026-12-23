# Validation report

[Back to overview](README.md) · [Demo walkthrough](DEMO.md)

## Scope and evidence

The corrected P13 archive was tested in isolation with fictional data, with no modification to the original project or live financial information.

| Run | Environment | Outcome |
|---|---|---|
| 21 December 2026 | Linux x86_64; Python 3.12.16; SQLite 3.55.0; openpyxl 3.1.5 | 9/9 passed; rerun from freshly extracted archive also passed |
| 22 December 2026 | HP EliteBook, Windows 11 Pro build 22621; Python 3.14.4; SQLite 3.50.4; openpyxl 3.1.5 | 9/9 passed, 9.446 seconds; actual execution on Windows |
| 23 December 2026 | Linux; Python 3.12.16; SQLite 3.55.0; openpyxl 3.1.5 | 9/9 passed, 2.102 seconds; fresh recorded demo and workbook check |

No errors, failures or skipped tests were reported in these nine-test suite runs. The Windows result is a recorded run summary, not a reconstructed or fabricated Windows console log. Only the new Linux raw log is included below.

![Linux runner log](assets/tests-linux.png)

[Original Linux rerun output (23 December)](demo/tests-linux.txt)

## What the tests cover

| Group | Automated methods | Coverage |
|---|---:|---|
| Input validation | 4 | Calendar dates, positive integer amounts and IDs, non-empty required fields, case-insensitive statuses |
| SQLite storage and reporting | 2 | Orphan references rejected; legacy currency/status values recognized; overpayment behavior preserved |
| Menu integration | 3 | Empty database and export; rejected input without unwanted records; complete multi-currency workflow, homonyms, protected deletion, persistence, pending payments excluded, four-sheet workbook agreement and non-overwrite |
| **Total** | **9** | All passed on both systems |

## Example Windows result

On Windows, the application was launched directly through its `main.py` entry point using a fresh test database. A fictional client, Mario, was associated with a 150 EUR order and a 50 EUR payment entered as `paid`. Observed totals were 150 EUR ordered, 50 EUR received and 100 EUR remaining. The corrected payment status was `Paid`. The report was generated and its four sheets were read using openpyxl.

Native Microsoft Excel was not accessible through the checked Windows mechanisms. No claim is made about opening the file in the Excel desktop interface.

## Improvements verified

The initial code accepted a lower-case `paid` value but could exclude it from received payments. Shared validation now normalizes input statuses and currency values; report calculations also recognize normalized status values in existing records. Invalid amounts, currencies, dates and statuses are refused through the CLI. The original modular layout and database structure remain in place.

## Reproduction (private source only)

Commands used with a local copy of the corrected application.

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install openpyxl==3.1.5
.\.venv\Scripts\python.exe -m unittest -v test_validation test_menu
```

**Linux**

```bash
python -m venv .venv
.venv/bin/python -m pip install openpyxl==3.1.5
.venv/bin/python -m unittest -v test_validation test_menu
```

These commands require the private application and test files; the showcase itself contains only sample data, documentation and evidence.

## What remains unvalidated

The tests demonstrate a small local workflow, not production readiness or compliance with accounting standards. Native Excel UI compatibility, live customer data, multi-user access, backup/recovery, access control and deployment are not verified. Cancelled orders remain in totals, overpayments may lead to a negative balance, and currencies are not converted. Those limitations should be discussed and explicitly tested before a client deployment.
