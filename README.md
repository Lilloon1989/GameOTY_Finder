# Game of the Year Finder

A small Python command-line project that looks up a Game of the Year winner by year using information stored in an Excel workbook.

## Project overview

The application:
1. Loads the project dataset from `Game of the year.xlsx`.
2. Prompts the user to enter a year.
3. Searches the year column for a matching record.
4. Prints the matching game information when a record is found.

The workbook is the data source, so the lookup results depend on the years and fields present in that file.

## Technology

- Python 3
- pandas
- Excel (.xlsx) data source

## Run locally

1. Clone or download this repository.
2. Install the required packages:

   ```bash
   python -m pip install pandas openpyxl
   ```

3. Open a terminal in the repository directory and run:

   ```bash
   python "Game of the year proj/Game of the year.py"
   ```

4. Enter a year when prompted.

Keep the Excel workbook in the same project folder as the script expects, or update the file path in the script if you move it.

## Repository contents

| Path | Purpose |
|---|---|
| `Game of the year proj/Game of the year.py` | Python lookup program |
| `Game of the year proj/Game of the year.xlsx` | Dataset used by the program |
| `LICENSE` | Repository license |

## Skills demonstrated

- Loading spreadsheet data with pandas
- Iterating through records
- Conditional matching and lookup logic
- Command-line input and output
- Working with structured datasets

## Possible next improvements

- Add handling for non-numeric years and years not found in the workbook.
- Replace recursive input retry with a validation loop.
- Separate the data-loading and lookup logic into reusable functions.
- Add tests for valid years, invalid input, and missing records.

---
**Author:** Terrance Sutton  
*Educational Python project focused on spreadsheet-based data lookup.*
