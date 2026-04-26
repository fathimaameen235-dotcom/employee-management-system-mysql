# 🧑‍💼 Employee Management System (MySQL)

## 📌 Overview
The Employee Management System is a relational database project developed using MySQL.
It is designed to manage employee and department data using structured SQL operations.

This project demonstrates real-world database concepts such as table relationships, CRUD operations, joins, aggregation, and stored procedures.
---

## 🎯 Objectives
- Design and implement a relational database
- Manage employee and department data
- Perform SQL operations (CRUD)
- Apply JOIN, GROUP BY, ORDER BY
- Use stored procedures

---

## 🛠️ Technology Stack
- MySQL
- XAMPP Server
- Command Line Interface (CMD)

---

## 🗄️ Database Structure

### Database Name
emp_project

### Tables

**departments**
- dept_id (Primary Key)
- dept_name

**employees**
- emp_id (Primary Key)
- name
- dept_id (Foreign Key)
- salary
- join_date

---

## 🔗 Relationships
- One-to-Many relationship between departments and employees
- employees.dept_id references departments.dept_id

---

## ⚙️ Features
- Insert, update, delete employee records
- Retrieve data using SELECT queries
- JOIN operation between tables
- GROUP BY for aggregation
- ORDER BY for sorting
- Stored procedures

---

## ▶️ How to Run

1. Open XAMPP and start MySQL server  
2. Open Command Prompt (CMD)  
3. Login to MySQL using root user  
4. Create database and use it  
5. Run project SQL file in MySQL CLI  
6. Execute commands step by step
