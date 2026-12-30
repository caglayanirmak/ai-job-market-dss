# Global AI Job Market — Decision Support System 

End-to-end **Decision Support System (DSS)** analyzing **36,250 global AI job postings** across 108 countries (`CC0-1.0`, Dec 2026 snapshot) to evaluate salary bands, skill requirements, and data quality risks.

![Market Overview](powerbi/1.%20Piyasa%20Nabz%C4%B1%20Dashboard.png)

## Key Findings
- **Salary transparency:** Only **7.55%** (2,736 / 36,250) explain the salary; after removing 40 quality-flagged rows, **2,696 clean postings** (7.44%) remain.
- **US concentration:** **78.2%** (2,108) of clean salary postings are US-based; country × role groups with `n >= 20` occur exclusively in the US.
- **Comprehensive Comparison:** Raw mean (**$300,475**) vs. median (**$202,500**) differs by **$97,975** due to extreme records. After cleaning, mean drops to **$207,112** (median **$202,500**, IQR **$147,500 – $255,350**).
- **Top demanded skills** (across 35,935 postings with skill tags; 465 canonical skills matched): **Python** (65.6%), **Collaboration** (46.5%), **Leadership** (39.2%), **Large Language Models** (36.2%), **SQL** (32.5%).

## Dashboard Pages (Power BI)
1. **1. Piyasa Nabzı:** KPIs, complete-month trend (`>= 2025`), work arrangement, and role category demand.
2. **2. Ücret, Deneyim ve Rol:** Seniority level, demand–salary scatter (`n >= 20`), and quartile breakdown.
3. **3. Karar Laboratuvarı:** Independent scenario filtering by seniority, role category, country (`n >= 20`), and work model.
4. **4. Veri Kalitesi:** Raw vs. clean comparison, `salary_disclosed` split, and 40 flagged outlier records.
5. **5. Beceri ve Rol Analizi:** Top 20 skills by requirement tier, category penetration, and role–skill matrix.

Full methodology and findings: [Küresel Yapay Zeka İş Piyasası Karar Destek Sistemi (PDF)](K%C3%BCresel%20Yapay%20Zeka%20%C4%B0%C5%9F%20Piyasas%C4%B1%20Karar%20Destek%20Sistemi%20Rapor.pdf)

## Data Model
![Data Model]

- **Tools:** Power BI Desktop (Star-like schema, DAX), Python (`pandas`), Jupyter Notebook.
- **Clean salary rule:** `salary_disclosed = TRUE` AND `salary_quality_flag IS BLANK`.
- **Note:** `job_locations.csv` was excluded from the model because all 10 overlapping columns match `ai_jobs.csv` with no differences.
- **Full raw data:** All CSV files are provided under **Releases** (`v1.0`) to keep the repository lightweight.
