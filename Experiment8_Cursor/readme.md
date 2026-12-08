# Experiment 8: PL/SQL Cursor Programs

## NAME: Lohith V
## REGISTER NUMBER: 212225230154

## AIM
To write and execute PL/SQL programs using cursors and exception handling to manage runtime errors effectively and display appropriate messages.

## THEORY

In PL/SQL, cursors are used to handle query result sets row-by-row. 

There are two types of cursors:

- Implicit Cursors: Automatically created by PL/SQL for single-row queries.
- Explicit Cursors: Declared and controlled by the programmer for multi-row queries.

Types of Explicit Cursors:

1. Simple Cursor: Basic cursor to iterate over multiple rows.

2. Parameterized Cursor: Accepts parameters to filter the result dynamically.

3. Cursor FOR Loop: Simplifies cursor operations (open, fetch, close).

4. %ROWTYPE Cursor: Fetches entire row into a record using %ROWTYPE.

5. Cursor with FOR UPDATE: Used for row-level locking and updating the rows while looping.

**Syntax:**
```sql
DECLARE 
   <declarations section> 
BEGIN 
   <executable command(s)>
EXCEPTION 
   <exception handling> 
END;
```

### Basic Components of PL/SQL Block:

- DECLARE: Section to declare variables and constants.
- BEGIN: The execution section that contains PL/SQL statements.
- EXCEPTION: Handles errors or exceptions that occur in the program.
- END: Marks the end of the PL/SQL block.

**Exception Handling**

PL/SQL provides a robust mechanism to handle runtime errors using exception handling blocks. When an error occurs during execution, control is passed to the EXCEPTION section, where specific or general errors can be handled gracefully.

### Components of Exception Handling:
- Predefined Exceptions: Automatically raised by PL/SQL for common errors (e.g., NO_DATA_FOUND, TOO_MANY_ROWS, ZERO_DIVIDE).
- User-defined Exceptions: Declared explicitly in the declaration section using the EXCEPTION keyword.
- WHEN OTHERS: A generic handler for all exceptions not handled explicitly.

```sql
BEGIN
   -- Statements
EXCEPTION
   WHEN exception_name THEN
      -- Handling code
   WHEN OTHERS THEN
      -- Handling for unknown errors
END;
```

### **Question 1: Simple Cursor with Exception Handling**

**Write a PL/SQL program using a simple cursor to fetch employee names and designations from the `employees` table. Implement exception handling for the following cases:**

1. **NO_DATA_FOUND**: When no rows are fetched.
2. **OTHERS**: Any other unexpected errors during execution.

**Steps:**

- Create an `employees` table with fields `emp_id`, `emp_name`, and `designation`.
- Insert some sample data into the table.
- Use a simple cursor to fetch and display employee names and designations.
- Implement exception handling to catch the relevant exceptions and display appropriate messages.

**Output:**  
The program should display the employee details or an error message.

**Code:**
```sql
SET SERVEROUTPUT ON;

CREATE TABLE employees (
    emp_id NUMBER,
    emp_name VARCHAR2(30),
    designation VARCHAR2(30)
);

INSERT INTO employees VALUES (1, 'Ravi', 'Manager');
INSERT INTO employees VALUES (2, 'Kumar', 'Developer');
INSERT INTO employees VALUES (3, 'Arun', 'Tester');

DECLARE
    CURSOR emp_cur IS
        SELECT emp_name, designation FROM employees;

    v_name employees.emp_name%TYPE;
    v_designation employees.designation%TYPE;
BEGIN
    OPEN emp_cur;

    LOOP
        FETCH emp_cur INTO v_name, v_designation;
        EXIT WHEN emp_cur%NOTFOUND;

        DBMS_OUTPUT.PUT_LINE(v_name || ' - ' || v_designation);
    END LOOP;

    IF emp_cur%ROWCOUNT = 0 THEN
        DBMS_OUTPUT.PUT_LINE('No employees found');
    END IF;

    CLOSE emp_cur;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No data found');

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```
**output:**
---

