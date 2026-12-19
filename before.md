# Excel Import QA · FAIL

orders-review.csv

Hold the import. Correct the errors and rerun.

SCHEMA · Masked previews

- Rows: 6
- Columns: 4
- Errors: 7
- Warnings: 1
- Affected rows: 4
- Issue count: 8

Completeness: 1 | Domain: 1 | Hygiene: 1 | Range: 1 | Type: 3 | Uniqueness: 1

Data rows exclude the header. File and header findings do not count as affected data rows.

- DUPLICATE_ID — Compare with the first occurrence and verify the identifier.
- AMBIGUOUS_DATE — Use YYYY-MM-DD or explicitly agree DMY or MDY.
- MONEY — Use the agreed decimal mark and scale without currency signs.
- DATE — Use a real calendar date in the selected format.
- CHOICE — Check spelling and case against the allowed values.
- REQUIRED — Fill it from the source record.
- RANGE — Compare the value with the inclusive limits.
- SPACE — Check and trim stray spaces in a copy.

See issues.csv for source locations.
