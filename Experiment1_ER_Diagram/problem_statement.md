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
<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/23f02a44-4cab-495c-b449-9d4ca0869af5" />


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
| --- | --- | --- | --- |
| **Member – enrolls_in – Program** (via Member_Program) | M : N | Member: Partial, Program: Partial | A member can join zero or multiple fitness programs; a program can have zero or many enrolled members. |
| **Program – assigned_to – Trainer** (via Program_Trainer) | M : N | Program: Total, Trainer: Partial | Every active program must have at least one assigned trainer (and may have multiple); a trainer may be assigned to zero or multiple programs. |
| **Member – books – Training_Session** | 1 : N | Member: Partial, Training_Session: Total | A member may book zero or many personal training sessions; every session must belong to one member. |
| **Trainer – conducts – Training_Session** | 1 : N | Trainer: Partial, Training_Session: Total | A trainer can conduct many personal training sessions; each session is led by exactly one trainer. |
| **Training_Session – records – Attendance** | 1 : 1 | Training_Session: Partial, Attendance: Total | Each session has at most one attendance record (created once the session occurs); every attendance record belongs to one session. |
| **Member – makes – Payment** | 1 : N | Member: Partial, Payment: Total | A member can make multiple payments over time (membership renewals and sessions); every payment is tied to one member. |
| **Training_Session – paid_via – Payment** | 1 : 1 | Training_Session: Partial, Payment: Partial | A session has at most one corresponding payment; Session_ID in Payment is NULL when Payment_Type = 'Membership'. |


### Assumptions:
One-on-one personal sessions: Each Training_Session involves one member and one trainer; if attendance also needs to be tracked for group program classes, a separate Program_Session entity can be added.

Unified payment tracking: A single Payment table handles both membership fees and personal session fees, distinguished by Payment_Type (Membership vs. Personal_Session) and a nullable Session_ID foreign key.

No overlapping trainer bookings: A trainer cannot be double-booked for two sessions at the same Session_Date and time window.

Membership tier stored on member: Each member holds one active Membership_Type at a time, with historical renewals tracked through Payment records.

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

<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/5dc2c25c-1c65-4b74-b204-442096432b25" />

### Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
| --- | --- | --- |
| **Member** | Member_ID (PK), Name, Email, Phone, Join_Date | Registered library patrons who borrow books, attend events, and book study rooms. |
| **Book** | Book_ID (PK), ISBN, Title, Author, Category, Availability_Status | Represents each physical book copy in the library catalog (Available, Loaned, Reserved). |
| **Loan** | Loan_ID (PK), Member_ID (FK), Book_ID (FK), Loan_Date, Due_Date, Return_Date, Loan_Status | Records every borrowing transaction; Return_Date is NULL while the book is still checked out. |
| **Fine** | Fine_ID (PK), Loan_ID (FK, UNIQUE), Fine_Amount, Issued_Date, Payment_Status | Tracks overdue penalties generated when Return_Date is greater than Due_Date. |
| **Event** | Event_ID (PK), Event_Title, Event_Date, Start_Time, End_Time, Description | Cultural and educational events organized by the library. |
| **Event_Registration** | Member_ID (PK, FK), Event_ID (PK, FK), Registration_Date, Attendance_Status | Associative entity resolving the M:N relationship between Member and Event. |
| **Speaker** | Speaker_ID (PK), Name, Bio, Email | Guest speakers or authors invited to present at library events. |
| **Event_Speaker** | Event_ID (PK, FK), Speaker_ID (PK, FK), Topic | Associative entity resolving the M:N relationship between Event and Speaker. |
| **Room** | Room_ID (PK), Room_Name, Capacity, Room_Type | Physical library rooms designated as Event_Hall or Study_Room. |
| **Room_Booking** | Booking_ID (PK), Room_ID (FK), Member_ID (FK, nullable), Event_ID (FK, nullable), Booking_Date, Start_Time, End_Time, Purpose | Tracks room reservations for either member study (Member_ID set, Event_ID NULL) or library events (Event_ID set, Member_ID NULL). |

### Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
| --- | --- | --- | --- |
| **Member – borrows – Loan** | 1 : N | Member: Partial, Loan: Total | A member can have zero or many loans over time; every loan belongs to one member. |
| **Book – lent_in – Loan** | 1 : N | Book: Partial, Loan: Total | A book copy can be borrowed multiple times across different dates; each loan record refers to one book copy. |
| **Loan – incurs – Fine** | 1 : 1 | Loan: Partial, Fine: Total | Only overdue loans incur a fine (at most one consolidated fine per loan); every fine must reference an overdue loan. |
| **Member – registers_for – Event** (via Event_Registration) | M : N | Member: Partial, Event: Partial | A member can register for multiple events; an event can have zero or many registered members (capped by room capacity). |
| **Event – features – Speaker** (via Event_Speaker) | M : N | Event: Total, Speaker: Partial | Every event must have one or more speakers/authors; a speaker may participate in zero or multiple events. |
| **Room – reserved_in – Room_Booking** | 1 : N | Room: Partial, Room_Booking: Total | A room can be booked for many non-overlapping time slots; every booking reserves exactly one room. |
| **Member – books_study – Room_Booking** | 1 : N | Member: Partial, Room_Booking: Partial | A member may book multiple study slots; Member_ID is NULL when the room is booked for a library event. |
| **Event – uses_room – Room_Booking** | 1 : N | Event: Total, Room_Booking: Partial | Every library event requires at least one room booking; Event_ID is NULL when the room is booked by a member for study. |

