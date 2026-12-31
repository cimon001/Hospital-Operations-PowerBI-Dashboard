# Hospital Operations Analysis & Business Intelligence Dashboard (Power BI)

An end-to-end **Power BI Business Intelligence** project analyzing hospital operations for the fictional **NorthStar Multi-Specialist Hospital** (2024–2026). The project covers the complete analytics workflow — from raw data inspection and cleaning in Excel, to dimensional modelling in Power Query, DAX KPI calculations, and an interactive **5-page Power BI dashboard**.

> **Disclaimer:** The dataset used in this project is **synthetic and illustrative**, created solely for learning and institutional training purposes. It does not represent real patient records or actual hospital operations and must not be used for clinical, financial, or administrative decisions.

---

## Project Highlights

- **Dataset Scale:** 120,000 rows × 40 columns (synthetic hospital operations data; currency in INR `₹`)
- **Data Model:** Star schema centered on `Fact_Admission` with dimension tables (`Dim_Patient`, `Dim_Doctor`, `Dim_Department`, `Dim_Hospital`, `Dim_Diagnosis`, `Dim_Medical_Condition`, `Dim_Date`)
- **Dashboard:** 5 interactive pages with cross-filtering, navigation sidebar, reset-filter button, and slicers (`Gender`, `Department`, `Year & Month`, `Doctor`, `Surgery_Name`, `Condition`)
- **Power BI File Included:** `Hospital_Operation_Dashboard4.0.pbix` (self-contained Power BI Desktop report with embedded data model). *Note: the standalone `.pbip` pointer file was excluded because its companion `.Report` / `.SemanticModel` folders are not present.*

---

## Downloads (Power BI File & Datasets)

Because the `.pbix`, `.csv`, and `.xlsx` files exceed GitHub's standard 50 MB file warning threshold, they are hosted directly under [**Release v1.0.0**](https://github.com/cimon001/Hospital-Operations-PowerBI-Dashboard/releases/tag/v1.0.0) for fast, direct download (no Git LFS required):

