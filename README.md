# Web Scraping Top Indian Companies Using Python

A Python web-scraping project that collects company-listing information from AmbitionBox using Requests and BeautifulSoup, then stores the extracted records in a Pandas DataFrame and CSV file.

The repository includes the notebook used for collection and a previously generated dataset snapshot. The saved CSV is an output from an earlier run; it is not guaranteed to match the website's current data.

## Project objectives

- Send HTTP requests to company-listing pages.
- Parse HTML with BeautifulSoup.
- Extract company names, industry/location information, and listing-related counts.
- Convert abbreviated numeric values such as `1.2L` and `74.3k` into numeric values.
- Sort the resulting records by the salary-count field and export them to CSV.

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
├── company_dataset.csv
├── .gitignore
└── README.md
```

## Dataset snapshot

The committed `company_dataset.csv` contains **10,000 rows and 9 columns**:

| Column | Meaning in the saved output |
|---|---|
| `Company` | Company name |
| `About` | Industry and location information shown on the listing card |
| `Rating` | **Known issue:** this currently duplicates the `Reviews` count and must not be interpreted as a company rating |
| `Reviews` | Review count |
| `Salaries` | Salary-related count |
| `Interviews` | Interview-related count |
| `Jobs` | Job-opening count |
| `Benefits` | Benefits-related count |
| `Photos` | Photo count |

The dataset contains missing values where listing cards did not provide the corresponding fields. The notebook's current extraction logic also assigns the review-count element to `Rating`; the saved data therefore does **not** contain a verified company-rating measure. This limitation is documented rather than presenting the column as valid rating data.

Counts are scraped website values, not verified totals of unique employees, jobs, or records. Their meaning and availability depend on the source website.

## Workflow

1. Request the AmbitionBox company-listing pages.
2. Parse the returned HTML with BeautifulSoup.
3. Extract company-card information and the available action counts.
4. Convert abbreviated count strings (for example, `k` and `L`) to numeric values.
5. Build and sort a Pandas DataFrame.
6. Export the result as `company_dataset.csv`.

## Run locally

### 1. Clone the repository

```bash
git clone https://github.com/nikhil-kumar-210h/Web-Scraping-Top-Indian-Companies-Using-Python.git
cd Web-Scraping-Top-Indian-Companies-Using-Python
```

### 2. Install dependencies

```bash
python -m pip install pandas requests beautifulsoup4 lxml notebook
```

### 3. Open the notebook

```bash
jupyter notebook
```

Open `web_scraping.ipynb` in the Jupyter interface and run the cells.

**Note:** Running the scraping cell sends requests to the live website across the page range defined in the notebook. Website markup, access rules, and available records can change, so a new run may produce different results or fail. The committed CSV is provided as a saved snapshot; you do not need to rerun the scraper just to inspect the existing dataset.

## Current limitations and next steps

- Correct the `Rating` extraction so it captures a verified rating value, or remove that field if the source page does not expose one reliably.
- Add request timeouts, HTTP status checks, and controlled retry/error handling.
- Review missing-value handling and duplicate company records before analysis.
- Re-check the website's current HTML structure before collecting a new dataset.
- Add analysis or visualizations as a separate step after validating the extracted fields.

## Skills demonstrated

- HTTP requests and HTML parsing
- CSS-class-based element selection
- Data extraction and transformation
- Pandas DataFrame operations
- Numeric-value conversion
- CSV export

## Author

**Nikhil Kumar**

---

*This is an educational web-scraping project. Please respect the source website's terms, access rules, and request limits when running it.*
