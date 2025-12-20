# Teaching Management System - DBMS

## Project Overview
The Teaching Management System (TMS) is a database-driven application designed to streamline the management of educational institutions. It provides an organized way to handle student and teacher information, course assignments, and performance tracking.

This system minimizes manual work, reduces errors, and provides quick access to important academic data.

---

## Key Features
- **Student Management:** Add, update, and remove student records.
- **Teacher Management:** Maintain teacher profiles, subjects, and schedules.
- **Course Management:** Create courses, assign teachers, and manage enrollments.
- **Assignments & Grades:** Track assignments, record grades, and calculate performance metrics.
- **Reports:** Generate reports for students, courses, and teachers.
- **Search & Filter:** Quickly search and filter records by different criteria.

---

## Database Design
The database follows a relational design to ensure data integrity and efficient queries:

### Tables:
1. **Students**
   - `student_id` (Primary Key)
   - `name`
   - `email`
   - `course_id` (Foreign Key)
   - `date_of_birth`
   - `address`

2. **Teachers**
   - `teacher_id` (Primary Key)
   - `name`
   - `email`
   - `subject_id` (Foreign Key)
   - `phone_number`

3. **Courses**
   - `course_id` (Primary Key)
   - `course_name`
   - `teacher_id` (Foreign Key)
   - `semester`
   - `credits`

4. **Assignments**
   - `assignment_id` (Primary Key)
   - `title`
   - `course_id` (Foreign Key)
   - `due_date`
   - `max_marks`

5. **Grades**
   - `grade_id` (Primary Key)
   - `student_id` (Foreign Key)
   - `assignment_id` (Foreign Key)
   - `marks_obtained`

---

## Technologies Used
- **Database:** MySQL / PostgreSQL  
- **Backend:** Java / Python / PHP (choose one)  
- **Frontend:** HTML, CSS, JavaScript (optional, if web-based)  
- **Tools:** SQL Workbench, phpMyAdmin, or equivalent  

---

## Installation & Setup
1. Clone the repository:
   ```bash
   git clone <repo_url>
