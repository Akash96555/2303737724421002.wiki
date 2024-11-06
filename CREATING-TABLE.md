CREATE TABLE students ( id INT PRIMARY KEY, name VARCHAR(50), gpa DECIMAL(3, 2) );

INSERT INTO students (id, name, gpa) VALUES (1, 'Akash', 4.75), (2, 'Virat', 5.60), (3, 'jana', 6.90), (4, 'John', 7.45), (5, 'Sai', 8.80), (6, 'Deena', 9.50), (7, 'Gobi', 2.95), (8, 'Dhanush', 6.70);

![image](https://github.com/user-attachments/assets/d99427ce-72c9-46a6-a18e-c58656175d22)

EXPLANATION
CREATE TABLE: Creates a table named students with columns id, name, and gpa.
INSERT INTO: Adds 8 rows of student data with their ID, name, and GPA.
SELECT * FROM students: Retrieves and displays all records from the students table.