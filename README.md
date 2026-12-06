# 📊 End-to-End Data Analysis & Wrangling Workflow

This repository documents a structured, practical workflow for **Data Analysis**, covering **Data Gathering**, **Data Assessing & Cleaning**, and **Exploratory Data Analysis (EDA)** using Python.

---

## 🔄 1. The Data Analysis Process

Data analysis is an iterative lifecycle that turns raw data into actionable insights and model-ready features:

1. **Asking Questions:** Define the problem statement and frame clear analytical questions to guide investigation.
2. **Data Gathering:** Collect relevant data from files, databases, APIs, and web sources.
3. **Data Assessing & Cleaning:** Inspect data for quality and structural issues, then fix dirty or messy records.
4. **Exploratory Data Analysis (EDA):** Examine distributions, patterns, relationships, and anomalies through statistics and visualizations.
5. **Drawing Conclusions & Communicating Results:** Summarize findings, test hypotheses, build downstream models, and share insights via reports or dashboards.

---

## 📥 2. Data Gathering (Import, Export, APIs & Web Scraping)

### Importing Data
* **CSV & Delimited Files:** Load structured tabular files using `pd.read_csv()` while handling custom separators, encodings, missing value markers, headers, and large-file chunking.
* **Excel Spreadsheets:** Read workbooks and specific sheets using `pd.read_excel()`.
* **Text Files:** Parse custom-separated or plain `.txt` files into structured DataFrames.
* **JSON Data:** Load semi-structured or nested JSON records into tabular form using `pd.read_json()`.
* **SQL Databases:** Connect to relational databases and pull query results directly into DataFrames.

### Exporting Data
* **CSV & Excel:** Save processed datasets for sharing or reporting using `df.to_csv()` and `df.to_excel()`.
* **HTML & JSON:** Export DataFrames as web tables (`df.to_html()`) or structured interchange records (`df.to_json()`).
* **SQL Tables:** Write cleaned data back into database tables using `df.to_sql()`.

### APIs & Web Scraping
* **REST APIs:** Send HTTP requests, parse JSON payloads, and normalize responses into DataFrames.
* **Web Scraping:** Fetch HTML pages, parse elements, loop across pagination, and compile scraped fields into structured datasets.

---

## 🧹 3. Data Assessing & Cleaning

### Types of Data Issues
* **Dirty Data (Content Issues):** Problems with data quality—such as missing values, duplicate entries, outliers, inconsistent formatting, typos, or invalid entries.
* **Messy Data (Structural Issues):** Problems with table layout or schema—such as multiple variables in one column, one variable split across columns, or misaligned observational units.

### Assessment Approaches
* **Manual Assessment:** Inspect samples, summaries, metadata, column descriptions, and domain context to spot anomalies.
* **Programmatic Assessment:** Use code checks on info, summary statistics, value counts, duplicates, nulls, and data types to catch issues systematically.

### Data Quality Dimensions
* **Completeness:** Whether required values and records are present without unexpected missingness.
* **Validity:** Whether values conform to expected rules, ranges, formats, and domain logic.
* **Accuracy:** Whether recorded values reflect real-world truth without measurement or entry errors.
* **Consistency:** Whether representations, units, and naming conventions align across rows, columns, and sources.

### Data Cleaning
* Fix structural (messy) issues first, then address quality (dirty) issues systematically.
* Document assumptions and transformations so cleaning steps remain reproducible and traceable.

---

## 🔍 4. Exploratory Data Analysis (EDA)

### Why EDA Matters
* Understand dataset structure, feature behavior, and hidden patterns before modeling or decision-making.
* Spot missingness patterns, skewed distributions, and potential feature transformations.

### Identifying Column Types
* **Numerical Columns:** Quantitative continuous or discrete measurements (e.g., age, price, counts).
* **Categorical Columns:** Qualitative labels, categories, or ordinal groups (e.g., class, gender, status).

### Univariate Analysis
* **Numerical Features:** Inspect central tendency, spread, skewness, quantiles, and outliers using summary stats, histograms, box plots, and density plots.
* **Categorical Features:** Inspect frequency distributions and proportions using counts, percentages, and bar charts.

### Bivariate & Multivariate Analysis
* **Numerical vs. Numerical:** Explore correlation and linear/non-linear relationships using scatter plots and correlation metrics.
* **Numerical vs. Categorical:** Compare distributions across groups using grouped summaries, box plots, or violin plots.
* **Categorical vs. Categorical:** Analyze cross-tabulations and co-occurrence patterns across categories.

### Feature Engineering Insights
* Use EDA findings to create informative derived features, handle skewness or grouping logic, and refine hypotheses iteratively.

---

## 🛠️ Core Tools & Libraries

* **Python** for end-to-end data workflows
* **Pandas & NumPy** for data loading, wrangling, assessment, and aggregation
* **Matplotlib & Seaborn** for exploratory visualizations
* **Requests & BeautifulSoup** for API calls and web scraping
