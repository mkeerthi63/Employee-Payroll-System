# Employee Payroll System (SQL + Python + SQLite)

## Project Overview

I developed this **Employee Payroll System** as a database project to demonstrate how SQL can be used to manage employee payroll information efficiently. The system stores and manages data related to employees, departments, salaries, and attendance, and it also performs payroll calculations.

I implemented this project using **Python, SQLite, and SQL queries in Google Colab**, which allowed me to create and interact with a relational database without installing any external database software.

---

# Project Objectives

The main objectives of this project were:

* To design a simple relational database for payroll management
* To store employee and department information
* To manage salary and attendance records
* To calculate employee net salary using SQL queries
* To generate payroll reports using joins and calculations

---

# Technologies Used

In this project, I used the following technologies:

* **Python**
* **SQL**
* **SQLite**
* **Pandas**
* **Google Colab**

---

# Database Structure

The system consists of four main tables.

### 1. Departments

This table stores department details such as department ID and department name.

### 2. Employees

This table stores employee information including employee ID, employee name, department, designation, and joining date.

### 3. Salary

This table contains salary components such as basic salary, HRA, bonus, and deductions for each employee.

### 4. Attendance

This table tracks employee attendance including the number of days present in a month.

---

# Salary Calculation

In this project, I calculated the **Net Salary** of employees using the following formula:

```
Net Salary = Basic Salary + HRA + Bonus − Deductions
```

I used SQL joins to combine employee and salary tables and compute the final payroll report.

---

# Key Features

The system provides the following functionalities:

* Employee data management
* Department management
* Salary record maintenance
* Attendance tracking
* Payroll report generation
* Identification of the highest paid employee

---

# How to Run the Project


To run this project in Google Colab, follow these steps:

Open Google Colab and create a new notebook.

In the first cell, import the required libraries such as sqlite3 and pandas, then run the cell to load them.

In the next cell, create a connection to the SQLite database and initialize the cursor that will be used to execute SQL commands.

In the following cell, write and execute the SQL commands to create the required tables: departments, employees, salary, and attendance.

After creating the tables, run another cell to insert sample records into each table.

Next, execute SQL queries using Pandas to retrieve and display the data stored in the tables.

Run the payroll report query to calculate the net salary of each employee by combining salary components.

Execute additional queries to analyze the data, such as finding the highest-paid employee or listing employees from a specific department.

Finally, close the database connection after all queries have been executed successfully.

---

# Learning Outcomes

Through this project, I practiced and improved my understanding of:

* SQL table creation
* Data insertion and querying
* SQL joins
* Payroll calculations using SQL
* Database handling using Python
* Data display using Pandas

---

# Future Improvements

In the future, I plan to improve this project by:

* Adding more employee records for analysis
* Creating visualizations for payroll data
* Developing a simple web interface
* Adding monthly and yearly payroll reports

---

# Author

**M. Keerthi**

Final Year Student interested in **Data Analytics, SQL, and Software Development**.
