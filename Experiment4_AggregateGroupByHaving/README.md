# Experiment 4: Aggregate Functions, Group By and Having Clause

## NAME: Lohith V
## REGISTER NUMBER: 212225230154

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
---

![alt text](image.png)

---

```sql
SELECT
    Medication,
    AVG(Dosage) AS AvgDosage
FROM Prescriptions
GROUP BY Medication
ORDER BY Medication;
```

**Output:**


![alt text](image-1.png)


**Question 2**
---

![alt text](image-2.png)

---

```sql
SELECT
    Frequency,
    COUNT(*) AS TotalPrescriptions
FROM Prescriptions
GROUP BY Frequency
ORDER BY Frequency;
```

**Output:**


![alt text](image-3.png)


**Question 3**
---

![alt text](image-4.png)

---

```sql
SELECT
    Specialty,
    Gender,
    COUNT(*) AS TotalDoctors
FROM Doctors
GROUP BY Specialty, Gender
ORDER BY Specialty, Gender;
```

**Output:**


![alt text](image-5.png)


**Question 4**
---

![alt text](image-6.png)

---

```sql
SELECT MAX(purch_amt) AS MAXIMUM
FROM orders;
```

**Output:**


![alt text](image-7.png)


**Question 5**
---

![alt text](image-8.png)

---

```sql
SELECT
    name,
    email,
    LENGTH(email) AS min_email_length
FROM customer
ORDER BY LENGTH(email) ASC, id ASC
LIMIT 1;
```

**Output:**


![alt text](image-9.png)


**Question 6**
---

![alt text](image-10.png)

---

```sql
SELECT SUM(inventory) AS total
FROM fruits
WHERE unit = 'LB';
```

**Output:**


![alt text](image-11.png)


**Question 7**
---

![alt text](image-12.png)

---

```sql
SELECT COUNT(*) AS COUNT
FROM customer;
```

**Output:**


![alt text](image-13.png)


**Question 8**
---

![alt text](image-14.png)

---

```sql
SELECT
    address,
    SUM(salary) AS "SUM(salary)"
FROM customer1
GROUP BY address
HAVING SUM(salary) > 2000;
```

**Output:**


![alt text](image-15.png)


**Question 9**
---

![alt text](image-16.png)

---

```sql
SELECT
    (age / 5) * 5 AS age_group,
    MIN(age) AS "MIN(age)"
FROM customer1
GROUP BY (age / 5) * 5
HAVING MIN(age) < 25;
```

**Output:**


![alt text](image-17.png)


**Question 10**
---

![alt text](image-18.png)

---

```sql
SELECT
    age,
    MIN(income) AS "MIN(income)"
FROM employee
GROUP BY age
HAVING MIN(income) < 400000;
```

**Output:**


![alt text](image-19.png)


## RESULT
Thus, the SQL queries to implement aggregate functions, GROUP BY, and HAVING clause have been executed successfully.
