HR Analytics Dashboard (Power BI)
An interactive Power BI dashboard that analyzes employee attrition for 1,417 employees. It shows who leaves, where, and what the leavers have in common.
Business Questions
•	How many employees leave, and what is the attrition rate?
•	Which departments, roles and salary bands lose the most people?
•	Does age, experience, gender or job satisfaction affect attrition?
Dataset
•	File: HR_Analytics_dataset.csv
•	Size: 1,480 rows and 37 columns in the raw file
•	Source: [add the dataset name and link here]
•	Key columns: Department, JobRole, Age and AgeGroup, Gender, SalarySlab, JobSatisfaction, OverTime, BusinessTravel, MaritalStatus, YearsatCompany, TotalExperience(Years), Attrition (Yes or No)
Data cleaning (Power Query)
•	Removed rows with missing values (63 rows), which left 1,417 employees
•	Checked data types and column names
•	Used the existing AgeGroup and SalarySlab columns for grouping
•	Built the measures in DAX
Tools Used
•	Power BI Desktop: data modeling, DAX measures and dashboard design
•	Power Query: data cleaning
Dashboard Overview
KPI cards
•	Total employees: 1,417
•	Active employees: 1,186
•	Attrition count: 231
•	Attrition rate: 16.3% (attrition count divided by total employees)
•	Average age: 36.94
•	Average experience: 7.04 years (average years at the company)
Visuals
•	Attrition by department (donut)
•	Attrition by salary slab (bars)
•	Attrition by job role and job satisfaction (matrix)
•	Age group distribution
•	Department-wise employee count
•	Attrition by gender
•	Attrition trend by experience
Slicers
•	Department and age group. Click a selected slicer button again to clear it.
Key Insights
1. Overall
•	231 of 1,417 employees left, an attrition rate of 16.3%
2. By department
•	Sales: 52 of 207 left, 25.1% (highest rate)
•	Human Resources: 9 of 39 left, 23.1%
•	Administration: 84 of 406 left, 20.7% (most leavers in total, 36% of all leavers)
•	IT: 30 of 166 left, 18.1%
•	Marketing: 10 of 64 left, 15.6%
•	Finance: 3 of 23 left, 13.0%
•	Operations: 43 of 512 left, 8.4% (largest team, lowest rate)
3. By job role
•	Sales Representatives leave the most: 34 of 83 (41.0%)
•	Laboratory Technicians lose the most people in total: 59 of 247 (23.9%)
•	Research Directors (2.6%) and Managers (5.0%) rarely leave
4. By age and experience
•	Employees aged 18-25 have the highest attrition: 37.6%, against 9.2% for ages 36-45
•	Employees with 0-2 years at the company: 30.2%, against 6.4% for those with 11-20 years
•	Attrition is mostly an early-career and early-tenure issue
5. By gender
•	Male attrition is 17.2% and female attrition is 15.0%, a small gap
•	63% of leavers are men mostly because men are about 60% of the workforce (850 of 1,417)
