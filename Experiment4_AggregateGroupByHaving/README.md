# Experiment 4: Aggregate Functions, Group By and Having Clause

## AIM
To study and implement aggregate functions, GROUP BY, and HAVING clause with suitable examples.

## THEORY

### Aggregate Functions
These perform calculations on a set of values and return a single value.

- **MIN()** – Smallest value  
- **MAX()** – Largest value  
- **COUNT()** – Number of rows  
- **SUM()** – Total of values  
- **AVG()** – Average of values

**Syntax:**
```sql
SELECT AGG_FUNC(column_name) FROM table_name WHERE condition;
```
### GROUP BY
Groups records with the same values in specified columns.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name;
```
### HAVING
Filters the grouped records based on aggregate conditions.
**Syntax:**
```sql
SELECT column_name, AGG_FUNC(column_name)
FROM table_name
GROUP BY column_name
HAVING condition;
```

**Question 1**
--
How many patients are covered by each insurance company?

Sample table:Insurance Table

name               type
-----------------  ----------
InsuranceID        INTEGER
PatientID          INTEGER
InsuranceCompany   TEXT
PolicyNumber       TEXT
PolicyHolder       TEXT
ValidityPeriod     TEXT

```sql
SELECT InsuranceCompany, COUNT(DISTINCT PatientID) AS TotalPatients
FROM Insurance
GROUP BY InsuranceCompany 
ORDER BY InsuranceCompany;
```

**Output:**

<img width="837" height="762" alt="image" src="https://github.com/user-attachments/assets/ef4f3d0d-de04-468b-b0d7-bd6770608997" />


**Question 2**
---
How many doctors specialize in each medical specialty?

Sample table:Doctors Table



For example:

Result
Specialty          TotalDocto
-----------------  ----------
Gastroenterology   1
Neurology          1
Obstetrics         3
Ophthalmology      1
Orthopedics        1
Pediatrics         2
Urology            1


```sql
SELECT Specialty, COUNT(DoctorID) AS TotalDoctors
FROM Doctors
GROUP BY Specialty 
ORDER BY Specialty;
```

**Output:**

<img width="823" height="763" alt="image" src="https://github.com/user-attachments/assets/076a6866-b545-474a-a225-ed70bdc4bd52" />


**Question 3**
---
How many medical records were created in each month?

Sample table:MedicalRecords Table



For example:

Result
Month       TotalRecords
----------  ------------
2023-12     2
2024-01     6
2024-02     2


```sql
SELECT 
strftime('%Y-%m',Date) AS Month,
COUNT(*) AS TotalRecords
FROM MedicalRecords
GROUP BY Month
ORDER BY Month;
```

**Output:**

<img width="846" height="540" alt="image" src="https://github.com/user-attachments/assets/a23cce64-d87d-4a8e-af15-3f91ea88d293" />


**Question 4**
---
Write a SQL query to find  how many employees work in California?

Table: employee

name        type
----------  ----------
id          INTEGER
name        TEXT
age         INTEGER
city        TEXT
income      INTEGER

```sql
SELECT COUNT (*) AS employees_in_california
FROM employee
WHERE city = 'California';
```

**Output:**

<img width="815" height="405" alt="image" src="https://github.com/user-attachments/assets/9d93fe16-fe5a-472d-8660-874805b7222e" />


**Question 5**
---
Write a SQL query to find the maximum purchase amount.

Sample table: orders

ord_no      purch_amt   ord_date    customer_id  salesman_id

----------  ----------  ----------  -----------  -----------

70001       150.5       2012-10-05  3005         5002

70009       270.65      2012-09-10  3001         5005

70002       65.26       2012-10-05  3002         5001

```sql
SELECT MAX(purch_amt) AS MAXIMUM
FROM orders;

```

**Output:**

<img width="838" height="432" alt="image" src="https://github.com/user-attachments/assets/c7d6fe85-0841-4453-84ae-33c8895b3378" />


**Question 6**
---
Write a SQL query to find the minimum purchase amount.

Sample table: orders

ord_no      purch_amt   ord_date    customer_id  salesman_id

----------  ----------  ----------  -----------  -----------

70001       150.5       2012-10-05  3005         5002

70009       270.65      2012-09-10  3001         5005

70002       65.26       2012-10-05  3002         5001

 -- Paste Question 6 here

```sql
SELECT MIN(purch_amt) AS MINIMUM
FROM orders;
```

**Output:**

<img width="827" height="418" alt="image" src="https://github.com/user-attachments/assets/8db5f13a-3f1d-497b-9017-72c40f925309" />


**Question 7**
---
Write a SQL query to find the customer with longest name?

Table: customer

name        type
----------  ----------
id          INTEGER
name        TEXT
city        TEXT
email       TEXT
phone       INTEGER

```sql
SELECT name, LENGTH(name) AS length
FROM customer
ORDER BY length DESC
LIMIT 1;
```

**Output:**

<img width="823" height="426" alt="image" src="https://github.com/user-attachments/assets/34aa3e00-a970-46c0-83aa-186a05b5baa5" />


**Question 8**
---
Write the SQL query to find how many patients have more than 3 medical records?.

Sample table: MedicalRecords

name        type
----------  ----------
RecordID    INTEGER
PatientID   INTEGER
DoctorID    INTEGER
Date        DATE
Diagnosis   TEXT
Treatment   TEXT
Medication  TEXT

```sql
SELECT PatientID, COUNT(RecordID) AS TotalRecords
FROM MedicalRecords
GROUP BY PatientID
HAVING COUNT(RecordID) > 3;
```

**Output:**

<img width="846" height="440" alt="image" src="https://github.com/user-attachments/assets/96487825-9b16-4ed8-b228-2193ecd2ecf1" />


**Question 9**
---
Write the SQL query that accomplishes the grouping of data by age, calculates the maximum income for each age group, and includes only those age groups where the maximum income is greater than 2,000,000.

```sql
SELECT age,MAX(income)
FROM employee
GROUP BY age
HAVING MAX(income) > 2000000;
```

**Output:**

<img width="816" height="452" alt="image" src="https://github.com/user-attachments/assets/b4009571-6468-431d-85eb-6bf5894a9003" />


**Question 10**
---
Write the SQL query that achieves the grouping of data by city, calculates the total income for each city, and includes only those cities where the total income sum is greater than 200,000.

```sql
SELECT city, SUM(income) AS Income
FROM employee
GROUP BY city 
HAVING SUM(income) > 200000;
```

**Output:**

![Output10](output.png)<img width="807" height="625" alt="image" src="https://github.com/user-attachments/assets/f0719a13-c24b-4298-98cf-7cdae1330abd" />


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
