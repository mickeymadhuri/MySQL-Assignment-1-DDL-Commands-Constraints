# MySQL-Assignment-1-DDL-Commands-Constraints
<img width="636" height="466" alt="Screenshot 2026-07-18 164640" src="https://github.com/user-attachments/assets/905e37f8-e00e-494d-866c-467def069d57" />

By using SQL the table creation, Alteration, Renaming, Truncate and drop. Also used  different types of constriants 
create database empolyee;
 CREATE TABLE Location (
    Location_ID INT PRIMARY KEY,
    City VARCHAR(50) NOT NULL,
    State VARCHAR(50),
    Country VARCHAR(50) NOT NULL
);


CREATE TABLE Departments (
    Department_ID INT PRIMARY KEY,
    Department_Name VARCHAR(100) NOT NULL,
    Manager_Name VARCHAR(100),
    Location_ID INT,
    FOREIGN KEY (Location_ID)
        REFERENCES Location(Location_ID)
);


CREATE TABLE Employees (
    Employee_ID INT PRIMARY KEY,
    First_Name VARCHAR(50) NOT NULL,
    Last_Name VARCHAR(50) NOT NULL,
    Gender CHAR(1),
    Date_of_Birth DATE,
    Email VARCHAR(100) UNIQUE,
    Phone_Number VARCHAR(15),
    Hire_Date DATE NOT NULL,
    Job_Title VARCHAR(100),
    Salary DECIMAL(10,2),
    Department_ID INT,
    Manager_ID INT,
  FOREIGN KEY (Department_ID)
        REFERENCES Departments(Department_ID),

    FOREIGN KEY (Manager_ID)
        REFERENCES Employees(Employee_ID)
);
select * from Locations;
ALTER TABLE Employees
add designation VARCHAR(100);
Select * from Employees
ALTER TABLE Employees
add Age VARCHAR(100);
ALTER TABLE Employees
Drop age;
ALTER TABLE Employees
Rename column Hire_Date to Date_of_Joining;
Rename table Departments to Departments_Info;
Rename table Location to Locations;
select * from Departments_Info;
Truncate table Employees;
Drop  table Employees;
Drop database empolyee;


create database employee;
select * from employee;
CREATE DATABASE IF NOT EXISTS company_db;
USE company_db;

-- 2. Create the employees table
CREATE TABLE employees (
    employee_id INT NOT NULL,
    employee_name VARCHAR(50) NOT NULL,
    gender ENUM('M', 'F') NOT NULL,
    age INT,
    hire_date DATE DEFAULT (CURRENT_DATE), 
    designation VARCHAR(100),
    department_id INT,                     
    location_id INT,                       
    salary DECIMAL(10,2),
    
    -- Primary Key Constraint
    CONSTRAINT pk_employees PRIMARY KEY (employee_id)
    
    -- Note: Foreign key constraints for department_id and location_id 
);

Select * from employees;
CREATE TABLE Location (
    location_id INT PRIMARY KEY,
    city VARCHAR(50) NOT NULL,
    state VARCHAR(50) NOT NULL,
    country VARCHAR(50) NOT NULL
);

-- ============================
-- Create Departments Table
-- ============================
CREATE TABLE Departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100) NOT NULL UNIQUE,
    manager_name VARCHAR(100),
    location_id INT,

    CONSTRAINT fk_department_location
    FOREIGN KEY (location_id)
    REFERENCES Location(location_id)
);
Select * from Location;
Select * from Departments;
Alter Table Departments
Drop manager_name;
Alter Table Departments
Drop manager_name;
INSERT INTO employees ( employee_id, employee_name, gender, age, hire_date, designation, department_id, location_id, salary)
VALUES (1, 'Mini', 'F', '26', '2023-11-01', 'Tester', '11', '1', '55000'); 
Select * from employees;
INSERT INTO employees ( employee_id, employee_name, gender, age, hire_date, designation, department_id, location_id, salary)
VALUES (2, 'jhosi', 'F', '26', '2023-06-01', 'Analyst', '14', '2', '66000'),
       (3, 'cherry', 'M', '29', '2025-05-01', 'Analyst', '14', '3', '86000');
INSERT INTO Location ( location_id, city, state, country)
VALUES (1, 'Vizag', 'Andhra Pradesh', 'India');
INSERT INTO Location ( location_id, city, state, country)
VALUES (2, 'Hyderbad', 'Telangana', 'India'),
        (3, 'Chennai', 'Tamil Nadu', 'India');
INSERT INTO Departments ( department_id, department_name, location_id)
VALUES (1, 'Tester', '1'),
        (2, 'Analyst', '2'), (3, 'Developer', '2');
