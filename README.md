# Power-BI-HR-Analytics-Dashboard
<img width="1225" height="679" alt="image" src="https://github.com/user-attachments/assets/ceed8cfa-c8be-41a3-bf0f-06352a8eed42" />

# HR Analytics Dashboard (Power BI)

An interactive Power BI dashboard that explores employee attrition: who is leaving, and from which groups.

![HR Analytics Dashboard](dashboard.png)

## Key figures

| Metric | Value |
|---|---|
| Total employees | 1,480 |
| Employees who left | 238 |
| Attrition rate | 16.08% |
| Average age | 36.9 |
| Average monthly income | 6,505 |
| Average performance rating | 3.15 |

## Key insights

- **Age:** the 18–25 group has the highest attrition rate (35.8%).
- **Job role:** Sales Representatives leave most often (39.3%), followed by Laboratory Technicians (23.8%) and Human Resources (23.1%).
- **Department:** Sales has the highest rate (20.7%), although Research & Development has the most leavers (133).
- **Salary:** attrition is 21.6% for employees earning up to 5k, against 3.8% above 15k.
- **Tenure:** about 35% of employees with one year or less at the company have left.

## Dashboard features

- KPI cards for headcount, attrition rate, average age, income and performance rating
- Attrition breakdowns by department, gender, education field, job role, age group, salary slab and years at company
- Slicers for department, gender, age group and marital status

## DAX used

```dax
AttritionCount = IF('HR_Analytics (1)'[Attrition] = "Yes", 1, 0)

AttritionRate % =
DIVIDE(
    SUM('HR_Analytics (1)'[AttritionCount]),
    SUM('HR_Analytics (1)'[EmployeeCount]),
    0
)
```

`AttritionCount` is a calculated column and `AttritionRate %` is a measure.

## Tools

Power BI Desktop, DAX

## Dataset

HR analytics dataset from Kaggle.

## How to use

1. Download `HR_dashboard_analytics_anudip_final.pbix`.
2. Open it in Power BI Desktop.
3. Use the slicers to filter the dashboard.
