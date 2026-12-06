# Experiment 6: Joins

## AIM
To study and implement different types of joins using SQL.

## TABLE CREATION

The existing `STUDENT` table from Experiment 3 is used. Create the following additional table:

```sql
CREATE TABLE DEPARTMENT_DETAILS (
    DEPT_NAME VARCHAR2(10) PRIMARY KEY,
    HOD VARCHAR2(30)
);

INSERT ALL
    INTO DEPARTMENT_DETAILS VALUES ('BME', 'Dr. Kumar')
    INTO DEPARTMENT_DETAILS VALUES ('ECE', 'Dr. Priya')
    INTO DEPARTMENT_DETAILS VALUES ('CSE', 'Dr. Ravi')
    INTO DEPARTMENT_DETAILS VALUES ('MECH', 'Dr. Anand')
SELECT * FROM DUAL;

COMMIT;
```

The `STUDENT` table should contain these records:

| STUDENT_ID | NAME | DEPARTMENT | MARKS |
|---:|---|---|---:|
| 101 | Tameema | BME | 92 |
| 102 | Ayesha | ECE | 90 |
| 103 | Rahul | CSE | 88 |
| 104 | Priya | BME | 95 |
| 105 | Arun | EEE | 78 |

---

## Question 1
**Write a SQL query to display student names along with their department and HOD using INNER JOIN.**

```sql
SELECT
    S.STUDENT_ID,
    S.NAME,
    S.DEPARTMENT,
    D.HOD
FROM STUDENT S
INNER JOIN DEPARTMENT_DETAILS D
ON S.DEPARTMENT = D.DEPT_NAME;
```

**Output:**

| STUDENT_ID | NAME | DEPARTMENT | HOD |
|---:|---|---|---|
| 101 | Tameema | BME | Dr. Kumar |
| 102 | Ayesha | ECE | Dr. Priya |
| 103 | Rahul | CSE | Dr. Ravi |
| 104 | Priya | BME | Dr. Kumar |

![Output1](output1.png)

---

## Question 2
**Write a SQL query to display all students and their department HOD using LEFT JOIN.**

```sql
SELECT
    S.STUDENT_ID,
    S.NAME,
    S.DEPARTMENT,
    D.HOD
FROM STUDENT S
LEFT JOIN DEPARTMENT_DETAILS D
ON S.DEPARTMENT = D.DEPT_NAME;
```

**Output:**

| STUDENT_ID | NAME | DEPARTMENT | HOD |
|---:|---|---|---|
| 101 | Tameema | BME | Dr. Kumar |
| 102 | Ayesha | ECE | Dr. Priya |
| 103 | Rahul | CSE | Dr. Ravi |
| 104 | Priya | BME | Dr. Kumar |
| 105 | Arun | EEE | NULL |

![Output2](output2.png)

---

## Question 3
**Write a SQL query to display all departments and their corresponding students using RIGHT JOIN.**

```sql
SELECT
    S.STUDENT_ID,
    S.NAME,
    D.DEPT_NAME,
    D.HOD
FROM STUDENT S
RIGHT JOIN DEPARTMENT_DETAILS D
ON S.DEPARTMENT = D.DEPT_NAME;
```

**Output:**

| STUDENT_ID | NAME | DEPT_NAME | HOD |
|---:|---|---|---|
| 101 | Tameema | BME | Dr. Kumar |
| 104 | Priya | BME | Dr. Kumar |
| 102 | Ayesha | ECE | Dr. Priya |
| 103 | Rahul | CSE | Dr. Ravi |
| NULL | NULL | MECH | Dr. Anand |

![Output3](output3.png)

---

## Question 4
**Write a SQL query to display all students and all departments using FULL OUTER JOIN.**

```sql
SELECT
    S.STUDENT_ID,
    S.NAME,
    S.DEPARTMENT,
    D.HOD
FROM STUDENT S
FULL OUTER JOIN DEPARTMENT_DETAILS D
ON S.DEPARTMENT = D.DEPT_NAME;
```

**Output:**

