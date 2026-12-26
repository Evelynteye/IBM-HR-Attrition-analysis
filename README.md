# IBM HR Attrition Analysis

![Overview](Overview.png)

![People Factors](People%20%26%20Work-Factors.png)

![Work and Pay Factors](Work%20%26%20Pay-Factors.png)

![Distance and Education Factors](Distance%20%26%20Education-Factors.png)

![Deep Dive Factors](Deep-Dive-Factors.png)

## Business Problem
The company is losing employees. HR wants to understand why they leave, who is most likely to leave, and what can be done to reduce attrition.

## Dataset
IBM HR Analytics Employee Attrition Dataset
1,470 employees | 35 features | Attrition: Yes / No

## Tools Used
Power BI | Power Query | DAX

## Data Cleaning (Power Query)
- Removed duplicates and irrelevant columns (EmployeeCount, StandardHours, Over18)
- Standardized categorical fields (Attrition, Gender, Marital Status, Overtime)
- Created age groups, salary bands and tenure groups
- Checked for missing values and fixed data types

## Dashboard: 5 Pages
1. **Overview:** Attrition by job role, job level and years at company
2. **People Factors:** Age, gender, travel, marital status and department
3. **Work & Pay Factors:** Overtime, job satisfaction, pay, promotion and work-life balance
4. **Distance & Education Factors:** Commute distance and income by education
5. **Deep Dive Factors:** Environment, relationships, job involvement and education

## Key Insights
1. **Attrition rate is 16.1%:** 237 of 1,470 employees left
2. **Overtime is a major driver:** 30.5% leave with overtime vs 10.4% without
3. **Young employees leave most:** 35.8% attrition at ages 18–25
4. **Low pay goes with higher attrition:** 28.6% for employees earning under $3k a month
5. **Sales has the highest department attrition:** 20.6%, followed by HR at 19.0%
6. **Single employees leave more:** 25.5% vs 12.5% for married employees
7. **New joiners leave early:** 29.8% attrition at 0–2 years

## Recommendations
1. **Reduce overtime:** Set overtime limits and review staffing
2. **Review entry-level pay:** Focus on employees earning under $3k a month
3. **Support the first 2 years:** Improve onboarding and mentorship
4. **Ease long commutes:** Consider flexible work for affected roles
