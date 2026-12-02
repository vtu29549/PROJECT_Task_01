# SWYNEX Task 01 — Clean Transaction Records

## Project context
This is a simulated retail profitability practice case. The supplied dataset is fictional.

## Input files
- `retail-sales-raw.csv` — original input; preserved unchanged.
- `data-dictionary.xlsx` — field definitions.
- `validation-template.csv` — supplied validation template.

## Tool and setup
- Python with pandas and NumPy.
- Run locally in a Python environment with the input CSV in the working directory.
- The cleaning logic uses strict date parsing with the `YYYY-MM-DD` format.

## Cleaning steps
1. Counted original records.
2. Removed exact full-row duplicates, retaining the first copy.
3. Parsed dates strictly; rows with invalid dates were quarantined.
4. Quarantined rows with missing `unit_price`.
5. Counted overlapping date/price issues once in the quarantine total.
6. Trimmed leading/trailing whitespace from `category` labels. Category capitalization was preserved.
7. Calculated `sales_amount = quantity × unit_price` for accepted, non-returned records. Returned rows remain in the clean dataset, with `sales_amount` blank.

## Results
- Original rows: 525
- Exact duplicates removed: 25
- Rows after deduplication: 500
- Invalid dates after deduplication: 10
- Missing unit prices after deduplication: 8
- Rows with both issues: 1
- Unique quarantined rows: 17
- Accepted clean rows: 483

## Output files
- `clean-transactions.csv` — accepted clean records with `sales_amount`.
- `quarantined-records.csv` — excluded records with source row and quarantine reason.
- `quality-log.csv` — row counts and quality checks.
- `validation-evidence.csv` — three validation cases with expected/observed results and evidence.

## Assumptions and limitations
- Only exact full-row duplicates were removed; no row was removed solely because values or amounts matched.
- `date` is expected to use strict ISO date format `YYYY-MM-DD`, based on the data dictionary.
- Rows with invalid dates or missing `unit_price` are quarantined rather than imputed.
- Category whitespace is trimmed, but category case is not standardized because the guide requests trimming only.
- No additional business rules for valid ranges of `quantity`, `unit_price`, or `unit_cost` were supplied; no extra thresholds were invented.
- The `sales_amount` field is derived as requested. It is not a separate source field.
- The original input file is not modified.

## Validation
See `validation-evidence.csv`. The three cases cover normal input, empty input, and a constraint-violating synthetic row. A test is marked PASS only where the observed result meets the expected result.
