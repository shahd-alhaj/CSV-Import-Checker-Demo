# CSV Import Checker

A Python-based agent skill for checking orders, customer lists and product catalogs before importing a CSV. It reports which records need attention and leaves the original file unchanged.

![Sample order check showing five records that need attention](csv-cover.png)

## Walk through a sample

Open [orders.csv](orders.csv) as plain text. The six fictional orders include five deliberate errors. The last row is short, so a spreadsheet preview may hide the difference between a missing field and an empty cell.

> Check order_id for uniqueness, placed for valid YYYY-MM-DD dates and total for decimal numbers. Show me what to fix first.

The checker found **5 affected records out of 6**. Record numbers start after the header. [View the complete JSON output](report.json).

| Record | Finding | Action |
| --- | --- | --- |
| 6 | Only two fields | Restore the third field before checking its value. |
| 4 | Empty total | Confirm the amount against the source. |
| 2 | Same order ID as record 1 | Compare both orders before changing either. |
| 3 | February 30 | Verify the order date. |
| 5 | Currency prefix in a numeric field | Confirm the currency and use a decimal amount. |

## How it works

The agent translates the requested checks into column rules. A Python script reads CSV from standard input, validates row widths first, then checks selected fields. It returns counts and up to 50 examples without repeating cell values. The agent uses that output to suggest repairs.

- Python 3.9+ with the standard library
- UTF-8 input with comma, semicolon or tab delimiters
- Up to 2 MiB, 20,000 data records and 200 columns per run
- IDs retain leading zeros. Uniqueness is checked per column.
- A passing result covers only the selected checks.

## Availability

This repository contains a sample input and actual output for the commercial skill. The executable and agent instructions are distributed separately. Search for **CSV Import Checker** by **Shahd Alhaj** on [Agensi](https://www.agensi.io/).

Created by Shahd Alhaj.
