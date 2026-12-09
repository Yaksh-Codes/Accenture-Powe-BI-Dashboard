# 📚 Data Dictionary

All source data is stored as CSV files in the `data/` folder. Salaries are in Indian Rupees (₹).
**LPA** = ₹ ÷ 100,000 · **Cr** = ₹ ÷ 10,000,000.

## Dimension Tables

### `DimEmployee` (50,000 rows)
| Column | Type | Description |
|---|---|---|
| `EmployeeID` | Text | Unique employee ID (e.g. E0000001), primary key |
| `EmployeeName` | Text | Employee name |
| `Gender` | Text | Male / Female |
| `DepartmentID` | Integer | Foreign key to `DimDepartment` |
| `LocationID` | Integer | Foreign key to `DimLocation` |
| `JobLevelID` | Integer | Foreign key to `DimJobLevel` |

### `DimDepartment` (15 rows)
| Column | Type | Description |
|---|---|---|
| `DepartmentID` | Integer | Primary key |
| `DepartmentName` | Text | Technology, Consulting, Operations, Strategy, Finance, HR, Marketing, Data Science, Cloud, Cyber Security, SAP, AI & ML, Legal, Analytics, PMO |

### `DimLocation` (12 rows)
| Column | Type | Description |
|---|---|---|
| `LocationID` | Integer | Primary key |
| `City` | Text | Bengaluru, Hyderabad, Pune, Mumbai, Chennai, Gurugram, Noida, Kolkata, Ahmedabad, Jaipur, Kochi, Indore |
| `Country` | Text | Added in Power BI ("India") so the maps place cities correctly |

### `DimJobLevel` (10 rows)
| Column | Type | Description |
|---|---|---|
| `JobLevelID` | Integer | Primary key |
| `JobLevel` | Text | Intern, Analyst, Senior Analyst, Consultant, Senior Consultant, Manager, Senior Manager, Associate Director, Director, Partner |

### `DimDate` (1,461 rows)
| Column | Type | Description |
|---|---|---|
| `DateKey` | Integer | Primary key, format YYYYMMDD |
| `Date` | Date | Calendar date (01-Jan-2022 to 31-Dec-2025) |
| `Year` | Integer | Calendar year |
| `Quarter` | Integer | Quarter number (1–4) |
| `Month` | Integer | Month number (1–12) |

## Fact Tables

### `FactWorkforce` (50,000 rows, one per employee)
| Column | Type | Description |
|---|---|---|
| `EmployeeID` | Text | Foreign key to `DimEmployee` |
| `CurrentSalary` | Integer | Current annual salary (₹) |
| `TenureYears` | Decimal | Years with the company |
| `YearsExperience` | Decimal | Total years of work experience |
| `IsActive` | Integer | 1 = active, 0 = inactive |

### `FactCompensation` (50,000 rows, one per employee)
| Column | Type | Description |
|---|---|---|
| `EmployeeID` | Text | Foreign key to `DimEmployee` |
| `BaseSalary` | Integer | Base salary (₹) |
| `Bonus` | Integer | Bonus (₹) |
| `VariablePay` | Integer | Variable pay (₹) |

### `FactAttrition` (8,000 rows, one per leaver)
| Column | Type | Description |
|---|---|---|
| `EmployeeID` | Text | Foreign key to `DimEmployee` |
| `AttritionReason` | Text | Better Salary, Relocation, Career Growth, Personal Reasons, Work Life Balance |

### `FactPerformance` (150,000 rows)
| Column | Type | Description |
|---|---|---|
| `EmployeeID` | Text | Foreign key to `DimEmployee` |
| `PerformanceRating` | Integer | Rating from 1 (low) to 5 (outstanding) |
| `PromotedFlag` | Integer | 1 = promoted |
| `HighPerformerFlag` | Integer | 1 = high performer |

### `FactTraining` (250,000 rows)
| Column | Type | Description |
|---|---|---|
| `EmployeeID` | Text | Foreign key to `DimEmployee` |
| `CompletedFlag` | Integer | 1 = completed, 0 = pending |
| `CourseCategory` | Text | AI, Cloud, Cyber Security, Data Science, Leadership, SAP, Soft Skills |

### `FactRecruitment` (500,000 rows)
| Column | Type | Description |
|---|---|---|
| `CandidateID` | Text | Unique candidate ID |
| `EmployeeID` | Text | Linked employee, if hired (relationship is inactive in the model) |
| `DateKey` | Integer | Foreign key to `DimDate` |
| `DepartmentID` | Integer | Foreign key to `DimDepartment` |
| `LocationID` | Integer | Foreign key to `DimLocation` |
| `Source` | Text | Referral, LinkedIn, Consultancy, Campus, Naukri, Indeed |
| `Stage` | Text | Applied, Interviewed, Offered, Joined, Retained |

## Calculated Columns (created in Power BI)

| Table | Column | Logic |
|---|---|---|
| `FactWorkforce` | `Salary LPA` | `CurrentSalary / 100000` |
| `FactWorkforce` | `Salary Band` | 0-6, 6-12, 12-20, 20-30, 30-40, 40+ (LPA) |
| `FactWorkforce` | `Tenure Band` | 0-2, 2-5, 5-10, 10-15, 15+ years |
| `FactCompensation` | `Total CTC` | `BaseSalary + Bonus + VariablePay` |
| `FactRecruitment` | `Stage Order` | Applied = 1 … Retained = 5 (used to sort the funnel) |

## Key Measures

| Measure | Definition |
|---|---|
| Total Employees | Distinct count of `EmployeeID` in `DimEmployee` |
| Active Employees | Rows in `FactWorkforce` where `IsActive = 1` |
| Total Attrition | Distinct leavers in `FactAttrition` |
| Attrition Rate | Total Attrition ÷ Total Employees |
| Retention Rate | 1 − Attrition Rate |
| Avg Exit Tenure | Average `TenureYears` of employees in `FactAttrition` |
| Avg Salary (LPA) | Average `CurrentSalary` ÷ 100,000 |
| Total Payroll (Cr) | Sum of `CurrentSalary` ÷ 10,000,000 |
| Gender Pay Gap % | (Male avg salary − Female avg salary) ÷ Male avg salary |
| Avg Rating | Average `PerformanceRating` |
| Promotion Rate | Average `PromotedFlag` |
| High Performer % | Employees with a high-performer flag ÷ Total Employees |
| Training Completion % | Average `CompletedFlag` |
| New Hires | Recruitment rows with `Stage = "Joined"` |
| Health Score | Weighted score (0–100) of attrition, rating, promotion and training |

## Data Notes
- `FactAttrition` lists 8,000 leavers, but `FactWorkforce[IsActive]` marks only 1,994 as inactive. Attrition is calculated from `FactAttrition`.
- Only `FactRecruitment` has dates, so monthly trends are available for hiring only.
- The data has no age or business-unit column, so **Tenure Band** is used instead of an age-group view.
