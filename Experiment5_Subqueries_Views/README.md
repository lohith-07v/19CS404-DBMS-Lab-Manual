# Experiment 5: Subqueries and Views

## NAME: Lohith V
## REGISTER NUMBER: 212225230154

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
---

![alt text](image.png)

---

```sql
SELECT *
FROM Employee
WHERE age < (
    SELECT AVG(age)
    FROM Employee
    WHERE income > 1000000
);
```

**Output:**


![alt text](image-1.png)


**Question 2**
---

![alt text](image-2.png)

---

```sql
SELECT *
FROM CUSTOMERS
WHERE AGE < 30;
```

**Output:**


![alt text](image-3.png)


**Question 3**
---

![alt text](image-4.png)

---

```sql
SELECT *
FROM Grades g
WHERE grade = (
    SELECT MAX(grade)
    FROM Grades
    WHERE subject = g.subject
);
```

**Output:**


![alt text](image-5.png)


**Question 4**
---

![alt text](image-6.png)

---

```sql
SELECT o.ord_no,
       o.purch_amt,
       o.ord_date,
       o.customer_id,
       o.salesman_id
FROM orders o
JOIN salesman s
ON o.salesman_id = s.salesman_id
WHERE s.city = 'London';
```

**Output:**


![alt text](image-7.png)


**Question 5**
---

![alt text](image-8.png)

---

```sql
SELECT s.salesman_id, s.name
FROM salesman s
JOIN customer c
ON s.salesman_id = c.salesman_id
GROUP BY s.salesman_id, s.name
HAVING COUNT(c.customer_id) > 1;
```

**Output:**


![alt text](image-9.png)


**Question 6**
---

![alt text](image-10.png)

---

```sql
SELECT name
FROM customer
WHERE phone IN (
    SELECT phone
    FROM customer
    GROUP BY phone
    HAVING COUNT(*) = 1
);
```

**Output:**


![alt text](image-11.png)


**Question 7**
---

![alt text](image-12.png)

---

```sql
SELECT *
FROM Employee
WHERE age < (
    SELECT AVG(age)
    FROM Employee
    WHERE income > 250000
);
```

**Output:**


![alt text](image-13.png)


**Question 8**
---

![alt text](image-14.png)

---

```sql
SELECT DISTINCT commission
FROM salesman
WHERE city = 'Paris'
ORDER BY commission;
```

**Output:**


![alt text](image-15.png)


**Question 9**
---

![alt text](image-16.png)

---

```sql
SELECT department_id, department_name
FROM departments
WHERE LENGTH(department_name) > (
    SELECT AVG(LENGTH(department_name))
    FROM departments
);
```

**Output:**


![alt text](image-17.png)


**Question 10**
---

![alt text](image-18.png)

---

```sql
SELECT *
FROM CUSTOMERS
WHERE SALARY > 1500;
```

**Output:**


![alt text](image-19.png)


## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
