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
*Paste or attach your diagram here*  
![ER Diagram](er_diagram_fitness.png)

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
*Paste or attach your diagram here*  
![ER Diagram](er_diagram_fitness.png)

### Entities and Attributes

| Entity  | Attributes (PK, FK)                                                        | Notes                                                                                                                                                                                               |
|---------|----------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Member  | member_id (PK), name, membership_type, start_date                          | Gym members who register with a membership type and start date.                                                                                                                                     |
| Program | program_id (PK), program_name                                              | Fitness programs such as Yoga, Zumba and Weight Training. Linked to Member and Trainer through junction tables Member_Program (member_id, program_id) and Trainer_Program (trainer_id, program_id). |
| Trainer | trainer_id (PK), name                                                      | Gym trainers who are assigned to programs and conduct sessions.                                                                                                                                     |
| Session | session_id (PK), member_id (FK), trainer_id (FK), session_date, attendance | Personal training session; attendance is Present/Absent.                                                                                                                                            |
| Payment | payment_id (PK), member_id (FK), payment_type, amount                      | Payment for a membership or a session.                                                                                                                                                              |

### Relationships and Constraints

| Relationship                 | Cardinality | Participation                               | Notes                                                                                                |
|------------------------------|-------------|---------------------------------------------|------------------------------------------------------------------------------------------------------|
| Member – Program (joins)     | M:N         | Optional                                    | A member can join many programs; a program can have many members. Stored in Member_Program.          |
| Trainer – Program (teaches)  | M:N         | Mandatory for Trainer                       | A program can have many trainers; a trainer teaches at least one program. Stored in Trainer_Program. |
| Member – Session (books)     | 1:N         | Optional for Member, Mandatory for Session  | A member can book many sessions; each session belongs to one member.                                 |
| Trainer – Session (conducts) | 1:N         | Optional for Trainer, Mandatory for Session | A trainer conducts many sessions; each session has one trainer.                                      |
| Member – Payment (makes)     | 1:N         | Optional for Member, Mandatory for Payment  | A member can make many payments; each payment is made by one member.                                 |

### Assumptions
- Each personal training session has exactly one member and one trainer.
- Attendance is stored as an attribute of Session, and payment type tells whether the payment is for a membership or a session.
- M:N relationships become junction tables (Member_Program, Trainer_Program) when converted to tables.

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

| Entity  | Attributes (PK, FK)                                                             | Notes                                                                                                                                                                   |
|---------|---------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Member  | member_id (PK), name                                                            | Library members.                                                                                                                                                        |
| Book    | book_id (PK), title, author, category                                           | Books available for loan.                                                                                                                                               |
| Loan    | loan_id (PK), member_id (FK), book_id (FK), loan_date, return_date, fine_amount | One borrowing transaction; fine_amount is 0 if the book is returned on time.                                                                                            |
| Event   | event_id (PK), name, event_date, room_id (FK)                                   | Cultural events held in a room. Linked to Member and Speaker through junction tables Event_Registration (member_id, event_id) and Event_Speaker (event_id, speaker_id). |
| Speaker | speaker_id (PK), name                                                           | Speakers/authors who appear at events.                                                                                                                                  |
| Room    | room_id (PK), room_name                                                         | Rooms used for events and study.                                                                                                                                        |

### Relationships and Constraints

| Relationship               | Cardinality | Participation                           | Notes                                                                                                |
|----------------------------|-------------|-----------------------------------------|------------------------------------------------------------------------------------------------------|
| Member – Loan (borrows)    | 1:N         | Optional for Member, Mandatory for Loan | A member can borrow many books; each loan belongs to one member.                                     |
| Book – Loan (is lent in)   | 1:N         | Optional for Book, Mandatory for Loan   | A book can be loaned many times; each loan is for one book.                                          |
| Member – Event (registers) | M:N         | Optional                                | A member can register for many events; an event can have many members. Stored in Event_Registration. |
| Event – Speaker (features) | M:N         | Mandatory for Event                     | Every event has at least one speaker; a speaker can speak at many events. Stored in Event_Speaker.   |
| Room – Event (hosts)       | 1:N         | Optional for Room, Mandatory for Event  | A room can host many events; each event uses one room.                                               |

### Assumptions
- A Loan record represents one book borrowed by one member, and a fine applies only when return_date is after the due date.
- Event registrations and event speakers are stored in junction tables (Event_Registration, Event_Speaker).
- Study-room bookings use the same Room table with a separate booking record (not drawn, to keep the diagram simple).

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

| Entity       | Attributes (PK, FK)                                                                              | Notes                                                             |
|--------------|--------------------------------------------------------------------------------------------------|-------------------------------------------------------------------|
| Customer     | customer_id (PK), name, contact                                                                  | Customers who make reservations.                                  |
| Dining_Table | table_id (PK), capacity                                                                          | Tables in the restaurant.                                         |
| Waiter       | waiter_id (PK), name                                                                             | Waiters who serve reservations.                                   |
| Reservation  | reservation_id (PK), customer_id (FK), table_id (FK), waiter_id (FK), res_date, res_time, guests | Booking details; walk-ins are also stored here.                   |
| Food_Order   | order_id (PK), reservation_id (FK), order_time                                                   | Food order linked to a reservation.                               |
| Dish         | dish_id (PK), name, category, price                                                              | Category is Starter, Main or Dessert.                             |
| Order_Detail | order_id (PK, FK), dish_id (PK, FK), quantity                                                    | Resolves the M:N relationship between Food_Order and Dish.        |
| Bill         | bill_id (PK), reservation_id (FK), amount, service_charge                                        | Final bill for a reservation, including food and service charges. |

### Relationships and Constraints

| Relationship                      | Cardinality | Participation             | Notes                                                                                            |
|-----------------------------------|-------------|---------------------------|--------------------------------------------------------------------------------------------------|
| Customer – Reservation (makes)    | 1:N         | Optional                  | A customer can make many reservations; walk-ins may have no customer record.                     |
| Dining_Table – Reservation (uses) | 1:N         | Mandatory for Reservation | A table can be used by many reservations over time; each reservation uses one table.             |
| Waiter – Reservation (serves)     | 1:N         | Mandatory for Reservation | A waiter serves many reservations; each reservation has one waiter.                              |
| Reservation – Food_Order (has)    | 1:N         | Mandatory for Food_Order  | A reservation can have many orders; each order is linked to one reservation.                     |
| Food_Order – Dish (contains)      | M:N         | Mandatory                 | An order contains many dishes and a dish can appear in many orders. Resolved using Order_Detail. |
| Reservation – Bill (generates)    | 1:1         | Mandatory                 | One bill is generated per reservation.                                                           |

### Assumptions
- Each reservation occupies one table only, and walk-in customers are stored as reservations without a customer record.
- Bills are always generated per reservation.
- Service charge is a fixed percentage (not modeled separately).

---

## Instructions for Students

1. Complete **all three scenarios** (A, B, C).  
2. Identify entities, relationships, and attributes for each.  
3. Draw ER diagrams using **draw.io / diagrams.net** or hand-drawn & scanned.  
4. Fill in all tables and assumptions for each scenario.  
5. Export the completed Markdown (with diagrams) as **a single PDF**

