# Experiment 3: DML Commands

## NAME: Lohith V
## REGISTER NUMBER: 212225230154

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
---

![alt text](image-10.png)

---

```sql
UPDATE products
SET reorder_lvl = 20
WHERE quantity < 10
  AND category = 'Snacks';
```

**Output:**


![alt text](image-11.png)


**Question 2**
---

![alt text](image-12.png)

---

```sql
UPDATE products
SET product_name = 'Premium Bread'
WHERE product_id = 5;
```

**Output:**


![alt text](image-13.png)


**Question 3**
---

![alt text](image-14.png)

---

```sql
UPDATE products
SET quantity = quantity * 1.10;
```

**Output:**


![alt text](image-15.png)


**Question 4**
---

![alt text](image-16.png)

---

```sql
SELECT name, commission
FROM salesman
LIMIT 5;
```

**Output:**


![alt text](image-17.png)


**Question 5**
---

![alt text](image-18.png)

---

```sql
SELECT
    id,
    value1,
    CASE
        WHEN value1 < 13 THEN 'Child'
        WHEN value1 BETWEEN 13 AND 19 THEN 'Teen'
        ELSE 'Adult'
    END AS age_group
FROM Calculations;
```

**Output:**


![alt text](image-19.png)


**Question 6**
---

![alt text](image-8.png)

---

```sql
SELECT
    product_id,
    original_price,
    discount_percentage,
    original_price * (1 - discount_percentage) AS discounted_price,
    CAST((1 - discount_percentage) * 100 AS INTEGER) || '%' AS discounted_price_percentage
FROM products;
```

**Output:**


![alt text](image-9.png)


**Question 7**
---

![alt text](image-6.png)

---
```sql
SELECT
    product_id,
    original_price,
    discount_percentage,
    original_price * (1 - discount_percentage) AS discounted_price
FROM Products
WHERE original_price BETWEEN 50 AND 150;
```

**Output:**


![alt text](image-7.png)


**Question 8**
---

![alt text](image-4.png)

---

```sql
SELECT
    ename,
    hiredate,
    DATE(hiredate, '+100 days') AS DateAfter100Days
FROM emp;
```

**Output:**


![alt text](image-5.png)


**Question 9**
---

![alt text](image-2.png)

---

```sql
SELECT
    ename,
    hiredate,
    CASE strftime('%w', hiredate)
        WHEN '0' THEN 'Sunday'
        WHEN '1' THEN 'Monday'
        WHEN '2' THEN 'Tuesday'
        WHEN '3' THEN 'Wednesday'
        WHEN '4' THEN 'Thursday'
        WHEN '5' THEN 'Friday'
        WHEN '6' THEN 'Saturday'
    END AS day_of_week
FROM emp;
```

**Output:**


![alt text](image-3.png)


**Question 10**
---

![alt text](image.png)

---

```sql
SELECT UPPER(EmpFname) AS EmpName
FROM EmployeeInfo;
```

**Output:**


![alt text](image-1.png)


## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
