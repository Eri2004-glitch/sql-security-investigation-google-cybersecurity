# sql-security-investigation-google-cybersecurity
Cybersecurity SQL project investigating suspicious login attempts and retrieving employee machine data using filters and pattern matching.

# SQL Security Investigation: Applying Filters to SQL Queries

## Project Overview

This project was completed as part of the **Google Cybersecurity Professional Certificate**.  
In this activity, I acted as a security analyst investigating suspicious login attempts and identifying employee machines requiring security updates.

Using SQL filters, I queried organizational data from the following tables:

- `log_in_attempts`
- `employees`

This project demonstrates how SQL can be used in cybersecurity to support incident investigations, detect suspicious behavior, and retrieve relevant employee information.

---

## Tools and Skills Demonstrated

- SQL Query Filtering  
- Incident Investigation Support  
- Using `AND`, `OR`, and `NOT` Operators  
- Pattern Matching with `LIKE` and Wildcards (`%`)  
- Filtering Login Attempts by Time and Date  

---

## Dataset Tables Used

### `log_in_attempts`
Contains login activity records including:

- event_id
- username
- login time  
- login date  
- country of origin
- ip address
- success or failure status  

### `employees`
Contains employee machine and department information including:

- department  
- office location
- username
- device_id
- employee_id

---

# Investigation Tasks and Queries

---

## 1. After-Hours Failed Login Attempts

### Query
SQL
```
SELECT *
FROM log_in_attempts
WHERE login_time > '18:00' 
AND success = 0;
```

## 2. Retrieve login attempts on specific dates

### Query
SQL
```
SELECT *
FROM log_in_attempts
WHERE login_date = '2022-05-09' OR login_date = '2022-05-08';
```
## 3. Retrieve login attempts outside of MEXICO

### Query
SQL
```
SELECT *
FROM log_in_attempts
WHERE NOT country LIKE 'MEX%';
```
## 4. Retrieve employees in Marketing

### Query
SQL
```
SELECT * 
FROM employees
WHERE departmet = 'Marketing' AND office LIKE 'East%';
```
## 5. Retrieve employees in Finance or Sales

### Query
SQL
```
SELECT *
FROM employees 
WHERE department = 'Sales' OR 'Finance';
```
## 6. Retrieve  all employees not  in IT

### Query
SQL
```
SELECT *
FROM employees
WHERE NOT department = 'Information Technology';
```
---
