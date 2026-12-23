# Decision Support Systems (LDS): Truth Social Data Warehouse & BI System

An end-to-end data warehousing, ETL, OLAP modeling, and Business Intelligence pipeline analyzing **Truth Social** posts, user interactions, and event sequences (post creation, likes, re-truths, and replies) using **Python** (without Pandas-like packages for core tasks), **Microsoft SQL Server (SSMS)**, **SSIS**, **SSAS / MDX**, and **Power BI**.

---

## 1. Repository Structure

```text
lds-truth-social-dw-bi/
├── README.md                                 # Project overview, setup, and execution guide
├── requirements.txt                          # Python dependencies (non-Pandas core pipeline)
├── .gitignore                                # Excludes raw datasets, large exports & local configs
├── Assignment_1_Data_Preparation_Cleaning/   # Scripts for EDA, cleaning & .arff archive integration
├── Assignment_2_Post_Profiling/              # Scripts for topic/post categorization
├── Assignment_4_Data_Preparation/            # Scripts splitting data into one CSV per DW table
├── Assignment_5_Data_Uploading_Python/       # Scripts populating *_python tables in Group-ID_DB
├── Assignment_6_Data_Gathering/              # Script downloading ≥5% of server events table to JSON
├── SSIS_Work_Flow_&_CSV_Solutions/           # SSIS workflow & CSV outputs for Assignments 8–13
├── Assignment15_19_MDX_Solutions/            # MDX query scripts & solutions for Assignments 15–19
└── PowerBI_results/                          # Interactive Power BI dashboards (Assignments 20–21)
```

---

## 2. Environment Setup

```bash
git clone [https://github.com/diffodsonwa/lds-truth-social-dw-bi.git](https://github.com/diffodsonwa/lds-truth-social-dw-bi.git)
cd lds-truth-social-dw-bi
pip install -r requirements.txt
```

**Prerequisites:**
* **Python ≥ 3.9** *(core assignments implemented without Pandas-like packages)*
* **Microsoft SQL Server & SSMS** (with access to `Group-ID_DB` and `ProjectAdditionalData2627`)
* **SQL Server Integration Services (SSIS)** & **SQL Server Analysis Services (SSAS)**
* **Power BI Desktop** (or compatible interactive BI tool)

---

## 3. Data Sources & Dual-Schema Warehouse

Raw datasets are excluded from version control due to size and course delivery rules:

* **Core Files:** `truth.csv` (posts), `users.xml` (accounts), `follows.json` (social graph), `external_urls.json`, `hashtags.json`, `media.json`, `quotes.json`, and `subsample_events.xml` (event sample).
* **External Corpus Integration:** `.arff` dataset from the DidaWiki archive (*trump-truth-social-archive*).
* **Full Events Table:** `ProjectAdditionalData2627.events` on the course SQL Server (used for the ≥5% JSON extract in Python and full fact table processing in SSIS).

**Dual-Schema Architecture (`Group-ID_DB`):**
* **`*_python`** — tables populated via Python scripts from the prepared CSV files.
* **`*_IS`** — parallel schema populated via SSIS, using the full `events` dataset for downstream analytical tasks.

---

## 4. Execution Workflow

Follow the project folders sequentially across **Assignments 1–21**:

1. **Python Data Pipeline (`Assignments 1–6`):**
   * **`Assignment_1_Data_Preparation_Cleaning/`:** Explore and clean source files, handle missing/duplicate/outlier values, and integrate the `.arff` dataset.
   * **`Assignment_2_Post_Profiling/`:** Categorize posts into meaningful, interpretable topics.
   * **`Assignment_4_Data_Preparation/`:** Split the cleaned data into separate CSV files matching each table in the DW schema.
   * **`Assignment_5_Data_Uploading_Python/`:** Load the prepared CSVs into the `*_python` tables in `Group-ID_DB`.
   * **`Assignment_6_Data_Gathering/`:** Download at least 5% of `ProjectAdditionalData2627.events` and save it as a JSON file.
2. **SSIS Workflows & CSV Outputs (`SSIS_Work_Flow_&_CSV_Solutions/` — Assignments 8–13):**
   * **Assignment 8:** User Night-Day score (posts and likes ratios, 8pm–8am vs. 8am–8pm).
   * **Assignment 9:** Monthly ratio of cumulative likes to total posts (including reposts) per category.
   * **Assignment 10:** Ratio of each category's average likes to the average likes across all other categories.
   * **Assignment 11:** User/category trending percentage and normalized trending factor (-1 to 1), including a separate output for Donald Trump reposts.
   * **Assignments 12–13:** Custom SSIS analytical queries (focusing on high-follower accounts and insights from data understanding).
3. **MDX Queries (`Assignment15_19_MDX_Solutions/` — Assignments 15–19):**
   * **Assignment 15:** Monthly total events per account and overall total.
   * **Assignment 16:** Average yearly media storage estimate (`JPG = 400 KB`, `PNG = 2 MB`, `GIF = 10 MB`) and grand total.
   * **Assignment 17:** Year-over-year percentage change in events per post category.
   * **Assignment 18:** Seasonal categories exceeding the previous year's same-season average likes, with percentage increase.
   * **Assignment 19:** Custom non-trivial MDX analytical query.
4. **Power BI Dashboards (`PowerBI_results/` — Assignments 20–21):**
   * **Assignment 20:** Interactive visualization highlighting reactions to a specific relevant event.
   * **Assignment 21:** Interactive dashboard analyzing Donald Trump's activity across relevant time periods.

---

## 5. Author
**Armand Diffodsonwa** : University of Pisa (Decision Support Systems — LDS Project, 2026–2027)
````
