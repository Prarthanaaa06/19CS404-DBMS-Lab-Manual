# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**
--Change the supplier name to upper case where contact person contains ' Singh' in suppliers table.

name               type
-----------------  ---------------
supplier_id        INT
supplier_name      VARCHAR(100)
contact_person     VARCHAR(100)
phone_number       VARCHAR(20)
email              VARCHAR(100)
address            VARCHAR(250)
For example:

Test	Result
select changes();
changes()
-----------------
2


```sql
UPDATE suppliers 
SET supplier_name = UPPER(supplier_name)
WHERE contact_person LIKE '%Singh%';
```

**Output:**

<img width="837" height="238" alt="image" src="https://github.com/user-attachments/assets/fa50fa51-e880-43a8-8ab4-0008cb49b76a" />


**Question 2**
---
Write a SQL statement to update the product_name as 'Grapefruit' whose product_id is 4 in the products table.

products table

---------------
product_id
product_name
category_id
availability

```sql
UPDATE products
SET product_name = 'Grapefruit'
WHERE product_id = 4;
```

**Output:**

<img width="787" height="157" alt="image" src="https://github.com/user-attachments/assets/e8c799d7-afe2-457b-b187-8565b0d15dfd" />


**Question 3**
---
Update the reorder level to 40 pieces for all products belonging to the 'Grocery' category in the products table.

PRODUCTS TABLE

name               type
-----------------  ---------------
product_id         INT
product_name       VARCHAR(100)
category           VARCHAR(50)
cost_price         DECIMAL(10,2)
sell_price         DECIMAL(10,2)
reorder_lvl        INT
quantity           INT
supplier_id        INT
For example:

Test	Result
select changes();
changes()
-----------------
4


```sql
UPDATE products
SET reorder_lvl = 40
WHERE category = 'Grocery';
```

**Output:**

<img width="852" height="287" alt="image" src="https://github.com/user-attachments/assets/34293c1d-8fca-4969-86bb-43cae4000dec" />


**Question 4**
---
Write a SQL statement to Update the address to '58 Lakeview, Magnolia' where supplier ID is 5 in the suppliers table.

Suppliers Table 

name               type
-----------------  ---------------
supplier_id        INT
supplier_name      VARCHAR(100)
contact_person     VARCHAR(100)
phone_number       VARCHAR(20)
email              VARCHAR(100)
address            VARCHAR(250)
For example:

```sql
UPDATE suppliers
SET address = '58 Lakeview, Magnolia'
WHERE supplier_id = 5;
```

**Output:**

<img width="853" height="267" alt="image" src="https://github.com/user-attachments/assets/0db98891-f8e9-470d-9ccb-b4b93bfa2ca5" />


**Question 5**
---
Write a SQL query to Delete customers from 'customer' table where 'GRADE' is odd.

Sample table: Customer

+-----------+-------------+-------------+--------------+--------------+-------+-------------+-------------+-------------+---------------+--------------+------------+  
|CUST_CODE  | CUST_NAME   | CUST_CITY   | WORKING_AREA | CUST_COUNTRY | GRADE | OPENING_AMT | RECEIVE_AMT | PAYMENT_AMT |OUTSTANDING_AMT| PHONE_NO     | AGENT_CODE |
+-----------+-------------+-------------+--------------+--------------+-------+-------------+-------------+-------------+---------------+--------------+------------+
| C00013    | Holmes      | London      | London       | UK           |     2 |     6000.00 |     5000.00 |     7000.00 |       4000.00 | BBBBBBB      | A003       |
| C00001    | Micheal     | New York    | New York     | USA          |     2 |     3000.00 |     5000.00 |     2000.00 |       6000.00 | CCCCCCC      | A008       |
| C00020    | Albert      | New York    | New York     | USA          |     3 |     5000.00 |     7000.00 |     6000.00 |       6000.00 | BBBBSBB      | A008       |
For example:

Test	Result
select changes();
changes()
----------
14


```sql
DELETE FROM Customer 
WHERE (GRADE % 2 !=0);
```

**Output:**

