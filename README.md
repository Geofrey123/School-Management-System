# 🎓 School Database Management System

This project is a **relational database schema** for managing school operations.  
It includes well-structured tables, proper constraints, and relationship mappings between students, teachers, parents, classes, subjects, exams, and more.

---

## 📂 Project Structure
- `school_schema.sql` → SQL file containing:
  - `CREATE DATABASE` statement  
  - `CREATE TABLE` statements  
  - Relationship constraints (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`)  

---

## 🏗️ Features
- Manage **students**, **parents/guardians**, **teachers**, and **classes**  
- Support for **subjects**, **enrollments**, **attendance**, **exams**, and **exam results**  
- Enforces **data integrity** with relational constraints  
- Flexible design for future modules (fees, payroll, library, etc.)

---

## 🗃️ Database Schema Overview
### Entities:
- **Users** → system login roles (`admin`, `teacher`, `student`, `parent`)  
- **Parents** → guardians of students  
- **Students** → core entity with admission number, personal details  
- **Teachers** → staff records with contact info  
- **Classes** → class groups assigned to teachers  
- **Subjects** → academic subjects taught in classes  
- **Enrollments** → many-to-many relationship between students and classes  
- **Exams** → assessments linked to subjects and classes  
- **ExamResults** → stores students' exam marks and grades  
- **Attendance** → daily tracking of student presence  

### Relationships:
- **One-to-One** → Student ↔ Parent  
- **One-to-Many** → Teacher ↔ Classes, Class ↔ Students, Exam ↔ Results  
- **Many-to-Many** → Students ↔ Classes (via Enrollments)

---

## 🚀 Getting Started
### Prerequisites
- A running **MySQL** or **PostgreSQL** instance  
- A SQL client (e.g., MySQL Workbench, pgAdmin, DBeaver, or CLI)

### Installation
1. Clone this repository or download the `.sql` file
   ```bash
   git clone https://github.com/your-username/school-dbms.git
   cd school-dbms
