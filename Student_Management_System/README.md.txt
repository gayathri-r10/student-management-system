# Student Management System

## Project Overview

The Student Management System is a database project developed using MySQL. It is designed to manage student information, departments, subjects, enrollments, and marks. The project demonstrates database design concepts and SQL query skills commonly used in real-world applications.

## Technologies Used

* MySQL
* MySQL Workbench

## Database Schema

### Departments

Stores department information.

| Column    | Description     |
| --------- | --------------- |
| dept_id   | Department ID   |
| dept_name | Department Name |

### Students

Stores student details.

| Column  | Description                 |
| ------- | --------------------------- |
| stu_id  | Student ID                  |
| name    | Student Name                |
| age     | Student Age                 |
| gender  | Student Gender              |
| dept_id | Department ID (Foreign Key) |

### Subjects

Stores subject information.

| Column       | Description  |
| ------------ | ------------ |
| subject_id   | Subject ID   |
| subject_name | Subject Name |

### Student_Subjects

Stores student enrollment information.

| Column     | Description              |
| ---------- | ------------------------ |
| stu_id     | Student ID (Foreign Key) |
| subject_id | Subject ID (Foreign Key) |

### Marks

Stores marks obtained by students in subjects.

| Column     | Description              |
| ---------- | ------------------------ |
| stu_id     | Student ID (Foreign Key) |
| subject_id | Subject ID (Foreign Key) |
| marks      | Marks Scored             |

## SQL Concepts Implemented

* Database Creation
* Table Creation
* Primary Keys
* Foreign Keys
* Composite Primary Keys
* Data Insertion
* INNER JOIN
* GROUP BY
* HAVING
* ORDER BY
* Aggregate Functions (AVG, MAX, MIN)
* Subqueries

## Sample Queries

### Student Details with Department Name

Displays student information along with department names.

### Average Marks of Each Student

Calculates the average marks scored by each student.

### Class Topper

Finds the student with the highest average marks.

### Department-wise Average Marks

Calculates the average marks for each department.

### Students Scoring Above Class Average

Identifies students whose average marks are above the overall class average.

### Department Toppers

Finds the highest-performing student in each department.

### Subject with Highest Average Marks

Determines the subject with the best overall performance.

### Students Scoring Above 90

Lists students who scored above 90 in at least one subject.

### Students Passing All Subjects

Lists students whose minimum mark is greater than or equal to the pass mark.

## Learning Outcomes

Through this project, I gained practical experience in:

* Designing relational databases
* Implementing relationships using foreign keys
* Writing complex SQL queries
* Using aggregate functions and subqueries
* Performing data analysis using SQL