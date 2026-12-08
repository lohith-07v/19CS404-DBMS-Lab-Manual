# Experiment 6: Joins

## NAME: Lohith V
## REGISTER NUMBER: 212225230154

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
---

![alt text](image.png)

---

```sql
SELECT patients.first_name, surgeries.*
FROM patients
INNER JOIN surgeries
ON patients.patient_id = surgeries.patient_id
WHERE patients.first_name = 'Alice';
```

**Output:**


![alt text](image-1.png)


**Question 2**
---

![alt text](image-2.png)

---

```sql
SELECT c.cust_name, c.city, c.grade, s.name AS Salesman, s.city
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id
ORDER BY c.customer_id ASC;
```

**Output:**


![alt text](image-3.png)


**Question 3**
---

![alt text](image-4.png)

---

```sql
SELECT c.cust_name, c.city, o.ord_no, o.ord_date, o.purch_amt
FROM customer AS c
LEFT JOIN orders AS o
ON c.customer_id = o.customer_id
WHERE c.city = 'London';
```

**Output:**


![alt text](image-5.png)


**Question 4**
---

![alt text](image-6.png)

---

```sql
SELECT p.first_name
FROM patients p
INNER JOIN surgeries s
ON p.patient_id = s.patient_id
WHERE s.surgery_date = '2024-01-15';
```

**Output:**


![alt text](image-7.png)


**Question 5**
---

![alt text](image-9.png)

---

```sql
SELECT p.first_name AS patient_name, t.test_name
FROM patients AS p
INNER JOIN test_results AS t
ON p.patient_id = t.patient_id;
```

**Output:**


![alt text](image-10.png)


**Question 6**
---

![alt text](image-11.png)

---

```sql
SELECT c.cust_name AS "Customer Name",
       c.city,
       s.name AS "Salesman",
       s.city,
       s.commission
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id
WHERE c.city <> s.city
AND s.commission > 0.12;
```

**Output:**


![alt text](image-12.png)


**Question 7**
---

![alt text](image-13.png)

---

```sql
SELECT s.name
FROM salesman s
LEFT JOIN customer c
ON s.salesman_id = c.salesman_id
WHERE c.city = 'London';
```

**Output:**


![alt text](image-14.png)


**Question 8**
---

![alt text](image-15.png)

---

```sql
SELECT c.cust_name AS "Customer Name",
       c.city,
       s.name AS "Salesman",
       s.commission
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id
WHERE s.commission > 0.12;
```

**Output:**


![alt text](image-16.png)


**Question 9**
---

![alt text](image-17.png)

---

```sql
SELECT o.ord_no, o.ord_date, o.purch_amt,
       c.cust_name AS "Customer Name",
       c.grade,
       s.name AS "Salesman",
       s.commission
FROM orders o
INNER JOIN customer c
ON o.customer_id = c.customer_id
INNER JOIN salesman s
ON o.salesman_id = s.salesman_id;
```

**Output:**


![alt text](image-18.png)


**Question 10**
---

![alt text](image-19.png)

---

```sql
SELECT s.name
FROM salesman s
LEFT JOIN customer c
ON s.salesman_id = c.salesman_id
WHERE c.city = 'London';
```

**Output:**


![alt text](image-20.png)


## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
