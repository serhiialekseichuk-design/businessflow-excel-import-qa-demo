# BusinessFlow Excel Import QA

**A six-order case study in spreadsheet validation** · Serhii Alekseichuk · Independent project

![Six synthetic orders with eight findings on four rows](overview.png)

## Which rows should an operator open?

The order export contains six records. The check found **seven errors and one warning across four data rows**. Counting findings as orders would overstate the work. An operator can start with the repeated key, verify the source and test a separate corrected copy.

| Synthetic file | Rows | Errors | Warnings | Affected rows | Decision |
|---|---:|---:|---:|---:|---|
| [Review](orders-review.csv) | 6 | 7 | 1 | 4 | Hold the import |
| [Corrected](orders-clean.csv) | 6 | 0 | 0 | 0 | Configured checks passed |

## Inspect the evidence

1. Compare lines 2 and 3 in the [original synthetic export](orders-review.csv). Treat order IDs as text so 00124 keeps its leading zeros.
2. Open the [masked findings](findings.csv). Line 3 appears three times. Check the order reference, confirm the calendar convention and resolve the extra decimal place with the source owner.
3. Compare the [first summary](before.md) with the [second summary](after.md). The two files were prepared independently. The checker does not rewrite input.

![Eight findings by category, including three type problems](findings.png)

![Row three shows a repeated identifier, ambiguous date and excess precision](row-3.png)

![The separately corrected sample passes](rerun.png)

## Scope and verification

The project checks CSV and XLSX exports locally with Python, openpyxl and decimal arithmetic. Teams can choose required fields, key uniqueness and acceptable values. A product code can legitimately appear in more than one bin. A validation result covers the agreed rules only.

The author ran 95 automated tests on each of Python 3.12.14 and 3.14.10 on Windows. Separate synthetic volume checks covered 100,000 rows per format. These are test observations, not a speed guarantee. All examples here use invented records.

This public showcase contains only selected inputs, reports and artwork. There is no executable or commercial package here. The project was developed with AI-assisted tooling and verified locally. No client data or client results are represented.
