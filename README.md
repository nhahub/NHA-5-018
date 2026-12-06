# Healthcare Data Pipeline Project

**Digital Egypt Pioneers Initiative (DEPI) — Data Engineering Final Project**

An end-to-end hospital analytics pipeline that turns nine synthetic CA Hospital CSV files
(93 columns, ~70,000 bills) into a medallion data warehouse on Databricks and a four-page
Power BI report. The project answers two business questions:

1. **Where do denied insurance claims remain unresolved?** (revenue-cycle follow-up)
2. **Which departments contribute the largest billed amounts?** (department billing)

> ⚠️ This is an educational project using **synthetic data**. It does not support patient
> treatment or real hospital financial decisions. Billed value, recorded paid value, and
> appeal outcomes have different meanings — department billing is not profit.

## 📊 Dataset

The nine source CSV files come from the [CA Hospital Dataset (Q1 2025)](https://www.kaggle.com/datasets/rajkumarpadmanabhan/ca-hospital-dataset-q1-2025/data)
by Rajkumar Padmanabhan, available on Kaggle.

## 🏗️ Architecture

This project is built on the **Medallion Architecture** (Bronze → Silver → Gold) implemented
on **Databricks** using a **Data Lakehouse** paradigm. The lakehouse combines the scalability
and low-cost storage of a data lake with the ACID transactions, schema enforcement, and
governance of a data warehouse — all on top of Delta Lake tables managed by Unity Catalog.

Each medallion tier plays a distinct role in the lakehouse:

- 🥉 **Bronze (raw layer):** landing zone where the nine CSV files are ingested as-is with
  schema enforcement — preserving a faithful, immutable copy of the source data.
- 🥈 **Silver (cleansed layer):** validated, deduplicated, and typed datasets produced by
  PySpark transformations and data-quality checks, ready for analysis.
- 🥇 **Gold (curated layer):** business-ready star-schema models aggregated for reporting,
  consumed directly by Power BI.

Because everything lives in a single lakehouse, raw files, curated tables, and reporting
models share one governed environment — no separate data warehouse or ETL tooling required.

- **Platform:** Databricks Free Edition, PySpark, Delta Lake tables, Unity Catalog
- **Bronze:** schema-enforced raw ingestion of all nine source tables (string types)
- **Silver:** type casts (dates, numerics), cleaning, and quality checks per table
- **Gold:** 13 reporting tables — a billing star with seven dimensions, four clinical
  detail tables, a procedure lookup, and one shared calendar (`dim_date`)
- **Reporting:** Power BI with four pages — Overview, Revenue Cycle, Departments, Action Plan
- **Orchestration:** Databricks Workflows (see `images/job_run.png` for run evidence)

## 📁 Repository Structure

```
NHA-5-018/
├── src/
│   ├── 01_bronze_ingest.ipynb        # Raw CSV ingestion into Delta bronze tables
│   ├── 02_silver_transform.ipynb     # Cleansing, casting, and silver transforms
│   ├── 03_gold_model.ipynb           # Dimension/fact modeling for reporting
│   └── silver_data_profiling.ipynb   # Source profiling and data-quality checks
├── docs/
│   ├── Healthcare_Data_Pipeline_Project_Documentation.pdf  # Full project documentation
│   └── Healthcare_Data_Pipeline_Project_Presentation.pdf   # Project presentation slides
├── images/                            # Infographic, dashboard screenshots, data model & star diagrams
└── README.md
```

## 🚀 Getting Started

1. Download the [CA Hospital Dataset (Q1 2025)](https://www.kaggle.com/datasets/rajkumarpadmanabhan/ca-hospital-dataset-q1-2025/data)
   and upload the nine CSVs to a Databricks volume
   (`/Volumes/ca_hospital_data/default/ca_hospital_dataset`).
2. Run the notebooks in order: `01_bronze_ingest` → `02_silver_transform` → `03_gold_model`.
3. Profile data quality with `silver_data_profiling.ipynb` as needed.
4. Connect Power BI to the Gold schema and open the four report pages
   (screenshots in `images/`).

## 📄 Documentation

Full project documentation — including planning and management, literature review,
requirements gathering, the final project report, and system analysis & design — is
available in [`docs/Healthcare_Data_Pipeline_Project_Documentation.pdf`](docs/Healthcare_Data_Pipeline_Project_Documentation.pdf).

The project presentation slides are available in
[`docs/Healthcare_Data_Pipeline_Project_Presentation.pdf`](docs/Healthcare_Data_Pipeline_Project_Presentation.pdf).

### Project Infographic

![Project Infographic](images/project_infographic.jpg)

| Page | Screenshot |
|------|------------|
| Overview | `images/dashboard_page_1_overview.jpg` |
| Revenue Cycle | `images/dashboard_page_2_revenue_cycle.jpg` |
| Departments | `images/dashboard_page_3_departments.jpg` |
| Action Plan | `images/dashboard_page_4_action_plan.jpg` |

## 👥 Team

| Member | Role / Contributions |
|--------|----------------------|
| **Ahmed Atef** | Team Leader — meetings, follow-up, dataset comparison, dashboard design, Power BI report |
| **Moataz Alaa** | Architecture, roadmap, Bronze & Silver pipelines, Git collaboration, Workflow setup |
| **Youssef Mahmoud** | Requirements, documentation, Gold model, Power BI handoff files |
| **Mohamed Mounir** | Cloud storage and workspace setup, data-source explanation |
| **Ahmed Yakout** | Team member — review and presentation support |

## 🙏 Acknowledgements

- **[Digital Egypt Pioneers Initiative (DEPI)](https://depi.gov.eg/)** — for providing the
  Data Engineering track, training, and platform through which this final project was delivered.
- **Mohamed Hamed** — our instructor, for his guidance, feedback, and support throughout the
  project, from initial technical direction to the final review.
- **The team members** — Ahmed Atef, Moataz Alaa, Youssef Mahmoud, Mohamed Mounir, and
  Ahmed Yakout — for their collaboration and contributions across planning, data engineering,
  modeling, documentation, and reporting.

---

*DEPI · Data Engineering Final Project · Instructor: Mohamed Hamed*
