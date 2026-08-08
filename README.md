# 🏥 Healthcare Analytics --- SQL Portfolio Project

## 📌 Project Overview

This project is a **Healthcare Analytics SQL portfolio project** built
to simulate a real-world hospital database.

The database contains information about **departments, doctors,
patients, appointments, billing, and medications**. The project focuses
on answering practical healthcare and business questions using SQL, with
increasing difficulty from basic filtering and aggregation to **CTEs,
window functions, ranking, running totals, LAG/LEAD analysis, and
contribution calculations**.

The goal is to demonstrate practical SQL skills that are commonly
required in **Data Analyst / Business Analyst** roles.

------------------------------------------------------------------------

## 🎯 Project Objectives

-   Analyze patient and doctor activity
-   Measure hospital and department revenue
-   Identify high-performing doctors and patients
-   Analyze appointment frequency and patient follow-ups
-   Calculate monthly revenue trends
-   Build cumulative revenue analysis
-   Compare doctors against department-level averages
-   Apply ranking techniques within cities and departments
-   Use window functions for time-based analysis
-   Practice SQL data manipulation with `UPDATE`

------------------------------------------------------------------------

## 🗄️ Database Schema

The project uses **MySQL** and contains 6 interconnected tables:

  ------------------------------------------------------------------------
  Table                                      Records Description
  --------------------- ---------------------------- ---------------------
  `departments`                                   25 Hospital departments
                                                     and operational
                                                     details

  `doctors`                                      300 Doctor profiles,
                                                     specialization,
                                                     experience and fees

  `patients`                                     500 Patient demographic
                                                     and medical
                                                     information

  `appointments`                                 500 Patient appointments
                                                     and diagnoses

  `bills`                                        500 Billing, discounts,
                                                     payments and
                                                     insurance

  `medications`                                  500 Medicines prescribed
                                                     to patients
  ------------------------------------------------------------------------

### Main Relationships

``` text
departments
    │
    └── doctors
          │
          ├── patients
          │
          ├── appointments
          │
          ├── bills
          │
          └── medications
```

------------------------------------------------------------------------

## 🛠️ SQL Concepts Used

### Basic SQL

-   `SELECT`
-   `WHERE`
-   `LIMIT`
-   `ORDER BY`
-   `DISTINCT`
-   `LIKE`
-   `CONCAT`

### Aggregation

-   `COUNT()`
-   `SUM()`
-   `AVG()`
-   `GROUP BY`
-   `HAVING`

### Joins

-   `INNER JOIN`
-   Multi-table joins

### Advanced SQL

-   Common Table Expressions (`CTE`)
-   Window Functions
-   `DENSE_RANK()`
-   `LAG()`
-   `LEAD()`
-   `SUM() OVER()`
-   `AVG() OVER()`
-   `PARTITION BY`
-   Running / cumulative totals
-   Percentage contribution
-   Month-over-month revenue comparison
-   `DATEDIFF()`
-   `DATE_FORMAT()`

### Data Manipulation

-   `UPDATE`
-   Validation before and after an update

------------------------------------------------------------------------

## 📊 Key Business Questions Solved

### Patient & Doctor Analysis

1.  List patients with their full name, city and blood group.
2.  Find active doctors with more than 10 years of experience.
3.  Calculate the number of patients treated by each doctor.
4.  Identify doctors who have handled more than 8 appointments using a
    CTE.

### Revenue & Billing Analysis

5.  Calculate paid bills by payment mode and their revenue.
6.  Find the top 5 departments by total revenue.
7.  Identify the highest-paying patients.
8.  Calculate monthly revenue and cumulative revenue.
9.  Calculate monthly revenue growth compared with the previous month.
10. Calculate each patient's revenue and percentage contribution to
    hospital revenue.

### Ranking Analysis

11. Find the top 3 earning patients in each city.
12. Find the top 3 doctors by revenue within each department.
13. Find the top 2 patients by billing amount within each department.
14. Find doctors whose revenue is above the average revenue of their
    department.

### Appointment & Patient Journey Analysis

15. Find the previous appointment for each doctor and calculate the
    number of days between appointments.
16. Find the next appointment for each patient and calculate the days
    until the next appointment.
17. Find patients with at least two appointments and calculate their
    average gap between consecutive appointments.

### Medication Analysis

18. Identify medications prescribed by doctors belonging to departments
    whose names contain `"ology"`.

### Data Modification

19. Increase discounts by 5% for bills with `Pending` payment status and
    validate the update.

------------------------------------------------------------------------

## 🔥 Advanced SQL Highlights

### 1. Top N Within Each Group

