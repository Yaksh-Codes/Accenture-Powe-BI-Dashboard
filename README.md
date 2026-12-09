<div align="center">

# 👥 HR Workforce Analytics Dashboard

### An interactive Power BI report that turns 50,000 employee records and 1M+ HR data rows into clear, actionable people insights.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-7C09DA?style=for-the-badge)
![Data Modelling](https://img.shields.io/badge/Star%20Schema-5B1FA6?style=for-the-badge)
![Data Visualization](https://img.shields.io/badge/Data%20Visualization-2E86C1?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**[🎥 Watch the Video Walkthrough](#-video-walkthrough)** · **[📊 View Insights](docs/INSIGHTS.md)** · **[📚 Data Dictionary](docs/DATA_DICTIONARY.md)**

⭐ *If you find this project useful, please give it a star. It really helps!*

</div>

---

## 📌 Table of Contents
- [Project Overview](#-project-overview)
- [Dashboard Preview](#️-dashboard-preview)
- [Video Walkthrough](#-video-walkthrough)
- [Business Questions Answered](#-business-questions-answered)
- [Key Insights](#-key-insights)
- [Dataset](#-dataset)
- [Data Model](#-data-model)
- [Dashboard Features](#-dashboard-features)
- [Tools & Skills](#️-tools--skills)
- [Repository Structure](#️-repository-structure)
- [How to Run](#-how-to-run)
- [Recommendations](#-recommendations)
- [Author](#-author)

---

## 🎯 Project Overview

This project analyses the workforce of a large organisation with **50,000 employees across 15 departments, 12 Indian cities and 10 job levels**.

It builds a **five-page, interactive Power BI dashboard** on a **star-schema data model** that lets HR leaders track headcount, attrition, pay, performance, training and hiring at a glance, and drill down by **department, location, job level and gender** to find what drives (or hurts) people performance.

## 🖼️ Dashboard Preview

> 📸 Add your dashboard screenshots to the `images/` folder using the names below and they will appear here.

| | |
|---|---|
| ![Workforce Overview](images/workforce_overview.png) | ![Attrition & Retention](images/attrition_retention.png) |
| **1. Workforce Overview** | **2. Attrition & Retention** |
| ![Compensation](images/compensation.png) | ![Performance & Promotion](images/performance_promotion.png) |
| **3. Compensation** | **4. Performance & Promotion** |

![Executive Summary](images/executive_summary.png)
**5. Executive Summary**

## 🎥 Video Walkthrough

**▶️ [Click here to watch the full project walkthrough](https://drive.google.com/file/d/1k8zuybO6M4V0dQEsYfUYVTwHvYdIFIlX/view?usp=drive_link)**

## ❓ Business Questions Answered

1. How large is the workforce, and how is it spread across **departments, locations and gender**?
2. What is the **attrition rate**, and **who is leaving and why**?
3. Is **pay** consistent across departments, job levels, locations and gender?
4. How are employees **performing, getting promoted and completing training**?
5. How efficient is the **recruitment funnel** from applicant to retained employee?
6. Which **departments need leadership attention** (Department Health Score)?

## 💡 Key Insights

| Metric | Value |
|---|---|
| 👥 Total Employees | **50,000** |
| ✅ Active Employees | **48,006** |
| 🚪 Total Attrition | **8,000 (16.0%)** |
| 📅 Average Tenure | **10.3 years** |
| 💰 Total Payroll | **₹15,724 Cr** |
| 💵 Average Salary | **₹31.4 LPA** |
| 🌟 Average Performance Rating | **3.58 / 5** |
| 📈 Promotion Rate | **8.94%** |
| 🎓 Training Completion | **92.0%** |

- **Attrition hotspots:** **Finance (16.8%)** and **Data Science (16.7%)** have the highest department attrition; **Analytics (15.2%)** has the lowest.
- **Location:** **Bengaluru (17.0%)** and **Noida (16.8%)** lead on attrition; **Indore (15.0%)** is lowest.
- **Why people leave:** **Better Salary** is the top exit reason (1,636), followed closely by Relocation, Career Growth, Personal Reasons and Work-Life Balance.
- **Experience drain:** Most leavers are experienced staff, with **15+ years' tenure (2,119)** and **5–10 years (2,015)** leading, while **0–2 years (590)** is lowest.
- **Pay equity:** Average pay is almost identical for men (₹31.50 LPA) and women (₹31.36 LPA), a **gender pay gap of only 0.44%**.
- **Promotions:** **Technology** has the highest promotion rate at **9.29%**.
- **Recruitment funnel:** 274,824 applied → 110,007 interviewed → 50,142 offered → 39,906 joined → 25,121 retained, with a steady **~10,000 joiners per year**.
- **Workforce mix:** Gender ratio is **61 : 39** (Male : Female).

👉 Full analysis in [docs/INSIGHTS.md](docs/INSIGHTS.md)

## 📂 Dataset

- **Files:** 11 CSV files in the [`data/`](data/) folder (5 dimension tables, 6 fact tables)
- **Size:** about **1 million rows** in total (largest: `FactRecruitment` with 500,000 rows)
- **Period:** 2022 – 2025 (calendar table and recruitment dates)
- **Coverage:** employees, departments, locations, job levels, salary and compensation, attrition reasons, performance ratings, training courses and recruitment stages

| Table | Rows | Type |
|---|---:|---|
| `DimEmployee` | 50,000 | Dimension |
| `DimDepartment` | 15 | Dimension |
| `DimLocation` | 12 | Dimension |
| `DimJobLevel` | 10 | Dimension |
| `DimDate` | 1,461 | Dimension |
| `FactWorkforce` | 50,000 | Fact |
| `FactCompensation` | 50,000 | Fact |
| `FactAttrition` | 8,000 | Fact |
| `FactPerformance` | 150,000 | Fact |
| `FactTraining` | 250,000 | Fact |
| `FactRecruitment` | 500,000 | Fact |

See the full [Data Dictionary](docs/DATA_DICTIONARY.md).

## 🧩 Data Model

A **star schema** with `DimEmployee` as the central hub.

```mermaid
erDiagram
    DimDepartment ||--o{ DimEmployee : "DepartmentID"
    DimLocation   ||--o{ DimEmployee : "LocationID"
    DimJobLevel   ||--o{ DimEmployee : "JobLevelID"
    DimEmployee   ||--|| FactWorkforce : "EmployeeID"
    DimEmployee   ||--|| FactCompensation : "EmployeeID"
    DimEmployee   ||--|| FactAttrition : "EmployeeID"
    DimEmployee   ||--o{ FactPerformance : "EmployeeID"
    DimEmployee   ||--o{ FactTraining : "EmployeeID"
    DimDepartment ||--o{ FactRecruitment : "DepartmentID"
    DimLocation   ||--o{ FactRecruitment : "LocationID"
    DimDate       ||--o{ FactRecruitment : "DateKey"
```

## ✨ Dashboard Features

- **5 report pages:** Workforce Overview, Attrition & Retention, Compensation, Performance & Promotion, Executive Summary
- **KPI cards:** Total / Active Employees, Attrition & Retention Rate, Avg Tenure, Gender Ratio, Payroll, Avg / Median / Max Salary, Avg Rating, Promotion Rate, High Performers, Training Completion
- **Slicers (filters):** Year, Quarter, Department, Location, Job Level, Gender
- **Workforce:** employees by department, composition by gender, hiring trend, location map, department summary table
- **Attrition:** by department, reason, tenure band, gender, location and high-risk segment (treemap)
- **Compensation:** salary distribution, pay by department, job level, location and gender, salary vs experience (scatter)
- **Performance:** rating distribution, promotions by department, training completion by course, high performers by location, talent scorecard
- **Executive Summary:** lifecycle funnel, workforce cost treemap, attrition vs salary scatter, **Department Health Scorecard** with colour-coded scores
- **Navigation:** left-side page buttons, consistent purple theme (1920 × 1080, fit-to-page)

## 🛠️ Tools & Skills

| Tool | Purpose |
|---|---|
| **Power BI Desktop** | Data modelling, visuals, interactivity |
| **DAX** | Measures, calculated columns and Health Score |
| **Power Query** | Data loading and cleaning |
| **CSV** | Source data |

**Skills demonstrated:** data modelling · DAX · KPI design · dashboard storytelling · HR analytics · business analysis

## 🗂️ Repository Structure

```
hr-workforce-analytics-power-bi/
├── dashboard/
│   └── Practical_Report_4__PR_4_.pbix
├── data/
│   ├── DimDate.csv
│   ├── DimDepartment.csv
│   ├── DimEmployee.csv
│   ├── DimJobLevel.csv
│   ├── DimLocation.csv
│   ├── FactAttrition.csv
│   ├── FactCompensation.csv
│   ├── FactPerformance.csv
│   ├── FactRecruitment.csv
│   ├── FactTraining.csv
│   └── FactWorkforce.csv
├── docs/
│   ├── DATA_DICTIONARY.md
│   └── INSIGHTS.md
├── images/
│   └── workforce_overview.png
│   └── attrition_retention.png
│   └── compensation.png
│   └── performance_promotion.png
│   └── executive_summary.png
│
├── LICENSE
├── .gitignore
└── README.md
```

## 🚀 How to Run

1. **Download** or clone this repository
   ```bash
   git clone https://github.com/Yaksh-Codes/hr-workforce-analytics-power-bi.git
   ```
2. Install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (free, Windows)
3. Open `dashboard/Practical_Report_4__PR_4_.pbix`
4. If Power BI asks for the data, go to **Home → Transform data → Data source settings** and point each table to its CSV in the `data/` folder
5. Click **Refresh** and start exploring!

## ✅ Recommendations

1. **Focus retention on experienced staff.** Most leavers have 5+ years of tenure, so build career paths and recognition for senior employees.
2. **Review pay and career growth.** Better Salary and Career Growth are the top two exit reasons.
3. **Look closely at Finance and Data Science**, the highest-attrition departments, and at **Bengaluru and Noida**, the highest-attrition cities.
4. **Improve funnel conversion.** Only about 40% of interviewed candidates reach the offer stage, and only 63% of joiners are retained, so strengthen interview selection and onboarding.
5. **Keep up the strong pay equity** (0.44% gender gap) and 92% training completion.
6. **Fix the data gaps.** Add hire and exit dates so monthly attrition and promotion trends can be tracked, and reconcile the attrition and active-status flags.

## 👤 Author

**Yaksh Patel**
🔗 [LinkedIn](https://www.linkedin.com/in/Yaksh19)
💻 [GitHub](https://github.com/Yaksh-Codes)
📧 patelyaksh190@gmail.com

---

<div align="center">

### ⭐ Found this helpful? Give it a star and share it! ⭐

</div>
