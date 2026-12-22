# HR Attrition Dashboard

An interactive Power BI dashboard analyzing employee attrition in an HR dataset of 1,470 employees.

![Dashboard](dashboard.png)

## Key insights
- **16.1%** of employees left the company.
- **Sales** has the highest attrition by department (20.6%), followed by HR (19.0%). R&D is lowest (13.8%).
- Employees aged **18-25** leave the most (35.8%).
- Employees working **overtime** leave at 30.5%, compared to 10.4% for those who do not.
- Attrition is highest among those earning **under 5k** (21.8%) and lowest at **15k+** (3.8%).
- Employees with the lowest job satisfaction (level 1) leave at 22.8%, compared to 11.3% at level 4.

## Data cleaning (Power Query)
- Removed 10 duplicate employee records (1,480 to 1,470 rows).
- Standardized inconsistent values in `BusinessTravel` (`TravelRarely` to `Travel_Rarely`).
- Removed columns with a single constant value.
- Created an `AgeOrder` column to sort age groups correctly.

## Dashboard features
- Donut chart for overall attrition rate
- 100% stacked charts by department, age group, overtime, salary and job satisfaction
- Department slicer to filter all visuals

## Tools
Power BI, Power Query, Excel/CSV

## Dataset
IBM HR Analytics dataset ([Kaggle](https://www.kaggle.com/datasets/anshika2301/hr-analytics-dataset) — training/sample data, not real employee data).

## Files
- `HR_Attrition_Dashboard.pbix`: Power BI report
- `HR_Analytics.csv`: dataset
- `dashboard.png`: screenshot

