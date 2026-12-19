SQL Employee Data Analysis
 
 About This Project
This project demonstrates my SQL skills, from basic data retrieval to filtering, aggregation, and joining multiple tables. I analyzed employee demographics, salaries, and department information to answer real-world questions using SQL.

Tools Used
• SQL: MySQL / SQL Server

• Skills: Data Retrieval, Filtering, Aggregation, Grouping, Joins

Database Tables
Table Name Description 
employee_demographics Names, age, gender, birth date 
employee_salary Occupation and salary details 
parks_departments Department names and IDs 

 Queries Included
Basic Selection

SELECT first_name, last_name
FROM employee_demographics;

SELECT *
FROM employee_demographics;
Filtering Data

SELECT first_name, last_name, gender
FROM employee_demographics
WHERE gender = 'female' OR first_name = 'April';

SELECT first_name, salary
FROM employee_salary
WHERE salary > 60000;
Sorting & Limiting

SELECT first_name, birth_date
FROM employee_demographics
ORDER BY birth_date DESC
LIMIT 5;
Grouping & Aggregation

SELECT gender, COUNT(*) AS employee_count
FROM employee_demographics
GROUP BY gender;

SELECT occupation, AVG(salary)
FROM employee_salary
GROUP BY occupation
HAVING AVG(salary) > 60000;
Joining Multiple Tables

SELECT
  s.first_name,
  s.last_name,
  d.age,
  d.gender,
  p.department_name
FROM employee_salary s
JOIN employee_demographics d
  ON s.employee_id = d.employee_id
JOIN parks_departments p
  ON s.dept_id = p.department_id;

Sample Output
first_name last_name age gender department_name 
Leslie     Knope     44   Female  Parks and Recreation 
Tom        Haverford 36   Male    Parks and Recreation 
April      Ludgate   29   Female  Parks and Recreation 
Jerry      Gergich   61   Male    Parks and Recreation 
Donna      Meagle    46   Female  Parks and Recreation 
Ann        Perkins   45   Female  Healthcare 
Chris      Traeger   43   Male    Public Works 
Ben        Wyatt     38   Male    Finance 

Skills Demonstrated
•  SELECT statements and column selection
•  WHERE clause for filtering
•  ORDER BY and LIMIT for sorting results
•  GROUP BY with COUNT() and AVG()
•  HAVING for filtering grouped data

• ✅ INNER JOIN to combine tables