The project uses `DENSE_RANK()` with `PARTITION BY` to answer questions
such as:

> Who are the top 3 doctors by revenue within every department?

``` sql
DENSE_RANK() OVER (
    PARTITION BY department_name
    ORDER BY revenue DESC
)
```

This is a common interview and real-world analytics pattern.

------------------------------------------------------------------------

### 2. Running Total

Monthly hospital revenue is converted into a cumulative revenue trend
using:

``` sql
SUM(total_revenue) OVER (
    ORDER BY month_
)
```

This demonstrates the ability to analyze how revenue accumulates over
time.

------------------------------------------------------------------------

### 3. LAG --- Previous Appointment Analysis

The project uses `LAG()` to compare a doctor's current appointment with
the previous appointment:

``` sql
LAG(appointment_date) OVER (
    PARTITION BY doctor_id
    ORDER BY appointment_date
)
```

Combined with `DATEDIFF()`, this calculates the gap between consecutive
appointments.

------------------------------------------------------------------------

### 4. LEAD --- Next Appointment Analysis

`LEAD()` is used to identify the next appointment for each patient:

``` sql
LEAD(appointment_date) OVER (
    PARTITION BY patient_id
    ORDER BY appointment_date
)
```

This can help analyze patient follow-up patterns.

------------------------------------------------------------------------

### 5. Department-Level Revenue Benchmarking

Doctors are compared against the average revenue generated by doctors in
their own department.

This combines:

-   CTEs
-   Aggregation
-   Window functions
-   `PARTITION BY`
-   Conditional filtering

``` sql
AVG(revenue) OVER (
    PARTITION BY department_name
)
```

------------------------------------------------------------------------

### 6. Revenue Contribution %

Each patient's total billing is compared with the hospital's overall
revenue:

``` sql
(revenue * 100 / SUM(revenue) OVER ())
```

This provides a simple way to understand each patient's contribution to
total billing.

------------------------------------------------------------------------

## 📈 Skills Demonstrated

This project demonstrates the ability to:

-   Work with relational healthcare data
-   Join multiple tables
-   Aggregate business metrics
-   Build reusable CTE-based analysis
-   Rank records within groups
-   Analyze sequential events
-   Calculate time differences
-   Create running totals
-   Compare current and previous periods
-   Calculate percentage contribution
-   Perform department-level benchmarking
-   Safely validate data updates

------------------------------------------------------------------------

## 💼 Business Use Cases

The techniques used in this project can be applied to:

-   Hospital revenue reporting
-   Doctor performance analysis
-   Patient retention and follow-up analysis
-   Department performance benchmarking
-   Payment and billing analysis
-   Monthly management reporting
-   Healthcare operations analytics
-   Customer / patient segmentation
-   Financial KPI reporting

------------------------------------------------------------------------

## 🚀 How to Run the Project

### 1. Install MySQL

Use MySQL Server with MySQL Workbench or another MySQL-compatible SQL
client.

### 2. Open the SQL file

Open:

``` text
Ajeet.sql
```

### 3. Execute the script

The script:

1.  Disables foreign-key checks
2.  Creates `Healthcare_Analytics_DB`
3.  Creates all six tables
4.  Creates indexes and relationships
5.  Inserts the dataset
6.  Runs validation and analytical queries

### 4. Select the database

``` sql
USE Healthcare_Analytics_DB;
```

------------------------------------------------------------------------

## 📁 Project Structure

``` text
Healthcare-SQL-Analytics/
│
├── Ajeet.sql
└── README.md
```

------------------------------------------------------------------------

## 🧠 Key Learning Outcomes

Through this project, I practiced SQL from basic querying to advanced
analytical techniques.

The major focus areas were:

**SQL Fundamentals → Joins → Aggregations → CTEs → Window Functions →
Ranking → Time-Series Analysis → Business Analytics**

The project particularly strengthened my understanding of:

-   When to use `GROUP BY` vs window functions
-   How `CTE`s simplify complex queries
-   How `LAG()` and `LEAD()` work with sequential records
-   How `PARTITION BY` enables group-level analytics
-   How to calculate running totals and percentage contribution
-   How to solve real-world business questions using SQL

------------------------------------------------------------------------

## 👤 Author

**Ajeet Kumar**

Aspiring **Data Analyst**

### Core Analytics Skills

`SQL` · `Excel` · `Power BI` · `Python` · `Data Analysis`

------------------------------------------------------------------------

## ⭐ Portfolio Note

This project is part of my SQL/Data Analytics portfolio and is designed
to demonstrate practical SQL problem-solving rather than only syntax
knowledge.

If you find this project useful, feel free to ⭐ the repository.