![alt text](image.png)

---

### **Question 2: Parameterized Cursor with Exception Handling**

**Write a PL/SQL program using a parameterized cursor to retrieve and display employees with a salary in a given range. Implement exception handling for the following errors:**

1. **NO_DATA_FOUND**: When no employees meet the salary criteria.
2. **OTHERS**: For any unexpected errors during the execution.

**Steps:**

- Modify the `employees` table by adding a `salary` column.
- Insert sample salary values for the employees.
- Use a parameterized cursor to accept a salary range as input and fetch employees within that range.
- Implement exception handling to catch and display relevant error messages.

**Output:**  
The program should display the employee details within the specified salary range or an error message if no data is found.

**Code:**
```sql
SET SERVEROUTPUT ON;

CREATE TABLE employees (
    emp_id NUMBER,
    emp_name VARCHAR2(30),
    designation VARCHAR2(30),
    salary NUMBER
);

INSERT INTO employees VALUES (1, 'Ravi', 'Manager', 50000);
INSERT INTO employees VALUES (2, 'Kumar', 'Developer', 30000);
INSERT INTO employees VALUES (3, 'Arun', 'Tester', 20000);

DECLARE
    CURSOR emp_cur(low_sal NUMBER, high_sal NUMBER) IS
        SELECT emp_id, emp_name, salary
        FROM employees
        WHERE salary BETWEEN low_sal AND high_sal;

    v_count NUMBER := 0;
BEGIN
    FOR emp IN emp_cur(20000, 40000)
    LOOP
        DBMS_OUTPUT.PUT_LINE(
            emp.emp_id || ' - ' || emp.emp_name || ' - ' || emp.salary
        );
        v_count := v_count + 1;
    END LOOP;

    IF v_count = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No employees found in this salary range');

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```
**output:**
---

![alt text](image-1.png)

---

### **Question 3: Cursor FOR Loop with Exception Handling**

**Write a PL/SQL program using a cursor FOR loop to retrieve and display all employee names and their department numbers from the `employees` table. Implement exception handling for the following cases:**

1. **NO_DATA_FOUND**: If no employees are found in the database.
2. **OTHERS**: For any other unexpected errors.

**Steps:**

- Modify the `employees` table by adding a `dept_no` column.
- Insert sample department numbers for employees.
- Use a cursor FOR loop to fetch and display employee names along with their department numbers.
- Implement exception handling to catch the relevant exceptions.

**Output:**  
The program should display employee names with their department numbers or the appropriate error message if no data is found.

**Code:**
```sql
SET SERVEROUTPUT ON;

CREATE TABLE employees (
    emp_id NUMBER,
    emp_name VARCHAR2(30),
    dept_no NUMBER
);

INSERT INTO employees VALUES (1, 'Ravi', 10);
INSERT INTO employees VALUES (2, 'Kumar', 20);
INSERT INTO employees VALUES (3, 'Arun', 30);

DECLARE
    CURSOR emp_cur IS
        SELECT emp_name, dept_no FROM employees;

    v_count NUMBER := 0;
BEGIN
    FOR emp IN emp_cur
    LOOP
        DBMS_OUTPUT.PUT_LINE(
            emp.emp_name || ' - Department: ' || emp.dept_no
        );

        v_count := v_count + 1;
    END LOOP;

    IF v_count = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No employees found');

    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```
**output:**
---

![alt text](image-2.png)

---

### **Question 4: Cursor with `%ROWTYPE` and Exception Handling**

**Write a PL/SQL program that uses a cursor with `%ROWTYPE` to fetch and display complete employee records (emp_id, emp_name, designation, salary). Implement exception handling for the following errors:**

1. **NO_DATA_FOUND**: When no employees are found in the database.
2. **OTHERS**: For any other errors that occur.

**Steps:**

- Modify the `employees` table by adding `emp_id`, `emp_name`, `designation`, and `salary` fields.
- Insert sample data into the `employees` table.
- Declare a cursor using `%ROWTYPE` to fetch complete rows from the `employees` table.
- Implement exception handling to catch the relevant exceptions and display appropriate messages.

