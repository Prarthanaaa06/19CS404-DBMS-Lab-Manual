# ER Diagram Workshop – Submission Template

## Objective
To understand and apply ER modeling concepts by creating ER diagrams for real-world applications.

## Purpose
Gain hands-on experience in designing ER diagrams that represent database structure including entities, relationships, attributes, and constraints.

---

# Scenario A: City Fitness Club Management

**Business Context:**  
FlexiFit Gym wants a database to manage its members, trainers, and fitness programs.

**Requirements:**  
- Members register with name, membership type, and start date.  
- Each member can join multiple programs (Yoga, Zumba, Weight Training).  
- Trainers assigned to programs; a program may have multiple trainers.  
- Members may book personal training sessions with trainers.  
- Attendance recorded for each session.  
- Payments tracked for memberships and sessions.

### ER Diagram:
<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/e407861f-a48b-4909-a6d5-aff7a3b756f4" />

### Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
| --- | --- | --- |
| **Member** | Member_ID (PK), Name, Phone, Email, Membership_Type, Start_Date, Status | Stores registered gym members and their active membership plan (e.g., Monthly, Quarterly, Annual). |
| **Program** | Program_ID (PK), Program_Name, Description, Schedule, Fee | Group fitness programs offered by FlexiFit (e.g., Yoga, Zumba, Weight Training). |
| **Member_Program** | Member_ID (PK, FK), Program_ID (PK, FK), Enrollment_Date, Status | Associative entity resolving the M:N relationship between Member and Program. |
| **Trainer** | Trainer_ID (PK), Name, Specialty, Phone, Email | Certified gym trainers who lead group programs and conduct personal training sessions. |
| **Program_Trainer** | Program_ID (PK, FK), Trainer_ID (PK, FK), Assigned_Date | Associative entity resolving the M:N relationship between Program and Trainer. |
| **Training_Session** | Session_ID (PK), Member_ID (FK), Trainer_ID (FK), Session_Date, Start_Time, End_Time, Status | One-on-one personal training sessions booked by a member with a specific trainer. |
| **Attendance** | Attendance_ID (PK), Session_ID (FK, UNIQUE), Check_In_Time, Status | Logs member attendance (Present / Absent) for each scheduled session. |
| **Payment** | Payment_ID (PK), Member_ID (FK), Session_ID (FK, nullable), Payment_Type, Amount, Payment_Date, Payment_Method, Payment_Status | Tracks payments for both memberships (Session_ID = NULL) and personal training sessions (Session_ID populated). |

### Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|--------------|------------|---------------|-------|
|              |            |               |       |
|              |            |               |       |
|              |            |               |       |

### Assumptions
- 
- 
- 

---

# Scenario B: City Library Event & Book Lending System

**Business Context:**  
The Central Library wants to manage book lending and cultural events.

**Requirements:**  
- Members borrow books, with loan and return dates tracked.  
- Each book has title, author, and category.  
- Library organizes events; members can register.  
- Each event has one or more speakers/authors.  
- Rooms are booked for events and study.  
- Overdue fines apply for late returns.

### ER Diagram:
*Paste or attach your diagram here*  
![ER Diagram](er_diagram_library.png)

### Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|--------|--------------------|-------|
|        |                    |       |
|        |                    |       |
|        |                    |       |
|        |                    |       |
|        |                    |       |

### Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|--------------|------------|---------------|-------|
|              |            |               |       |
|              |            |               |       |
|              |            |               |       |

### Assumptions
- 
- 
- 

---

# Scenario C: Restaurant Table Reservation & Ordering

**Business Context:**  
A popular restaurant wants to manage reservations, orders, and billing.

**Requirements:**  
- Customers can reserve tables or walk in.  
- Each reservation includes date, time, and number of guests.  
- Customers place food orders linked to reservations.  
- Each order contains multiple dishes; dishes belong to categories (starter, main, dessert).  
- Bills generated per reservation, including food and service charges.  
- Waiters assigned to serve reservations.

### ER Diagram:
*Paste or attach your diagram here*  
![ER Diagram](er_diagram_restaurant.png)

### Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
|--------|--------------------|-------|
|        |                    |       |
|        |                    |       |
|        |                    |       |
|        |                    |       |
|        |                    |       |

### Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
|--------------|------------|---------------|-------|
|              |            |               |       |
|              |            |               |       |
|              |            |               |       |

### Assumptions
- 
- 
- 

---

## Instructions for Students

1. Complete **all three scenarios** (A, B, C).  
2. Identify entities, relationships, and attributes for each.  
3. Draw ER diagrams using **draw.io / diagrams.net** or hand-drawn & scanned.  
4. Fill in all tables and assumptions for each scenario.  
5. Export the completed Markdown (with diagrams) as **a single PDF**
