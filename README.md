<div align="center">

# Healthcare Data Pipeline Project

### From hospital CSV data to a clear Power BI report

**Digital Egypt Pioneers Initiative (DEPI) · Data Engineering · Round 5**  
**Team 4 · Group Code: ALX AIS5 G1**  
**Instructor: Mohamed Hamed**

[Documentation](docs/Healthcare_Data_Pipeline_Project_Documentation.pdf) · [Presentation](docs/Healthcare_Data_Pipeline_Project_Presentation.pdf) · [Pipeline notebooks](src/) · [Dashboards](#power-bi-report)

</div>

![Hospital Data project infographic — Team 4](images/project_infographic.png)

## Project overview

We turn **nine CA Hospital CSV files**, with **93 columns** and **70,000 bills**, into reporting tables on Databricks and a **four-page Power BI report**.

Our two main questions are:

1. **Which denied insurance claims need follow-up?** We examine denials, reasons and appeal outcomes.
2. **Which departments produce the largest billed amounts?** We compare visits, bill values and clinical charges.

The input is nine source files. The output is a repeatable data pipeline, 13 Gold tables, four report pages and project documentation. Note that the four report pages do not map one-to-one to four database tables.

> This is a synthetic educational dataset. Billed amounts, recorded payments and appeal outcomes are distinct measures: department billing does not equal profit, and an approved appeal does not by itself confirm cash received.

## Team 4

| Team member | Role and contributions |
|---|---|
| **Ahmed Atef** | Team leader; meetings and follow-up, dataset comparison, dashboard design and Power BI report |
| **Moataz Alaa** | Architecture and roadmap, Bronze and Silver pipelines, Git collaboration and Workflow setup |
| **Youssef Mahmoud** | Requirements and documentation, Gold model and Power BI handoff files |
| **Mohamed Mounir** | Cloud storage and workspace setup, data-source explanation |
| **Ahmed Yakout** | Review and presentation support |

The roles and contributions above reflect each team member's work on the project.

## Dataset

Source: [CA Hospital Dataset — Q1 2025](https://www.kaggle.com/datasets/rajkumarpadmanabhan/ca-hospital-dataset-q1-2025/data), by **Rajkumar Padmanabhan** on Kaggle.

| Source file | What it contains |
|---|---|
| `patients` | Patient information |
| `providers` | Providers and specialties |
| `encounters` | Visits, departments and visit types |
| `diagnoses` | Diagnoses linked to visits |
| `procedures` | Procedures and their charges |
| `medications` | Medication lines and charges |
| `lab_tests` | Tests, results and status |
| `claims_and_billing` | Bills, recorded payments and insurance claims |
| `denials` | Denial reasons, appeals and outcomes |

## Architecture and workflow

**CSV files → Bronze → Silver → Gold → Power BI**

The project uses a Databricks lakehouse with PySpark, Delta Lake and Unity Catalog. A Databricks Workflow runs the three pipeline notebooks in order.

| Layer | What our implementation does | Output |
|---|---|---|
| **Bronze** | Reads the nine CSV files using explicit string schemas and preserves their source values | Nine raw Delta tables |
| **Silver** | Reads Bronze tables, casts dates and numeric fields, and applies selected cleaning rules | Nine typed Delta tables |
| **Gold** | Combines billing context and prepares dimensions and separate clinical detail | 13 reporting tables |
| **Power BI** | Uses relationships and DAX measures to answer the business questions | Four report pages |

Our notebooks overwrite their output tables on each run. Bronze serves as a raw reference layer, so overwriting it does not compromise an immutable backup. Additional exploratory checks are in `silver_data_profiling.ipynb`.

### Saved Workflow run

![Databricks Workflow — saved successful run](images/job_run.png)

The saved screenshot shows a successful manual run on **5 December 2026**, with three tasks and a total duration of **2 minutes 30 seconds**. It is execution evidence for that run, not a performance benchmark or proof of a schedule.

## Gold model: a billing star with supporting detail

![Main billing star](images/billing_star_image_2.png)

`fact_billing` contains **one row per bill**. Its seven dimensions describe the patient, provider, department, payer, diagnosis, denial reason and date.

Four separate clinical detail tables preserve diagnosis, procedure, medication and lab-test records. `dim_procedure` supplies the procedure lookup. Together: **8 core billing tables + 5 supporting tables = 13 Gold tables**.

- Calculate billed totals from `fact_billing` to avoid counting one bill again for every medication or procedure.
- Use shared dimensions to filter the tables; the intended reporting contract avoids direct fact-to-fact relationships.
- Use one `dim_date` calendar with different date roles. Visit date is the normal active role; claim, denial and appeal dates require the appropriate measures.
- Clinical line records remain detail records; they are not aggregated summaries.

<details>
<summary><strong>View the full 13-table model and bilingual schema</strong></summary>

![Full Gold model](images/data_model_v2_image_1.svg)

![Bilingual Gold schema](images/data_model_v2_image_2.svg)

</details>

## Power BI report

The screenshots below show our final report. The original higher-resolution exports are included where available; they preserve the report's actual labels and values.

### 1. Overview

Total billed value, recorded payments, visit types and department contribution.

[![Hospital revenue overview](images/dashboard_page_1_overview.png)](images/dashboard_page_1_overview.png)

### 2. Revenue Cycle

Denied claims, appeal outcomes and cases that remain unresolved.

[![Revenue cycle report](images/dashboard_page_2_revenue_cycle.png)](images/dashboard_page_2_revenue_cycle.png)

### 3. Departments

Department bill values, visit counts and differences in clinical charges.

[![Department report](images/dashboard_page_3_departments.png)](images/dashboard_page_3_departments.png)

### 4. Action Plan

Cases to review, denial reasons and possible follow-up actions.

[![Action plan report](images/dashboard_page_4_action_plan.png)](images/dashboard_page_4_action_plan.png)

### Key figures from our analysis

| Measure | Value |
|---|---:|
| Bills | 70,000 |
| Billed amount | $112.90 million |
| Recorded paid amount | $72.85 million |
| Denied amount | $9.65 million |
| Insurance claims denied | 5,998 of 59,638 — about 10.06% |
| Top three departments' share of billed value | 43.89% |

Self-pay bills are excluded from the insurance-denial denominator. Some report labels use "revenue" or "recovered"; interpret them using the billed-value and appeal-outcome definitions above. The screenshots preserve the delivered report, including its existing labels.

## Documentation and presentation

Click a cover to open its PDF.

| Complete project documentation | Project presentation |
|:---:|:---:|
| [![Documentation cover](images/documentation_preview.png)](docs/Healthcare_Data_Pipeline_Project_Documentation.pdf) | [![Presentation cover](images/presentation_preview.png)](docs/Healthcare_Data_Pipeline_Project_Presentation.pdf) |
| [Open the full documentation](docs/Healthcare_Data_Pipeline_Project_Documentation.pdf) | [Open the presentation](docs/Healthcare_Data_Pipeline_Project_Presentation.pdf) |

The documentation PDF combines **Project Planning and Management**, **Literature Review**, **Requirements Gathering**, **Final Project Report**, and **System Analysis and Design**.

Additional files: [Planning](docs/01_Project_Planning_and_Management.pdf) · [Literature review](docs/02_Literature_Review.pdf) · [Requirements](docs/03_Requirements_Gathering.pdf) · [Project proposal](docs/Project%20Proposal%20Group%204.docx).

## Repository structure

```text
NHA-5-018/
├── src/
│   ├── 01_bronze_ingest.ipynb
│   ├── 02_silver_transform.ipynb
│   ├── 03_gold_model.ipynb
│   └── silver_data_profiling.ipynb
├── docs/                 # Documentation, presentation and supporting documents
├── images/               # Infographic, report screenshots, diagrams and previews
└── README.md
```

## Getting started

1. Download the source dataset and upload the nine CSV files to `/Volumes/ca_hospital_data/default/ca_hospital_dataset`.
2. Review the notebook catalog/schema settings and write behavior before running. Our Gold notebook targets `ca_hospital_data.gold`.
3. Run `01_bronze_ingest` → `02_silver_transform` → `03_gold_model`, after confirming source-column compatibility.
4. Run the separate profiling notebook for its additional checks.
5. Connect Power BI to the selected Gold schema, configure the required relationships and measures, and refresh the report.

## Technology stack

**Databricks Free Edition · Python · PySpark · Delta Lake · Unity Catalog · Databricks Workflows · Power BI · DAX · GitHub**

## Acknowledgements

Thank you to **DEPI** for the Data Engineering training, **Mohamed Hamed** for guidance and project feedback, and all five team members for their collaboration.

---

**DEPI · Data Engineering · Team 4 · ALX AIS5 G1**
