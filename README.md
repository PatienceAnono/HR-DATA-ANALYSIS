# 👩‍💼 HR Employee Distribution Analysis

![SQL](https://img.shields.io/badge/SQL-272D78?style=flat-square&logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-3386C7?style=flat-square&logo=powerbi&logoColor=F2C811)
![Excel](https://img.shields.io/badge/CSV_Outputs-2EC4B6?style=flat-square)

A workforce analytics project that cleans a raw HR dataset with SQL, answers key workforce questions, and presents the results in a Power BI employee distribution report.

---

## 📌 Business Questions

1. What is the gender, race and age breakdown of the workforce?
2. How many employees work at headquarters versus remotely?
3. How are employees spread across states?
4. What is the average length of employment, overall and by department?
5. Which departments have the highest turnover?
6. How has headcount changed over time (hires, terminations and net change)?
7. How are job titles and genders distributed across departments?

---

## 📁 Data

| Item | Detail |
|:--|:--|
| Source file | `Human Resources.csv` |
| Records | 22,214 employee records |
| Fields | id, name, birthdate, gender, race, department, job title, location, hire date, termination date, city, state |
| Period | Hires from 2000 to 2020 |

---

## 🧠 Approach

1. **Data cleaning (SQL):** standardised the mixed birthdate and hire date formats, converted termination dates to a proper date type and derived employee age, so the analysis focuses on 17,482 current employees.
2. **Analysis (SQL):** wrote one query per business question and exported each result to CSV.
3. **Reporting (Power BI):** built the HR Employee Distribution Report from the query outputs.

---

## 📊 Key Findings

| Area | Finding |
|:--|:--|
| Gender | 8,911 male, 8,090 female and 481 non-conforming employees |
| Location | 13,107 at headquarters (about 75%) and 4,375 remote (about 25%) |
| States | Ohio dominates with 14,144 employees, followed by Pennsylvania (892) and Illinois (698) |
| Age | The 35 to 44 group is the largest (5,046), followed by 25 to 34 (4,894) and 45 to 54 (4,869) |
| Race | White employees are the largest group (4,987), followed by Two or More Races (2,867) |
| Tenure | Average length of employment is 8 years. Sales and Marketing average 9, Legal and Product Management 7 |
| Turnover | Auditing has the highest termination rate (18.0%), then Legal (15.4%) and Training (13.1%). Marketing has the lowest (10.0%) |
| Headcount trend | Net change grew from 87.7% in 2000 to 95.9% in 2020, as terminations fell from 197 (2001) to 40 (2020) |

---

## 💡 Recommendations

- **Review Auditing and Legal retention.** These small teams lose people at the highest rates, so each exit has a large impact.
- **Support remote staff.** A quarter of the workforce is remote, so engagement and career development should not be headquarters-focused.
- **Watch the pipeline of younger talent.** Only 1,259 employees are aged 18 to 24, which may limit future succession.

---

## 📂 Repository Contents

| File | Description |
|:--|:--|
| `Human Resources.csv` | Raw HR dataset |
| `HR Employee Report.pbix` | Power BI report file |
| `HR Employee Report.pdf` | Exported report for quick viewing |
| `gender.csv`, `race.csv`, `age_group.csv`, `age_group_gender.csv` | Demographic query outputs |
| `location.csv`, `state.csv` | Location query outputs |
| `avg_length_employment.csv`, `avg_tenure.csv` | Tenure query outputs |
| `turnover_rate.csv`, `employee_change.csv` | Turnover and headcount trend outputs |
| `gender_department.csv`, `job_title.csv` | Department and job title outputs |

---

## 🛠️ Tools

- **SQL** for data cleaning and analysis
- **Power BI** for the report and visuals

---

<sub>Part of Patience Anono's analytics portfolio. See more at [padataanalytics.com](https://www.padataanalytics.com) and [github.com/PatienceAnono](https://github.com/PatienceAnono).</sub>
