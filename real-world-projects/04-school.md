# 🎓 School Management Database

**Level:** Beginner → Intermediate
**Concepts:** M:N enrollments, grades, aggregation.

## ER Diagram

```mermaid
erDiagram
    STUDENT ||--o{ ENROLLMENT : enrolls
    COURSE  ||--o{ ENROLLMENT : has
    TEACHER ||--o{ COURSE : teaches
    COURSE  }o--|| DEPARTMENT : "belongs to"

    STUDENT { int student_id PK }
    COURSE  { int course_id PK
              int teacher_id FK }
    ENROLLMENT { int student_id FK
                 int course_id FK
                 string grade }
```

## Schema (DDL)

```sql
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    name          VARCHAR(100) NOT NULL
);

CREATE TABLE teachers (
    teacher_id INT PRIMARY KEY,
    name       VARCHAR(120) NOT NULL,
    department_id INT REFERENCES departments(department_id)
);

CREATE TABLE students (
    student_id INT PRIMARY KEY,
    name       VARCHAR(120) NOT NULL,
    email      VARCHAR(255) UNIQUE,
    enrolled_year INT
);

CREATE TABLE courses (
    course_id  INT PRIMARY KEY,
    title      VARCHAR(150) NOT NULL,
    teacher_id INT REFERENCES teachers(teacher_id),
    department_id INT REFERENCES departments(department_id),
    credits    INT CHECK (credits BETWEEN 1 AND 6)
);

CREATE TABLE enrollments (
    student_id INT REFERENCES students(student_id),
    course_id  INT REFERENCES courses(course_id),
    semester   VARCHAR(20),
    grade      CHAR(2),                 -- A, B+, etc.; NULL until graded
    PRIMARY KEY (student_id, course_id, semester)
);

CREATE INDEX idx_enroll_course ON enrollments(course_id);
```

## Sample Queries

```sql
-- 1. A student's transcript
SELECT c.title, e.semester, e.grade, c.credits
FROM enrollments e JOIN courses c ON c.course_id = e.course_id
WHERE e.student_id = 10;

-- 2. Class roster
SELECT s.name FROM enrollments e
JOIN students s ON s.student_id = e.student_id
WHERE e.course_id = 5 AND e.semester = 'Fall-2026';

-- 3. Average grade points per course (A=4, B=3, ...)
SELECT c.title,
       AVG(CASE e.grade WHEN 'A' THEN 4 WHEN 'B' THEN 3 WHEN 'C' THEN 2
                        WHEN 'D' THEN 1 ELSE 0 END) AS avg_gpa
FROM enrollments e JOIN courses c ON c.course_id = e.course_id
WHERE e.grade IS NOT NULL
GROUP BY c.title;

-- 4. Most popular courses
SELECT c.title, COUNT(*) AS enrolled
FROM enrollments e JOIN courses c ON c.course_id = e.course_id
GROUP BY c.title ORDER BY enrolled DESC LIMIT 10;

-- 5. Students with no enrollments
SELECT s.name FROM students s
LEFT JOIN enrollments e ON e.student_id = s.student_id
WHERE e.student_id IS NULL;
```

## Optimization Tips

- Composite PK `(student_id, course_id, semester)` prevents duplicate enrollments.
- Index `enrollments(course_id)` for roster lookups (the PK covers student-side lookups).
- Store grade as a code; map to GPA in queries or a small reference table.
- For large historical data, partition `enrollments` by academic year.

## Extend It

- Add `attendance`, `assignments`, `exam_results`, `fees`, timetable/`schedule`.
- Add prerequisites (self-referencing M:N on courses).
