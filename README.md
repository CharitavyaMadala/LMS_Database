Copy everything below exactly into your GitHub `README.md` file. No extra changes are needed.

Writing

# Learning Management System (LMS) – Database

## Project Overview

This repository contains the MySQL database schema for a Learning Management System (LMS).

The database manages users, courses, categories, lessons, student enrollments, learning progress, quizzes, assessments, certificates, and bookmarks.

## Technologies Used

- Database: MySQL 8.0+
- Language: SQL
- Character Set: UTF-8 (utf8mb4)

## Database Name

lms\_db

## Database Tables

| No. | Table Name | Description |
| --- | --- | --- |
| 1 | users | Stores student, instructor, and admin details |
| 2 | categories | Stores course categories |
| 3 | courses | Stores course information |
| 4 | modules | Stores course modules |
| 5 | lessons | Stores lesson information |
| 6 | enrollments | Manages student course enrollments |
| 7 | lesson\_progress | Tracks student learning progress |
| 8 | quizzes | Stores quiz information |
| 9 | assessments | Manages assignments, projects, and exams |
| 10 | certificates | Stores course completion certificates |
| 11 | bookmarks | Stores bookmarked lessons |

## Database Features

- User role management
- Course and category management
- Course module and lesson management
- Student enrollment management
- Lesson progress tracking
- Quiz management
- Assessment management
- Certificate generation records
- Lesson bookmarking
- Primary key and foreign key relationships
- Unique constraints and data validation

## Setup Instructions

### 1\. Create the Database

sql

```sql
CREATE DATABASE lms_db;
USE lms_db;
```

### 2\. Import the SQL File

bash

```bash
mysql -u root -p lms_db < create_tables.sql
```

If the SQL file already creates and selects the database, use:

bash

```bash
mysql -u root -p < create_tables.sql
```

### 3\. Verify Tables

sql

```sql
USE lms_db;
SHOW TABLES;
```

## Project File Structure

text

```text
LMS-Database/
│
├── create_tables.sql
├── README.md
└── .gitignore
```

## Database Relationships

- One instructor can create multiple courses.
- One category can contain multiple courses.
- One course can contain multiple modules.
- One module can contain multiple lessons.
- Students can enroll in multiple courses.
- Students can track progress for individual lessons.
- Courses can contain quizzes and assessments.
- Students can receive course completion certificates.
- Students can bookmark lessons.

## Status

Database schema prepared for LMS project development.

