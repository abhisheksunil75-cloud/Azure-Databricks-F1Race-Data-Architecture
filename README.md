# 🏎️ Formula 1 End-to-End Data Engineering & Analytics Pipeline (Azure Databricks & Power BI)

An end-to-end Lakehouse data engineering and analytics project built on **Microsoft Azure** and **Power BI**. This pipeline ingests raw Formula 1 race datasets into **Azure Data Lake Storage Gen2 (ADLS Gen2)**, processes and transforms them across a **Medallion Architecture** (`Raw` → `Ingested` → `Transformed` → `Presentation`) using **PySpark in Azure Databricks**, and visualizes driver, constructor, and circuit insights in an interactive **Power BI** dashboard.

---

## 🏗️ Architecture Overview

```text
[Raw F1 Datasets (CSV/JSON)]
           │
           ▼
[ADLS Gen2: Raw Container]
           │
           ▼  (01_ingest_raw_to_ingested.ipynb)
[ADLS Gen2: Ingested Layer (Bronze - Parquet/Delta)]
           │
           ▼  (02_transform_data.ipynb)
[ADLS Gen2: Transformed Layer (Silver - Cleaned & Enriched)]
           │
           ▼  (03_analyze_and_presentation.ipynb)
[ADLS Gen2 / Databricks SQL: Presentation Layer (Gold - Aggregated Views)]
           │
           ▼
[Power BI Interactive Dashboard (F1_Analytics_Dashboard.pdf)]
```

---

## 📂 Pipeline Stages & Files

| File | Medallion Layer | Key Responsibilities |
| :--- | :--- | :--- |
| `01_ingest_raw_to_ingested.ipynb` | **Bronze (Ingested)** | Connects Databricks to ADLS Gen2, enforces explicit schemas on raw F1 CSV/JSON files, appends ingestion timestamps, and writes structured data to the `ingested` container. |
| `02_transform_data.ipynb` | **Silver (Transformed)** | Cleans missing/null values, standardizes column names and data types, deduplicates records, and joins core entities (races, drivers, constructors, results, circuits). |
| `03_analyze_and_presentation.ipynb` | **Gold (Presentation)** | Aggregates business KPIs—driver standings, constructor dominance, podium counts, and circuit performance—into curated analytical views for BI consumption. |
| `F1_Analytics_Dashboard.pdf` | **Reporting & BI** | Multi-page Power BI report built on the Gold layer tables, visualizing championship trends, constructor comparisons, and race analytics. |

---

## 🛠️ Tech Stack

* **Cloud Storage:** Azure Data Lake Storage Gen2 (ADLS Gen2)
* **Data Processing & Compute:** Azure Databricks, Apache Spark (PySpark)
* **Architecture:** Medallion Lakehouse (`Raw` → `Bronze` → `Silver` → `Gold`)
* **Business Intelligence:** Power BI Desktop
* **Languages:** Python, PySpark, SQL

---

## 👤 Author

**Abhishek Sunil**  
* **GitHub:** [@abhisheksunil75-cloud](https://github.com/abhisheksunil75-cloud)  
* **Background:** B.Com (Finance & Taxation) | Certified in Data Science & Advanced AI  
* **Core Skills:** Azure Data Lake Gen2, Azure Databricks (PySpark), Power BI, Python, SQL, AWS
