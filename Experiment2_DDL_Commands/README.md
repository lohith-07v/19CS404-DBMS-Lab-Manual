# Experiment 2: DDL Commands

## NAME:Lohith V
## REGISTER NUMBER: 212225230154

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--


![alt text](image.png)


---

```sql
ALTER TABLE customer ADD discount DECIMAL(5,2);

```

**Output:**


![alt text](image-1.png)


**Question 2**
---

![alt text](image-2.png)

---

```sql
CREATE TABLE products(
product_id INTEGER PRIMARY KEY,
product_name TEXT NOT NULL,
list_price DECIMAL(10,2) NOT NULL,
discount DECIMAL(10,2) DEFAULT 0 NOT NULL,
CHECK(list_price >= discount AND discount >=0 AND list_price>=0)
);
```

**Output:**


![alt text](image-3.png)


**Question 3**
---

![alt text](image-4.png)

---

```sql
INSERT INTO Customers SELECT * FROM old_customers
```

**Output:**


![alt text](image-5.png)


**Question 4**
---

![alt text](image-6.png)

---

```sql
CREATE TABLE item (
item_id TEXT PRIMARY KEY,
item_desc TEXT NOT NULL,
rate INTERGER NOT NULL,
icom_id TEXT CHECK (length(icom_id)=4),
FOREIGN KEY (icom_id) REFERENCES company (com_id)
ON UPDATE SET NULL
ON DELETE SET NULL
);
```

**Output:**


![alt text](image-7.png)


**Question 5**
---

![alt text](image-8.png)

---
```sql
INSERT INTO Products (Name, Category, Price, Stock)
VALUES
('Smartphone','Electronics',800,150),
('Headphones','Accessories',200,300);
```

**Output:**


![alt text](image-9.png)


**Question 6**
---


![alt text](image-10.png)


---

```sql
CREATE TABLE EVENTS(
EventID INTEGER,
EventName TEXT,
EventDate DATE
);
```

**Output:**


![alt text](image-11.png)


**Question 7**
---

![alt text](image-12.png)

---

```sql
CREATE TABLE Invoices(
InvoiceID INTEGER PRIMARY KEY,
InvoiceDate DATE,
DueDate DATE CHECK (DueDate >InvoiceDate),
Amount REAL CHECK (Amount>0)
);
```

**Output:**


![alt text](image-13.png)


**Question 8**
---

![alt text](image-14.png)

---

```sql
ALTER TABLE customer ADD birth_date timestamp; 
```

**Output:**


![alt text](image-15.png)


**Question 9**
---

![alt text](image-16.png)

---

```sql
INSERT INTO Products VALUES(101,'Laptop','Electronics',1500,50);
```

**Output:**


![alt text](image-17.png)


**Question 10**
---

![alt text](image-18.png)

---

```sql
CREATE TABLE ProjectAssignments(
AssignmentID INTEGER PRIMARY KEY,
EmployeeID INTEGER,
ProjectID INTEGER,
AssignmentDate DATE NOT NULL,
FOREIGN KEY (EmployeeID) REFERENCES Employees(EmployeeID),
FOREIGN KEY (ProjectID) REFERENCES Projects(ProjectID)
);
-- 
```

**Output:**


![alt text](image-19.png)


## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
