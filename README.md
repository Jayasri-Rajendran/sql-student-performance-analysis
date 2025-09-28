# 📘 SQL Assignment – Dummy Database (`sys`)

## 📌 Project Overview
This assignment demonstrates SQL query practice on a **dummy dataset** stored inside the `sys` database.  
The `student` table records **student names, marks, and departments**, and is used for query analysis such as filtering, grouping, subqueries, joins, and views.

---

## 🗂 Database Schema

**Database:** `sys`  
**Table:** `student`

### Table Structure
| Column        | Data Type     | Description                         |
|---------------|--------------|-------------------------------------|
| student_name  | VARCHAR(200) | Name of the student                 |
| mark          | INT          | Marks scored by the student         |
| department    | VARCHAR(200) | Student’s department of study       |

---

## 📊 Sample Data

| student_name | mark | department |
|--------------|------|------------|
| haridharani  | 24   | BCA        |
| madhu        | 56   | BCA        |
| jayasrii     | 36   | BCA        |
| shanmu       | 27   | CE         |
| lavanya      | 16   | MD         |
| shalini      | 17   | AGRI       |

---

## ⚡ SQL Queries for Assignment

### 1. View all student records
```sql
SELECT * FROM sys.student;
