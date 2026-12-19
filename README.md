# Web Scraping Top Indian Companies Using Python

A Python web-scraping project that collects company-listing information from AmbitionBox using Requests and BeautifulSoup, then stores the extracted records in a Pandas DataFrame and CSV file.

The repository includes the notebook used for data collection and a previously generated CSV snapshot. The data in `ambitionbox_partial.csv` is **raw and has not been cleaned or fully validated**. It may contain duplicate rows, missing values, inconsistent fields, and values that change over time.

GitHub: [https://github.com/nikhil-kumar-210h](https://github.com/nikhil-kumar-210h)

## Project objectives

- Send HTTP requests to company-listing pages.
- Parse HTML with BeautifulSoup.
- Extract company names, industry, location, employee range, ratings, and listing-related counts from the AmbitionBox Next.js data embedded in each page.
- Retry pages that fail during collection.
- Remove duplicate records by full company name.
- Sort the extracted records by the salary-count field.
- Export the partially collected data to a CSV file.

## Tech stack

- Python
- Requests
- BeautifulSoup4
- lxml
- Pandas
- Jupyter Notebook

## Repository structure

```text
.
├── web_scraping.ipynb
├── ambitionbox_partial.csv
├── requirements.txt
├── LICENSE
├── .gitignore
└── README.md
```

## Dataset status

The committed `ambitionbox_partial.csv` snapshot contains 10,000 data rows and 15 columns. It is not a cleaned or analysis-ready dataset.

Before using the data for analysis or reporting, it should be checked and cleaned for:

- Duplicate companies or repeated records
- Missing and invalid values
- Inconsistent text formatting
- Numeric types stored as strings
- Records from failed or partially completed page requests
- Data that may have changed since the original scrape

The `Rating` column contains a source value but should not be considered separately verified. All counts and attributes come from the AmbitionBox listing data and are not independently verified.

## Workflow

1. Start a Requests session with browser-like headers.
2. Request AmbitionBox listing pages and parse the `__NEXT_DATA__` script containing the company data.
3. Extract available company fields and add the source page number.
4. Save a partial CSV snapshot every 25 pages.
5. Retry each initially failed page once.
6. Combine the available records, remove duplicates by `Full Name`, and sort by `Salaries`.

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/nikhil-kumar-210h/Web-Scraping-Top-Indian-Companies-Using-Python.git
cd Web-Scraping-Top-Indian-Companies-Using-Python
```

### 2. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 3. Open the notebook

```bash
jupyter notebook
```

Open `web_scraping.ipynb` in the Jupyter interface and run the cells.

**Note:** Running the scraping cells sends requests to the live website across the page range defined in the notebook. Website markup, access rules, and available records can change, so a new run may produce different results or fail. The committed CSV is a saved snapshot only; you do not need to rerun the scraper just to inspect the existing dataset.

## Current limitations and next steps

- The committed data is a partial snapshot and has not been cleaned or fully validated.
- The `Rating` and `Reviews` fields come from the scraped source data and should be checked independently before reporting conclusions.
- Some source fields may be missing or return inconsistent values.
- Duplicate and partially collected records need cleaning before analysis.
- The scraper currently uses a fixed page range and has a basic retry implementation.
- The live website structure or anti-bot response may change without notice.
- The CSV should not be treated as a complete or guaranteed snapshot of AmbitionBox.
- Data cleaning and visualization are separate steps that still need to be completed.

## Skills demonstrated

- HTTP requests and HTML parsing
- JSON extraction from Next.js page data
- Session headers and request retries
- Data extraction and Pandas DataFrame operations
- Duplicate detection and sorting
- CSV export

## Author

**Nikhil Kumar** - [GitHub profile](https://github.com/nikhil-kumar-210h)

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for the full text.

---

*This is an educational web-scraping project. Please respect the source website's terms, access rules, and request limits when running it.*
