# Hospital Visits: Data Cleaning & Analysis in MySQL, with a Tableau Dashboard

A SQL project on a deliberately messy hospital dataset: cleaning a visits table and two small dimension tables in MySQL, answering ten business questions about departments, doctors and admission times, then presenting the results in a Tableau dashboard.

**Tools:** MySQL 8, MySQL Workbench, Excel (pivot tables), Tableau Public

**Dashboard:** [Hospital Visits Dashboard on Tableau Public](https://public.tableau.com/app/profile/mostafa.abbas4775/viz/Book1-fixed/Dashboard1)

---

## Project Goals

1. Clean a visits table that contains duplicate rows, inconsistent text, impossible dates and wrong data types.
2. Answer questions a hospital operations team would actually ask: where the visits come from, when they arrive, and who sees them.
3. Show the same analysis in a dashboard, so the numbers are readable without SQL.

## Dataset

[Hospital Operations Synthetic](https://www.kaggle.com/datasets/sunil123kumar/hospital-operations-synthetic) on Kaggle. It is a synthetic hospital dataset with seven tables (patients, doctors, departments, visits, appointments, satisfaction, readmissions) and errors injected on purpose so the data has to be cleaned before it can be trusted.

This project works on three of those tables:

| Table | What it holds |
|---|---|
| `visits` | One row per hospital visit: visit and discharge dates, admission time, department, doctor, visit type, severity, diagnosis |
| `doctors` | 73 doctors with a doctor ID and a name |
| `departments` | 12 departments with a name and an expected share of visits |

The raw tables are imported as they are and never modified. All work happens on copies (`visits2`, `doctors2`).

## Files

This repository holds the documentation for the project. The SQL script, the cleaned CSV export and the Excel workbook with the pivot tables were built locally and are **available on request**.

| File | What it is |
|---|---|
| `README.md` | Project documentation (this file) |

## Data Cleaning

Worked on `visits2`, a copy of the raw table. Each step is a separate block in the script, with an English comment header.

| Problem found | Fix |
|---|---|
| 120 duplicate rows | Removed with `ROW_NUMBER() OVER (PARTITION BY ...)`, keeping `row_num = 1` |
| Extra spaces and inconsistent casing in text columns (`visit_type`, `severity`, ...) | `TRIM()`, then `DISTINCT` checks until `visit_type` came down from 4 values to 2 (`Inpatient`, `Outpatient`) |
| Empty strings stored as text | Converted to real `NULL` |
| Dates in two formats, plus impossible values (`2025-13-45`, `31-02-2025`, `not_a_date`, `00-00-0000`) | `/` unified to `-` with `REPLACE`, impossible values set to `NULL` with a `REGEXP` check, then `ALTER TABLE ... MODIFY admission_date DATE` |
| `admission_time` stored as text, with 240 rows at `00:00:00` (2% of the table, far above chance) | Treated as missing and set to `NULL`, column converted to `TIME` |
| Doctor IDs that do not exist in the `doctors` table (valid IDs are 100–172) | Set to `NULL` instead of joining to a wrong doctor |
| `departments` (12 rows) and `doctors` | Checked for duplicates, empty values and gaps in the IDs; both were clean |

Validation queries at the end of the script count the remaining `NULL`s per column and confirm the row count is still 12,000.

## Analysis Questions

The questions are written as English comment headers in the script, the same way as the cleaning steps.

```sql
-- Q1: How many visits are there in total?
-- Q2: How many visits does each department have?
-- Q3: How many visits does each doctor have, and who are the top 5?
-- Q4: How many visits are there in each month?
-- Q5: Which hour of the day has the most visits?
-- Q6: How many visits have missing (NULL) department or doctor?
-- Q7: How many visits does each department have, with department names? (JOIN visits2 with departments)
-- Q8: Who are the top 5 doctors by number of visits, with their names? (JOIN visits2 with doctors)
-- Q9: Which doctor has the most visits in each department? Show department name, doctor name, and number of visits. (JOIN visits2, doctors2, departments)
-- Q10: What is the top doctor (most visits) in each department? (uses ROW_NUMBER() OVER PARTITION BY)
```

Q1–Q6 work on one table with `GROUP BY`. Q7 and Q8 add a `JOIN` so the numbers get names instead of IDs. Q9 joins three tables and lists every doctor with their visit count per department. Q10 takes that result one step further: two CTEs and `ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY visits DESC)` keep exactly one row per department, so each department comes back with a single top doctor.

## Key Findings

**Volume and departments**
- 12,000 visits in total. All 12 departments together add up to exactly 12,000, so every visit has a department.
- Emergency is the busiest department (2,106 visits), then General Medicine (1,904) and Cardiology (1,175). The first two alone are about a third of all visits.

**Doctors**
- The busiest doctor by visits is Dr. Suresh Gupta with 747, followed by Dr. Anita Rao with 675.
- 120 visits have no doctor recorded. They are excluded from any query that joins to the `doctors` table, which is why the doctor figures are slightly lower than the department figures.
- Many doctors in Cardiology appear with only one visit, which may point to a department mismatch in the data. Not confirmed.

**When visits happen**
- The busiest hours are 9:00–12:00, around 1,280–1,300 visits per hour, with 12:00 the single highest hour at 1,303.
- There is a second, smaller wave at 16:00–18:00 (around 1,040–1,070 per hour). Between the two waves, and late at night, volume is low.
- 240 visits have no admission time, so they do not appear in the hourly view.
- Grouped into parts of the day: Morning 4,476 visits (about 38% of the 11,760 visits that have a time), then Afternoon, Evening, and Night with 649.

**Time period**
- Admission dates run from December 2024 to August 2026: 519 visits in 2024 (all in December), 6,474 in 2025, 4,997 in 2026 up to August.
- 10 visits have no admission date.
- Months 9–11 show around 550–600 visits against roughly 1,100–1,250 in the other months. Because 2024 only has December, part of that dip is the shape of the dataset rather than a real seasonal pattern; it needs a per-year check before being read as seasonality.

**Visit type and severity**
- Walk-In 4,802, Elective 4,775, Emergency 2,423.
- About 9.8% of visits are `CRITICAL`; the rest split across `HIGH`, `MEDIUM` and `LOW`.

## Excel Layer

The cleaned table was exported from Workbench and worked on in Excel, following the same structure as my earlier [Bike Buyers project](https://github.com/mostafa-abbas-data/bike-buyers-excel-dashboard):

- a work sheet with derived columns: `admission_month`, `admission_year`, `admission_hour`, `los_days` (length of stay = discharge − admission), `time_of_day` (Morning 6–12, Afternoon 12–17, Evening 17–22, Night) and `month_part` (days 1–10, 11–20, 21–31)
- one pivot table per question
- a dashboard sheet with charts and slicers for year, visit type and department

One problem worth writing down: the year slicer showed a `1900` item that did not exist in the data. The data was fine; the pivot cache was still holding an old item. Fixed with PivotTable Options → Data → "Number of items to retain per field" = None, then Refresh.

## Tableau Dashboard

[Hospital Visits Dashboard](https://public.tableau.com/app/profile/mostafa.abbas4775/viz/Book1-fixed/Dashboard1) on Tableau Public, built from a clean CSV export of `visits2` (12,000 rows, 17 columns, derived columns stored as values). Four sheets:

1. Monthly Visits, a line chart of visits by month of admission
2. Visits by Severity
3. Visits by Time of Day
4. Visits by Department

## Skills Shown

`ROW_NUMBER()` and `PARTITION BY` · CTEs · multi-table `JOIN`s · `GROUP BY` with `ORDER BY` · `TRIM` and value standardisation · `REGEXP` validation · `STR_TO_DATE` and `REPLACE` · `ALTER TABLE` type changes · `NULL` handling · data validation with row counts · pivot tables and slicers · Tableau sheets and dashboard

## Notes

- Two different doctors share the name "Dr. Anita Rao" (IDs 100 and 124, different specialties and departments). Grouping by name merged them and inflated the count; grouping by `doctor_id` is correct. This is the reason every doctor query in the script groups by `doctor_id`.
- MySQL error 1055 (`ONLY_FULL_GROUP_BY`) came up on the three-table join: every non-aggregated column in the `SELECT` has to be in the `GROUP BY`.
- Some of this data is synthetic and deliberately broken. The cleaning steps are real, but the numbers describe a generated hospital, not a real one.
