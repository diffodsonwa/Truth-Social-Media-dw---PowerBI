# Decision Support Systems (LDS): Truth Social Data Warehouse & BI System

An end-to-end data warehousing, ETL, OLAP modeling, and Business Intelligence pipeline analyzing **Truth Social** posts, user interactions, and event sequences (creation, likes, re-truths, and replies) using **Python** (no Pandas for core ETL), **Microsoft SQL Server (SSMS)**, **SSIS**, **SSAS/ MDX** and **Power BI**.

---

## 1. Repository Structure

lds-truth-social-dw-bi/
├── README.md                                  # Project overview, setup and execution guide

├── requirements.txt                           # Python dependencies (non-Pandas core pipeline)

├── .gitignore                                 # Excludes raw datasets, large exports & local configs

├── data/                                      # Local raw datasets (excluded from Git)

├── python/                                    # Assignments 1–6: Cleaning, profiling, DW schema & loading
│   ├── 01_data_cleaning_and_profiling.py      # EDA, cleaning, ARFF integration & post categorization
│   ├── 02_create_dw_schema.sql                # Dual-schema DDL (_python and _IS tables in Group-ID_DB)
│   ├── 03_prepare_dw_csv.py                   # Splits cleaned corpus into one CSV per DW table
│   ├── 04_upload_to_sql_python.py             # Bulk/scalable loader for *_python tables
│   └── 05_gather_events_sample.py             # Extracts ≥5% of ProjectAdditionalData2627.events to JSON
├── ssis/                                      # Assignments 7–13: Native SSIS ETL & analytical packages
│   └── TruthSocial_ETL.sln                    # Loads *_IS schema, Night-Day score, ratios & trending metrics
├── olap_mdx/                                  # Assignments 14–19: SSAS Datacube & MDX queries
│   ├── TruthSocial_Cube/                      # Datacube project, hierarchies & measures
│   └── mdx_queries.mdx                        # Monthly totals, media storage, YoY & seasonal growth
├── dashboards/                                # Assignments 20–21: Interactive BI dashboards
│   └── truth_social_analytics.pbix            # Event reaction & Donald Trump timeline dashboards
└── report/                                    # Final PDF project report & screenshots


git clone [https://github.com/diffodsonwa/lds-truth-social-dw-bi.git](https://github.com/diffodsonwa/lds-truth-social-dw-bi.git)
cd lds-truth-social-dw-bi
pip install -r requirements.txt

