# IBM HR Attrition Analysis

![Overview Dashboard](01-overview.png)

## Business Problem
IBM is losing valuable employees. HR wants to understand WHY employees are leaving, WHO is most likely to leave, and WHAT can be done to reduce attrition.

## Dataset
IBM HR Analytics Employee Attrition Dataset
1,470 Employees | 35 Features | Attrition: Yes / No

## Tools Used
Power BI | Power Query | DAX

## Data Cleaning (Power Query)
- Removed duplicates and irrelevant columns (EmployeeCount, StandardHours, Over18)
- Standardized categorical fields (Attrition, Gender, Marital Status, Overtime)
- Created Age Groups, Salary Bands, and Tenure Groups for analysis
- Checked for missing values and fixed data types

## Dashboard - 5 Pages
1. **Overview** - Overview** - Total Employees, Attrition Rate, Attrition by Department
2. **People Factors** - Attrition Analysis** - Attrition by Age, Gender, Marital Status, Overtime
3. **Wor & Pay Factors** - Demographics** - Attrition by Education, Job Role, Distance From Home
4. **Distance & Education Factors** - Performance & Satisfaction** - Job Satisfaction, Environment Satisfaction, Performance Rating vs Attrition
5. **Deep Dive Factors - Monthly Income, Years at Company, Years Since Last Promotion vs Attrition

## Key Insights
1. **Attrition Rate: 16.1% - 237 out of 1,470 employees left**
2. **Overtime is the major driver:** Employees who work Overtime leave at 30.5% vs 10.4% for No Overtime
3. **Young employees leave most:** Age 18-25 have the highest attrition at 35.8%
4. **Low salary = High attrition:** Employees earning < $3k/month leave at 28.6%
5. **Sales Department has highest attrition:** [20.6%, followed by HR at 19.0%
6. **Single employees leave more:** 25.5% vs Married 12.5%
7. **New joiners leave early:** Employees with <2 Years at Company have 29.8% attrition

## Recommendations
1. **Reduce Overtime:** Introduce overtime caps and extra staffing for Sales and R&D teams
2. **Review Pay for Entry-Level Roles:** Increase salary / bonuses for employees earning < $3k with high performance
3. **Focus Retention on First 2 Years:** Create mentorship and onboarding program for new hires
4. **Improve Work-Life Balance:** Offer flexible work for employees with long Distance From Home
