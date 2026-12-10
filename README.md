<div align="center">

# HR Attrition Dashboard (Power BI)

### Who leaves, and from which departments, roles and levels

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures-0E7490?style=for-the-badge)
![HR analytics](https://img.shields.io/badge/Domain-HR%20Analytics-63A537?style=for-the-badge)

[**Question**](#the-question) &nbsp;•&nbsp; [**Key results**](#key-results) &nbsp;•&nbsp; [**Dashboard**](#the-dashboard) &nbsp;•&nbsp; [**What stands out**](#what-stands-out) &nbsp;•&nbsp; [**Limits**](#limits)

</div>

## The question

A company wants to understand staff turnover. **Which departments, roles, levels and kinds of employee lose the most people?**

## Key results

| Measure | Value |
|---|---|
| Employees | **1,470** |
| Leavers (attrition) | **237** |
| Active employees | **1,233** |
| Attrition rate | **16.1%** |
| Men and women who left | 150 of 882 men (17.0%) and 87 of 588 women (14.8%) |
| Departments | Sales 92 leavers, Research & Development 133, Human Resources 12 |

## The dashboard

One page with headline cards, and attrition shown against active employees by department, job role, gender, education, education field, job level and age band. Buttons filter by attrition (No or Yes) and marital status.

<div align="center">
<img src="assets/hr_attrition_dashboard.png" alt="HR attrition dashboard built in Power BI" width="900">
</div>

## What stands out

The dashboard shows leavers beside active staff, so rates can be read from it. These were recalculated from `data/HR_Data.xlsx` and match the dashboard's counts.

| Group | Leavers | Headcount | Attrition rate |
|---|---|---|---|
| Under 25 | 38 | 97 | **39.2%** |
| 25 to 34 | 112 | 554 | 20.2% |
| 35 to 44 | 51 | 505 | 10.1% |
| 45 to 54 | 25 | 245 | 10.2% |
| Over 55 | 11 | 69 | 15.9% |
| Job Level 1 | 143 | 543 | **26.3%** |
| Job Levels 2 to 5 | 94 | 927 | 10.1% |
| Sales Representative | 33 | 83 | **39.8%** |
| Laboratory Technician | 62 | 259 | 23.9% |
| Human Resources (role) | 12 | 52 | 23.1% |
| Research Director | 2 | 80 | 2.5% |
| Manager | 5 | 102 | 4.9% |
| Sales department | 92 | 446 | 20.6% |
| Human Resources department | 12 | 63 | 19.0% |
| Research & Development department | 133 | 961 | 13.8% |
| Single | 120 | 470 | **25.5%** |
| Married | 84 | 673 | 12.5% |
| Divorced | 33 | 327 | 10.1% |
| Works overtime | 127 | 416 | **30.5%** |
| No overtime | 110 | 1,054 | 10.4% |

- **Youth and junior grade matter most.** About four in ten employees under 25 left, and more than a quarter of Level 1 staff.
- **Research & Development has the most leavers (133)** because it is by far the biggest department. Its rate (13.8%) is the lowest. Sales has the highest rate (20.6%), driven by Sales Representatives, of whom 40% left.
- **Overtime is the strongest single signal** in the data, though it is not on the dashboard. Overtime workers leave at three times the rate of the rest.
- **Education is a weak signal.** Rates by education level range from 10.4% (Doctorate) to 18.2% (High School).

## Limits

- The dashboard has no overtime, income, tenure or satisfaction view, which the data shows matter most. Adding overtime and job satisfaction would make it more useful.
- Associations from one snapshot; nothing shows these factors cause people to leave.
- Small groups (Research Director, 80 employees; Education Field Human Resources, 27) give unstable rates.
- The headline card "EMPs No" holds the employee count, not a count of employees who answered No.
- Dashboard buttons filter the whole page, so a combination of filters can leave very small counts.

## Files

| File | Purpose |
|---|---|
| `reports/HR_Attrition_Analysis_Presentation.pptx` | Presentation (PowerPoint) |
| `reports/HR_Attrition_Analysis_Report.docx` | Written report (Word) |
| `HR_Attrition_Dashboard.pbix` | The Power BI Desktop report |
| `DAX_Measures.md` | The four DAX measures behind the headline cards |
| `HR Attrition Dashboard.pdf` | PDF export of the dashboard |
| `data/HR_Data.xlsx` | Employee data (1,470 rows, 39 columns, including the age-band and attrition-label helper columns) |
| `assets/hr_attrition_dashboard.png` | Image of the dashboard used above |

An Excel version of the same analysis is in the [Excel HR attrition dashboard](https://github.com/Ogheneughwe/Amdor-employee-attrition-dashboard).

## Author

**Ogheneughwe Godwin AKISE**, Data Scientist

[LinkedIn](https://www.linkedin.com/in/ogheneughwe-akise) · [GitHub](https://github.com/Ogheneughwe) · [X](https://x.com/ogheneughwe)