| File | Size | Description | Download |
| --- | --- | --- | --- |
| `Hospital_Operation_Dashboard4.0.pbix` | 60.08 MB | Complete Power BI Desktop dashboard (all 5 pages + embedded data model) | [Download PBIX](https://github.com/cimon001/Hospital-Operations-PowerBI-Dashboard/releases/download/v1.0.0/Hospital_Operation_Dashboard4.0.pbix) |
| `Hospital_Operation_DataCleanedFile.xlsx` | 88.13 MB | Cleaned working Excel workbook | [Download XLSX](https://github.com/cimon001/Hospital-Operations-PowerBI-Dashboard/releases/download/v1.0.0/Hospital_Operation_DataCleanedFile.xlsx) |
| `Hospital_Operations_Dataset.Uncleaned.csv` | 52.66 MB | Raw synthetic dataset (`120,000` rows × `40` columns) | [Download CSV](https://github.com/cimon001/Hospital-Operations-PowerBI-Dashboard/releases/download/v1.0.0/Hospital_Operations_Dataset.Uncleaned.csv) |

---

## Dashboard Previews

> **Note:** The KPI values visible in the screenshots below reflect the slicer state at capture time (**Year & Month: `2026`**, all other slicers set to `All`).

### 1. Hospital Overview
High-level summary of admissions, patients, revenue, and average length of stay, along with monthly admission trends, department-wise admission volume, and admission-type breakdown (Elective, Urgent, Emergency, Referral).

- **KPIs (2026):** `37.852K` Total Admissions | `37.852K` Total Patients | `₹ 1.93bn` Total Revenue | `4.13 Days` Avg LOS

![Hospital Overview Dashboard](images/1.png)

---

### 2. Patient Demographic & Geography
Demographic profile covering gender distribution, age groups, geographic distribution across Indian states, and top 10 cities by patient count.

- **KPIs (2026):** `37.852K` Total Patients | `46.34` Avg. Age | `18K` Female (`48.4%`) | `18K` Male (`48.5%`)

![Patient Demographic & Geography Dashboard](images/2.png)

---

### 3. Clinical & Doctor Analysis
Workload and service indicators by doctor and specialization, top 5 doctors by admission count, diagnosis category distribution, and emergency severity breakdown.

- **KPIs (2026):** `21` Total Doctors | `3.66` Avg. Satisfaction Score | `₹ 1.08K` Avg. Consultation Fee | `0.19` (19%) 30-Day Readmission Rate

![Clinical & Doctor Analysis Dashboard](images/3.png)

---

### 4. Surgery & Financial Analysis
Tracks surgical volume, monthly surgery trend, surgery cost by department, billing breakdown across insurance types, and top 10 surgery procedures.

- **KPIs (2026):** `8K` Total Surgeries | `₹ 829.01M` Total Surgery Cost | `₹ 21.90K` Avg. Surgery Cost | `₹ 51.11K` Avg. Bill Amount

![Surgery & Financial Analysis Dashboard](images/4.png)

---

### 5. Disease by Patient Analysis
Analyzes distinct patient counts across medical conditions, condition breakdowns by age group and gender, and average length of stay by medical condition.

- **KPIs (2026):** `37.852K` Total Patients | `40` Medical Conditions | `15` Total Cities | `4.13 Days` Avg LOS

![Disease by Patient Analysis Dashboard](images/5.png)

---

## Repository Structure

```text
├── Hospital_Operations_Presentation.pptx       # Project presentation slides
├── Hospital_Operations_Report.pdf              # Detailed project report (PDF)
├── Hospital_Operations_Report (1).docx         # Detailed project report (Word)
├── images/                                     # Dashboard preview screenshots
│   ├── 1.png                                   # Page 1: Hospital Overview
│   ├── 2.png                                   # Page 2: Patient Demographic & Geography
│   ├── 3.png                                   # Page 3: Clinical & Doctor Analysis
│   ├── 4.png                                   # Page 4: Surgery & Financial Analysis
│   └── 5.png                                   # Page 5: Disease by Patient Analysis
├── .gitignore
└── README.md

Hosted in GitHub Release v1.0.0 (large files):
├── Hospital_Operation_Dashboard4.0.pbix        # Complete Power BI Desktop dashboard (60.08 MB)
├── Hospital_Operation_DataCleanedFile.xlsx     # Cleaned working Excel workbook (88.13 MB)
└── Hospital_Operations_Dataset.Uncleaned.csv   # Raw synthetic dataset (52.66 MB)
```

---

## Methodology & Workflow

```text
Raw CSV → Data Inspection → Cleaning & Quality Checks (Excel) → Power Query Transformation
        → Star-Schema Data Model → DAX Measures → Interactive Visuals → Validation & Documentation
```

### Data Quality Review (Raw Source)
| Check | Source Observation |
| --- | --- |
| Total Rows | 120,000 |
| Distinct `Admission_ID` | 119,027 (973 repeated rows) |
| Distinct `Patient_ID` | 119,027 |
| Missing `Age` | 1,810 |
| Missing `Length_of_Stay_Days` | 255 |
| Missing `Total_Bill_INR` | 2,254 |
| Missing `Satisfaction_Score` | 5,402 |

### Data Model (Star Schema)
- **Fact Table:** `Fact_Admission` (admission-level records, keys, dates, numeric measures)
- **Dimension Tables:** `Dim_Patient`, `Dim_Doctor`, `Dim_Department`, `Dim_Hospital`, `Dim_Diagnosis`, `Dim_Medical_Condition`, `Dim_Date`

### Sample DAX Measures
```dax
Total Admissions = DISTINCTCOUNT(Fact_Admission[Admission_ID])

Total Patients = DISTINCTCOUNT(Fact_Admission[Patient_ID])

Total Doctors = DISTINCTCOUNT(Fact_Admission[Doctor_ID])

Avg Satisfaction = AVERAGE(Fact_Admission[Satisfaction_Score])

Avg Consultation Fee = AVERAGE(Fact_Admission[Consultation_Fee_INR])

Avg LOS = AVERAGE(Fact_Admission[Length_of_Stay_Days])

Total Surgeries =
CALCULATE(
    DISTINCTCOUNT(Fact_Admission[Admission_ID]),
    Fact_Admission[Surgery_Required] = "Yes"
)

30-Day Readmission Rate =
DIVIDE(
    CALCULATE(
        DISTINCTCOUNT(Fact_Admission[Admission_ID]),
        Fact_Admission[Readmitted_30D] = "Yes"
    ),
    DISTINCTCOUNT(Fact_Admission[Admission_ID]),
    0
)
```

*(Note: Column names in the sample DAX use source-style naming; check the exact table/column names inside the `.pbix` model if reusing.)*

---

## Tools & Technologies

- **Microsoft Power BI Desktop** — Data modelling, DAX measures, interactive visuals & report design
- **Power Query Editor** — ETL transformations, deduplication, and star-schema table creation
- **DAX (Data Analysis Expressions)** — KPIs, distinct counts, ratios, and filtered aggregations
- **Microsoft Excel** — Data inspection, cleaning (`TRIM`, `LOWER`, `EXACT`, `IF`, `SWITCH`, `COUNTBLANK`, `INDEX`), and quality reporting

---

## How to Use

1. Download `Hospital_Operation_Dashboard4.0.pbix` from [**Release v1.0.0**](https://github.com/cimon001/Hospital-Operations-PowerBI-Dashboard/releases/tag/v1.0.0) (along with the CSV/Excel datasets if you want to explore the source data).
2. Install **Microsoft Power BI Desktop** (Windows).
3. Open `Hospital_Operation_Dashboard4.0.pbix`.
4. Use the sidebar navigation buttons and top slicers to explore all 5 dashboard pages.
5. Check `Hospital_Operations_Report.pdf` and `Hospital_Operations_Presentation.pptx` in the repository for full project documentation and presentation slides.

---

## Project Details

- **Author:** Cimon (`cimon001`)
- **Project Title:** Hospital Operations Analysis and Business Intelligence Dashboard Using Power BI
- **Type:** Institutional Training Project (Excellence Technology, Chandigarh)
- **Training Guide:** Ms. Robina Dogra
- **Programme:** Bachelor of Computer Applications (BCA) — Guru Nanak Dev University College, Phillaur
- **Training Period:** 24 June 2026 – 23 January 2027
