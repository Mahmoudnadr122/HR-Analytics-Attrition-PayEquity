# HR Analytics & Workforce Attrition Dashboard (Power BI)

An end-to-end Human Resources Business Intelligence project built with **Power BI** on **HRDataset_v14** (311 employees across 36 attributes). The project focuses on helping HR teams and leadership understand employee turnover, compensation patterns, manager effectiveness, and recruitment source quality.

---

## Business Objectives & Key Questions
* **Attrition & Retention:** How high is overall turnover, how much of it is voluntary vs. involuntary, and what are the top termination reasons?
* **Pay Equity & Compensation:** How do salaries vary across departments, roles, performance scores, and demographic groups, and why does the average differ from the median?
* **Manager Effectiveness:** How do engagement, satisfaction, high-performer rates, and attrition vary across direct managers?
* **Recruitment Source Quality:** Which channels bring the highest headcount versus the strongest retention, performance, and diversity representation?

---

## Data Preprocessing & Data Cleaning
* Standardized date columns (`DOB`, `DateofHire`, `DateofTermination`, `LastPerformanceReview_Date`) and numeric/text data types in **Power Query**.
* Cleaned text fields (`Department`, `Position`, `ManagerName`, `RecruitmentSource`, `TermReason`) to remove extra spaces and ensure consistent categorization.
* Preserved `null` termination dates for active employees (`Termd = 0`) and separated active vs. terminated status logic cleanly for accurate turnover and retention calculations.
* Configured custom sorting for ordinal categories such as `PerformanceScore` so visuals display in a logical order.

---

## Data Modeling
* Structured the model around a central employee fact table (`Fact_Employees` at the employee/`EmpID` grain) connected via **One-to-Many (`1:*`)** single-direction relationships to dimension tables (`Dim_Date`, `Dim_Department`, `Dim_Position`, `Dim_Manager`, `Dim_RecruitmentSource`, and employee attributes).
* Managed multiple date dimensions (`DateofHire` as the primary active date relationship and `DateofTermination` via `USERELATIONSHIP` when analyzing termination periods).
* Organized DAX calculations into a dedicated `_Measures` table for maintainability.

---

## Key Insights & Dashboard Walkthrough

### 1. Attrition Rate & Termination Drivers
* Out of **311** total employees, **104** employees terminated (**33.44%** overall attrition rate).
* Top recorded termination reasons include `Another position`, `unhappy`, `more money`, `career change`, and `hours`, highlighting opportunities around career growth, compensation review, and work conditions.

### 2. Pay Equity & Salary Distribution
* Average salary is **$69.98K** compared to a median salary of **$63.03K**, ranging from **$45K** to **$250K**, reflecting the upward pull of executive compensation.
* `Production` represents the largest headcount (**208** employees) with a lower average salary (**~$60.23K**), whereas `IT/IS` (**~$95.49K**) and `Software Engineering` (**~$94.47K**) show higher average compensation.
* Comparing male and female average salaries within individual departments provides a more accurate view of pay equity than looking at company-wide averages alone.

### 3. Manager Effectiveness (Engagement, Satisfaction, Performance & Attrition)
* Overall averages across the workforce sit at **4.12** for `EngagementSurvey` and **3.89** for `EmpSatisfaction`, with **11.90%** high performers (`Exceeds`).
* Tracking `Total Employees`, `Avg Engagement`, `Avg Satisfaction`, `High Performers Rate %`, and `Attrition Rate %` by `ManagerName` reveals wide dispersion across managers—pinpointing teams with elevated attrition or lower engagement that warrant leadership support while accounting for team size.

### 4. Recruitment Source Quality & Workforce Diversity
* `Indeed` (**27.97%**) and `LinkedIn` (**24.44%**) lead total hiring volume, followed by `Google Search` (**15.76%**) and `Employee Referral` (**9.97%**).
* Evaluating headcount alongside `Retention Rate %`, `High Performers Rate %`, and gender/diversity splits shows that high-volume channels do not always deliver the highest retention or diversity balance.

---

## Core DAX Measures
```DAX
Total Employees = DISTINCTCOUNT(Fact_Employees[EmpID])

Terminated Employees = 
CALCULATE(
    [Total Employees],
    Fact_Employees[Termd] = 1
)

Attrition Rate % = 
DIVIDE([Terminated Employees], [Total Employees], 0)

Retention Rate % = 1 - [Attrition Rate %]

Avg Salary = AVERAGE(Fact_Employees[Salary])

Median Salary = MEDIAN(Fact_Employees[Salary])

Avg Engagement = AVERAGE(Fact_Employees[EngagementSurvey])

Avg Satisfaction = AVERAGE(Fact_Employees[EmpSatisfaction])

High Performers = 
CALCULATE(
    [Total Employees],
    Fact_Employees[PerformanceScore] = "Exceeds"
)

High Performer Rate % = 
DIVIDE([High Performers], [Total Employees], 0)

Hiring Share % = 
VAR AllEmployees = 
    CALCULATE(
        [Total Employees],
        ALL(Fact_Employees[RecruitmentSource])
    )
RETURN
DIVIDE([Total Employees], AllEmployees, 0)
```
---
## Repository & Links
* **Project Repository:** [HR-Analytics-Attrition-PayEquity](https://github.com/Mahmoudnadr122/HR-Analytics-Attrition-PayEquity/tree/main)
* **LinkedIn:** [www.linkedin.com/in/mahmoud-al-sharqwai](https://www.linkedin.com/in/mahmoud-al-sharqwai)
* **GitHub:** [https://github.com/Mahmoudnadr122](https://github.com/Mahmoudnadr122)
* **LeetCode:** [https://leetcode.com/u/EaNRsJ6qYN/](https://leetcode.com/u/EaNRsJ6qYN/)
* **Portfolio (JournoPortfolio):** [https://mahmoudal-sharqwai.journoportfolio.com/](https://mahmoudal-sharqwai.journoportfolio.com/)
* **Portfolio (Vercel):** [https://mahmoudal-sharqwaiportfoli.vercel.app/](https://mahmoudal-sharqwaiportfoli.vercel.app/)
* **Upwork:** [https://www.upwork.com/freelancers/~010664adae77ee40f3](https://www.upwork.com/freelancers/~010664adae77ee40f3)