**Output:**  
The program should display employee records or the appropriate error message if no data is found.

**Code:**
```sql
SET SERVEROUTPUT ON;

CREATE TABLE employees (
    emp_id NUMBER,
    emp_name VARCHAR2(30),
    designation VARCHAR2(30),
    salary NUMBER
);

INSERT INTO employees VALUES (1, 'Ravi', 'Manager', 50000);
INSERT INTO employees VALUES (2, 'Kumar', 'Developer', 30000);
INSERT INTO employees VALUES (3, 'Arun', 'Tester', 20000);

DECLARE
    CURSOR emp_cur IS
        SELECT * FROM employees;

    emp_record emp_cur%ROWTYPE;
    v_count NUMBER := 0;
BEGIN
    OPEN emp_cur;

    LOOP
        FETCH emp_cur INTO emp_record;
        EXIT WHEN emp_cur%NOTFOUND;

        DBMS_OUTPUT.PUT_LINE(
            emp_record.emp_id || ' - ' ||
            emp_record.emp_name || ' - ' ||
            emp_record.designation || ' - ' ||
            emp_record.salary
        );

        v_count := v_count + 1;
    END LOOP;

    CLOSE emp_cur;

    IF v_count = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        IF emp_cur%ISOPEN THEN
            CLOSE emp_cur;
        END IF;

        DBMS_OUTPUT.PUT_LINE('No employees found');

    WHEN OTHERS THEN
        IF emp_cur%ISOPEN THEN
            CLOSE emp_cur;
        END IF;

        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```
**output:**
---

![alt text](image-3.png)

---

### **Question 5: Cursor with FOR UPDATE Clause and Exception Handling**

**Write a PL/SQL program using a cursor with the `FOR UPDATE` clause to update the salary of employees in a specific department. Implement exception handling for the following cases:**

1. **NO_DATA_FOUND**: If no rows are affected by the update.
2. **OTHERS**: For any unexpected errors during execution.

**Steps:**

- Modify the `employees` table to include a `dept_no` and `salary` field.
- Insert sample data into the `employees` table with different department numbers.
- Use a cursor with the `FOR UPDATE` clause to lock the rows of employees in a specific department and update their salary.
- Implement exception handling to handle `NO_DATA_FOUND` or other errors that may occur.

**Output:**  
The program should update employee salaries and display a message, or it should display an error message if no data is found.

**Code:**
```sql
SET SERVEROUTPUT ON;

CREATE TABLE employees (
    emp_id NUMBER,
    emp_name VARCHAR2(30),
    dept_no NUMBER,
    salary NUMBER
);

INSERT INTO employees VALUES (1, 'Ravi', 10, 30000);
INSERT INTO employees VALUES (2, 'Kumar', 20, 25000);
INSERT INTO employees VALUES (3, 'Arun', 10, 40000);

DECLARE
    CURSOR emp_cur IS
        SELECT * FROM employees
        WHERE dept_no = 10
        FOR UPDATE;

    v_count NUMBER := 0;
BEGIN
    FOR emp IN emp_cur
    LOOP
        UPDATE employees
        SET salary = salary + 1000
        WHERE CURRENT OF emp_cur;

        DBMS_OUTPUT.PUT_LINE(
            emp.emp_name || ' - New Salary: ' || (emp.salary + 1000)
        );

        v_count := v_count + 1;
    END LOOP;

    IF v_count = 0 THEN
        RAISE NO_DATA_FOUND;
    END IF;

    COMMIT;

EXCEPTION
    WHEN NO_DATA_FOUND THEN
        DBMS_OUTPUT.PUT_LINE('No employees found in this department');

    WHEN OTHERS THEN
        ROLLBACK;
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/

SELECT * FROM employees;
```
**output:**
---

![alt text](image-4.png)

---

## RESULT
Thus, the program successfully executed and displayed employee details using a cursor. 

