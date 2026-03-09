# Employee Payroll System (SQL + Python + SQLite)

## 📌 Project Overview

The **Employee Payroll System** is a mini database project that manages employee records, department information, salary details, attendance, and payroll calculations.
This project demonstrates how **SQL can be integrated with Python** to perform database operations and generate payroll reports.

The project is implemented in **Google Colab using Python and SQLite**, making it easy to run without installing any database software.

---

# 🎯 Project Objectives

* Store employee information
* Manage departments within an organization
* Track employee attendance
* Maintain salary records
* Calculate employee net salary
* Generate payroll reports

---

# 🛠 Technologies Used

* **Python**
* **SQLite**
* **SQL**
* **Pandas**
* **Google Colab**

---

# 📂 Project Structure

```
Employee-Payroll-System
│
├── payroll_system.ipynb        # Google Colab notebook
├── payroll_system.db           # SQLite database (created automatically)
└── README.md                   # Project documentation
```

---

# 🗄 Database Design

The project consists of the following tables:

### 1. Departments

Stores department details.

| Column    | Type                  |
| --------- | --------------------- |
| dept_id   | INTEGER (Primary Key) |
| dept_name | TEXT                  |

---

### 2. Employees

Stores employee information.

| Column      | Type                  |
| ----------- | --------------------- |
| emp_id      | INTEGER (Primary Key) |
| emp_name    | TEXT                  |
| dept_id     | INTEGER (Foreign Key) |
| designation | TEXT                  |
| join_date   | TEXT                  |

---

### 3. Salary

Stores salary components of employees.

| Column       | Type                  |
| ------------ | --------------------- |
| salary_id    | INTEGER (Primary Key) |
| emp_id       | INTEGER (Foreign Key) |
| basic_salary | INTEGER               |
| hra          | INTEGER               |
| bonus        | INTEGER               |
| deductions   | INTEGER               |

---

### 4. Attendance

Tracks employee attendance.

| Column       | Type                  |
| ------------ | --------------------- |
| att_id       | INTEGER (Primary Key) |
| emp_id       | INTEGER (Foreign Key) |
| month        | TEXT                  |
| days_present | INTEGER               |

---

# 💰 Salary Calculation

Net Salary is calculated using the formula:

```
Net Salary = Basic Salary + HRA + Bonus − Deductions
```

SQL Query used:

```sql
SELECT 
e.emp_name,
d.dept_name,
s.basic_salary,
s.hra,
s.bonus,
s.deductions,
(s.basic_salary + s.hra + s.bonus - s.deductions) AS net_salary
FROM employees e
JOIN departments d ON e.dept_id = d.dept_id
JOIN salary s ON e.emp_id = s.emp_id;
```

---

# 📊 Features

* Employee Management
* Department Management
* Salary Records
* Attendance Tracking
* Payroll Report Generation
* Highest Paid Employee Analysis

---

# ▶ How to Run the Project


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

# 📈 Example Outputs

The project generates the following outputs:

* Employee table
* Department table
* Salary table
* Payroll report with net salary
* Highest paid employee
* Employees from IT department

---

# 🚀 Skills Demonstrated

This project demonstrates key **Data Analyst and SQL skills**:

* SQL table creation
* SQL joins
* Data insertion
* Salary calculations
* Database querying
* Python + SQL integration
* Data analysis with Pandas

---

# 📚 Future Improvements

* Add more employee records
* Create salary dashboards using Matplotlib
* Build a web interface using Flask or React
* Add monthly payroll reports

---

# 👨‍💻 Author

**M Keerthi**