<img width="817" height="511" alt="image" src="https://github.com/user-attachments/assets/9cb4fe90-e7d7-4568-aa6d-cff8670e5301" />


**Question 6**
---
Write a SQL query to Delete all Doctors whose Specialization is either 'Pediatrics' or 'Cardiology' and Last Name is Brown.

Sample table: Doctors

attributes : doctor_id, first_name, last_name, specialization
For example:

Test	Result
SELECT * FROM doctors;
doctor_id   first_name  last_name   specialization
----------  ----------  ----------  --------------
1           John        Smith       Cardiology
2           Emily       Johnson     Orthopedics
3           Michael     Brown       Pediatrics
doctor_id   first_name  last_name   specialization
----------  ----------  ----------  --------------
1           John        Smith       Cardiology
2           Emily       Johnson     Orthopedics

```sql
DELETE FROM Doctors
WHERE (specialization = 'Pediatrics' OR specialization = 'Cardiology')
AND last_name = 'Brown';
```

**Output:**

<img width="827" height="721" alt="image" src="https://github.com/user-attachments/assets/507c6417-da6b-47bf-ade9-7ba2a088d5b3" />

**Question 7**
---
Write a SQL query to classify value2 in the Calculations table as 'Small', 'Medium', or 'Large' based on whether it is less than 10, between 10 and 50, or greater than 50, respectively.

cid         name        type        notnull     dflt_value  pk
----------  ----------  ----------  ----------  ----------  ----------
0           id          INTEGER     0                       1
1           value1      REAL        0                       0
2           value2      REAL        0                       0
3           base        INTEGER     0                       0
4           exponent    INTEGER     0                       0
5           number      REAL        0                       0
6           decimal     REAL        0                       0
 

For example:

Result
id          value2      size_category
----------  ----------  -------------
1           2.0         Small
2           5.0         Small
3           7.0         Small
4           9.0         Small

```sql
SELECT 
id,
value2,
CASE
WHEN value2 <10 THEN 'Small'
WHEN value2 BETWEEN 10 AND 50 THEN 'Medium'
ELSE 'Large'
END AS size_category
FROM Calculations;

```

**Output:**

<img width="825" height="592" alt="image" src="https://github.com/user-attachments/assets/c2f6f644-5ab2-4b2b-b157-27f0cb8f58b0" />


**Question 8**
---
Write a SQL statement to Display names and city of salesman, who belongs to the city of London or Rome.

                                                                Inventory.db

Inventory database

For example:

Result
name        city
----------  ----------
Pit Alex    London
Paul Adam   Rome

```sql
SELECT name, city
FROM salesman
WHERE city IN ('London','Rome');

```

**Output:**

<img width="803" height="447" alt="image" src="https://github.com/user-attachments/assets/2f727cb3-4145-47e7-9919-e1aa4b8ca7d8" />


**Question 9**
---
Write a query to list all products that have a discounted price greater than $100. Return product_id, original_price, discount_percentage, and discounted_price.

Sample table: Products

product_id | original_price | discount_percentage

-----------------------------------------------------------

"101" "50" "0.1"

"102" "150" "0.15"

"103" "200" "0.2"

"104" "300" "0.25"

 

```sql
SELECT 
product_id, original_price, discount_percentage,
original_price *(1-discount_percentage ) AS discounted_price
FROM Products
WHERE discounted_price > 100;
```

**Output:**

<img width="816" height="376" alt="image" src="https://github.com/user-attachments/assets/5317972c-ae08-41aa-8e6f-5e52d53ff696" />


**Question 10**
---
Write a SQL query to List all the details of employees those name is atleast four characters and third character must be ‘r’.

Table name: emp

name        type
----------  ----------
empno       INT
ename       VARCHAR(100)
job         VARCHAR(50)
mgr         INT
hiredate    DATE
sal         DECIMAL(10,2)
comm        DECIMAL(10,2)
deptno      INT

```sql
SELECT *
FROM emp
WHERE ename LIKE '__r_%';
```

**Output:**

<img width="822" height="468" alt="image" src="https://github.com/user-attachments/assets/37067519-c7ff-43d4-8657-25468b967887" />


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