### Assumptions
Individual book copies: Each Book_ID represents a distinct physical copy so the library can own multiple copies of the same ISBN and track their loan status independently.

Exclusive room booking arc (XOR constraint): Every Room_Booking must link to either a Member_ID (Purpose = 'Study') or an Event_ID (Purpose = 'Event'), never both and never neither, and no two bookings may overlap for the same Room_ID and time slot.

Single fine per overdue loan: Overdue fines are calculated once per late loan based on (Return_Date - Due_Date) × Daily_Rate.

Single author/category attribute: Per the simplified requirements, Author and Category are modeled as attributes of Book; for multi-author catalogs, they can be normalized into separate lookup tables.

Event attendance restricted to members: Only registered library members are tracked in Event_Registration.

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

<img width="1376" height="768" alt="image" src="https://github.com/user-attachments/assets/13cf2703-89ba-4041-b4d2-b39c05546f40" />


### Entities and Attributes

| Entity | Attributes (PK, FK) | Notes |
| --- | --- | --- |
| **Customer** | Customer_ID (PK), Name, Phone, Email | Stores both advance-booking and walk-in customers. |
| **Restaurant_Table** | Table_ID (PK), Table_Number, Capacity, Location, Status | Physical dining tables available for booking or walk-in seating. |
| **Waiter** | Waiter_ID (PK), Name, Phone, Shift | Restaurant staff assigned to serve reservations. |
| **Reservation** | Reservation_ID (PK), Customer_ID (FK), Table_ID (FK), Waiter_ID (FK), Reservation_Date, Reservation_Time, Num_Guests, Reservation_Type, Status | Represents both pre-booked tables and walk-in sessions (Reservation_Type: Booked / Walk-in). |
| **Food_Order** | Order_ID (PK), Reservation_ID (FK), Order_Time, Order_Status | Multiple orders (e.g., starters first, then mains/desserts) can be placed under one reservation. |
| **Order_Item** | Order_ID (PK, FK), Dish_ID (PK, FK), Quantity, Unit_Price | Associative entity resolving the M:N relationship between Food_Order and Dish; preserves price at time of ordering. |
| **Dish** | Dish_ID (PK), Category_ID (FK), Dish_Name, Price, Availability | Individual menu items available to order. |
| **Category** | Category_ID (PK), Category_Name, Description | Groups dishes into menu categories (Starter, Main, Dessert). |
| **Bill** | Bill_ID (PK), Reservation_ID (FK, UNIQUE), Bill_Date, Food_Charges, Service_Charges, Total_Amount, Payment_Status, Payment_Method | One consolidated bill generated per reservation; Total_Amount is derived (Food_Charges + Service_Charges). |

### Relationships and Constraints

| Relationship | Cardinality | Participation | Notes |
| --- | --- | --- | --- |
| **Customer – makes – Reservation** | 1 : N | Customer: Partial, Reservation: Total | A customer can make zero or more reservations; every reservation must be linked to one customer. |
| **Restaurant_Table – allocated_to – Reservation** | 1 : N | Table: Partial, Reservation: Total | A table can be used for many reservations across different time slots; each reservation is assigned to one table. |
| **Waiter – serves – Reservation** | 1 : N | Waiter: Partial, Reservation: Total | One waiter can serve multiple reservations; each reservation is served by one assigned waiter. |
| **Reservation – has – Food_Order** | 1 : N | Reservation: Partial, Food_Order: Total | A reservation can have zero (e.g., cancelled/no-show) or multiple food orders; every order must belong to a reservation. |
| **Food_Order – contains – Dish** (via Order_Item) | M : N | Food_Order: Total, Dish: Partial | Each order must contain at least one dish (with Quantity ≥ 1); a dish can appear in zero or many orders. |
| **Category – classifies – Dish** | 1 : N | Category: Partial, Dish: Total | Each category contains multiple dishes; every dish belongs to exactly one category (Starter, Main, or Dessert). |
| **Reservation – generates – Bill** | 1 : 1 | Reservation: Partial, Bill: Total | Each completed reservation produces at most one consolidated bill (UNIQUE on Reservation_ID); every bill belongs to one reservation. |

### Assumptions
Walk-in handling: Walk-in customers are modeled as immediate records in Reservation with Reservation_Type = 'Walk-in' and the current date/time, keeping ordering, waiter assignment, and billing unified.

Single table per reservation: Each reservation is assigned to a single table whose Capacity >= Num_Guests; larger parties requiring merged tables would require a separate M:N Reservation_Table junction table.

Single waiter per reservation: One primary waiter is assigned to serve each reservation for the duration of the meal.

Consolidated billing: A single bill is generated per reservation combining all orders placed during that visit, with Food_Charges computed from SUM(Quantity * Unit_Price) and Total_Amount = Food_Charges + Service_Charges.

Single category per dish: Each dish belongs to strictly one category (Starter, Main, or Dessert).

---

## Instructions for Students

1. Complete **all three scenarios** (A, B, C).  
2. Identify entities, relationships, and attributes for each.  
3. Draw ER diagrams using **draw.io / diagrams.net** or hand-drawn & scanned.  
4. Fill in all tables and assumptions for each scenario.  
5. Export the completed Markdown (with diagrams) as **a single PDF**