| STUDENT_ID | NAME | DEPARTMENT | HOD |
|---:|---|---|---|
| 101 | Tameema | BME | Dr. Kumar |
| 104 | Priya | BME | Dr. Kumar |
| 102 | Ayesha | ECE | Dr. Priya |
| 103 | Rahul | CSE | Dr. Ravi |
| 105 | Arun | EEE | NULL |
| NULL | NULL | MECH | Dr. Anand |

![Output4](output4.png)

---

## Question 5
**Write a SQL query to display the names of students and HOD of the BME department using INNER JOIN with a WHERE condition.**

```sql
SELECT
    S.NAME,
    S.DEPARTMENT,
    D.HOD
FROM STUDENT S
INNER JOIN DEPARTMENT_DETAILS D
ON S.DEPARTMENT = D.DEPT_NAME
WHERE S.DEPARTMENT = 'BME';
```

**Output:**

| NAME | DEPARTMENT | HOD |
|---|---|---|
| Tameema | BME | Dr. Kumar |
| Priya | BME | Dr. Kumar |

![Output5](output5.png)

---

## Question 6
**Write a SQL query to display students who do not have a matching department record using LEFT JOIN.**

```sql
SELECT
    S.STUDENT_ID,
    S.NAME,
    S.DEPARTMENT
FROM STUDENT S
LEFT JOIN DEPARTMENT_DETAILS D
ON S.DEPARTMENT = D.DEPT_NAME
WHERE D.DEPT_NAME IS NULL;
```

**Output:**

| STUDENT_ID | NAME | DEPARTMENT |
|---:|---|---|
| 105 | Arun | EEE |

![Output6](output6.png)

---

## Question 7
**Write a SQL query to display departments that do not have any students using RIGHT JOIN.**

```sql
SELECT
    D.DEPT_NAME,
    D.HOD
FROM STUDENT S
RIGHT JOIN DEPARTMENT_DETAILS D
ON S.DEPARTMENT = D.DEPT_NAME
WHERE S.STUDENT_ID IS NULL;
```

**Output:**

| DEPT_NAME | HOD |
|---|---|
| MECH | Dr. Anand |

![Output7](output7.png)

---

## Question 8
**Write a SQL query to display student names, department names and HOD details for all matching records using FULL OUTER JOIN.**

```sql
SELECT
    S.NAME,
    S.DEPARTMENT,
    D.DEPT_NAME,
    D.HOD
FROM STUDENT S
FULL OUTER JOIN DEPARTMENT_DETAILS D
ON S.DEPARTMENT = D.DEPT_NAME;
```

**Output:**

| NAME | DEPARTMENT | DEPT_NAME | HOD |
|---|---|---|---|
| Tameema | BME | BME | Dr. Kumar |
| Priya | BME | BME | Dr. Kumar |
| Ayesha | ECE | ECE | Dr. Priya |
| Rahul | CSE | CSE | Dr. Ravi |
| Arun | EEE | NULL | NULL |
| NULL | NULL | MECH | Dr. Anand |

![Output8](output8.png)

---

## Question 9
**Write a SQL query to display pairs of students belonging to the same department using SELF JOIN.**

```sql
SELECT
    S1.NAME AS STUDENT_1,
    S2.NAME AS STUDENT_2,
    S1.DEPARTMENT
FROM STUDENT S1
JOIN STUDENT S2
ON S1.DEPARTMENT = S2.DEPARTMENT
AND S1.STUDENT_ID < S2.STUDENT_ID;
```

**Output:**

| STUDENT_1 | STUDENT_2 | DEPARTMENT |
|---|---|---|
| Tameema | Priya | BME |

![Output9](output9.png)

---

## Question 10
**Write a SQL query to display all possible combinations of students and departments using CROSS JOIN.**

```sql
SELECT
    S.NAME,
    D.DEPT_NAME
FROM STUDENT S
CROSS JOIN DEPARTMENT_DETAILS D;
```

**Output:**

This query produces 20 rows (5 students × 4 departments).

| NAME | DEPT_NAME |
|---|---|
| Tameema | BME |
| Tameema | ECE |
| Tameema | CSE |
| Tameema | MECH |
| Ayesha | BME |
| ... | ... |
| Arun | MECH |

![Output10](output10.png)

---

## RESULT
Thus, the SQL queries to implement different types of joins were studied and the expected outputs were obtained successfully.
